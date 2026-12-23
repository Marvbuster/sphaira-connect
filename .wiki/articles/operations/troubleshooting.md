---
title: "Troubleshooting — Field Findings and Their Fixes"
created: 2026-07-26
updated: 2026-12-23
category: operations
tags: [troubleshooting, field-findings, libusb, progress, nswindow, cancellation]
status: current
related:
  - usb/libusb-transport
  - protocol/progress-tracking
  - protocol/install-session-flow
  - architecture/concurrency-and-cancellation
  - operations/testing-strategy
  - operations/build-configuration
  - ui/window-and-views
code_refs:
  - Sphaira Connect/USB/USBTransport.swift
  - Sphaira Connect/USB/InstallSession.swift
  - Sphaira Connect/Features/InstallerModel.swift
  - Sphaira Connect/Core/ProgressTracker.swift
  - Sphaira Connect/Core/TransferCompletion.swift
  - Sphaira Connect/Core/DeviceSerial.swift
  - Sphaira Connect/Shared/WindowStyleConfigurator.swift
  - SphairaCoreTests/Tests/SphairaCoreTests/ProgressTrackerTests.swift
---

# Troubleshooting

This page collects bugs that actually occurred while building Sphaira Connect — not hypothetical ones. Each case is given as symptom, cause, fix and where it lives in the code. Most of them share the same root: the Switch does not behave like a well-mannered USB device, and two state machines (protocol flow and user interface) run on different threads.

---

## 1. XCI jumps straight to 100 %

**Symptom.** While transferring an XCI, the progress bar shows 100 % within the first second and then sits there for minutes. With NSP files it was inconspicuous or much less pronounced.

**Cause.** Progress was computed as a **high-water mark** over the position requested by the Switch: `max(so far, offset + bytes read)`, as the first version of `CONTRACT.md` prescribed it (the contract has been corrected since). The assumption behind it is that the peer reads a file from front to back. Sphaira does not do that: it reads header and partition data scattered across the file, with an XCI often near the end of the file on the very first access. A single 64 KB block at offset 17.4 GB sets the high-water mark to 17.4 GB out of 17.5 GB.

**Fix.** `ProgressTracker` now counts only the **bytes actually transferred** and ignores the position completely:

```swift
/// Counts one transferred chunk.
///
/// The offset requested by the Switch is deliberately NOT taken into account:
/// it reads header and partition data all over the file, often near the end
/// early on. A high-water mark over the highest offset would therefore jump
/// straight to 100 %.
mutating func record(chunkSize: Int) {
    guard chunkSize > 0 else { return }
    sentBytes += Int64(chunkSize)
}
```

Because the Switch is allowed to request ranges **more than once**, the sum can exceed the file size. Hence `clampedSent` (`min(sentBytes, totalBytes)`) and a likewise clamped `fraction`. The display therefore rises monotonically to 100 % and never beyond.

**Covered by** `SphairaCoreTests/Tests/SphairaCoreTests/ProgressTrackerTests.swift`, test `lateOffsetDoesNotInflateProgress` — with the real pair of numbers from the failure (17.5 GB total size, 64 KB transferred, `fraction < 0.0001`).

**Rule of thumb.** Progress is what went over the wire — not where the peer happens to be reading. The full calculation is in [[protocol/progress-tracking]].

---

## 2. "Running" stays on screen forever even though everything is transferred

**Symptom.** The last file is through, the log shows "Switch hat die Sitzung beendet.", but the UI stays in the "running" state: Cancel active, Install disabled, bar frozen. Seconds later — or never — the completion message arrived.

**Cause.** `InstallSession.run` tears the transport down via `defer { transport.close() }`. `close()` called `libusb_release_interface`, `libusb_close` and `libusb_exit` synchronously. If the Switch has already dropped the connection on its side — which is exactly what happens at the end of a session — these calls can block. The `defer` runs **before** returning from `run`, so before `continuation.yield(.finished(...))`. Result: the finished transfer only reports in once libusb has torn itself loose.

**Fix.** `close()` clears its own references immediately and pushes the libusb teardown onto a background queue:

```swift
handle = nil
context = nil
interfaceClaimed = false

guard openHandle != nil || openContext != nil else { return }

DispatchQueue.global(qos: .utility).async {
    if let openHandle {
        if wasClaimed {
            _ = libusb_release_interface(openHandle, 0)
        }
        libusb_close(openHandle)
    }
    if let openContext {
        libusb_exit(openContext)
    }
}
```

Nulling out the references **before** dispatching the block is part of the fix: a second `close()` call (from `deinit`, say) must not free anything twice. Since every session gets a fresh `USBTransport` with its own context, the old context outliving it briefly does no harm. Details in [[usb/libusb-transport]].

---

## 3. Packets are suddenly rejected as `badMagic` or `checksumMismatch`

**Symptom.** In the middle of a running transfer the session aborts with a checksum or magic error, even though cable and console are fine. A second attempt fails at a different point.

**Cause.** `libusb_bulk_transfer` writes the amount actually transferred into `transferred` even when it returns `LIBUSB_ERROR_TIMEOUT` (-7). If that value is discarded in the timeout branch, the buffer has already received bytes that nobody counted. From then on the byte stream is shifted by exactly that amount, and the next 24-byte packet is decoded at the wrong position — with the wrong magic or the wrong checksum.

**Fix.** In both directions `transferred` is counted in the timeout branch:

```swift
if code == 0 || code == Self.errorTimeout {
    // Some bytes may have arrived even on a timeout.
    received += Int(transferred)
}
```

**Rule of thumb.** `LIBUSB_ERROR_TIMEOUT` means "not finished yet", not "nothing happened".

---

## 4. Access denied instead of a meaningless number

**Symptom.** The Switch is detected (the status pill shows "Switch verbunden"), but starting the transfer produces an error with code `-3`.

**Cause.** `libusb_claim_interface` fails with `LIBUSB_ERROR_ACCESS`. The usual reasons on macOS: the App Sandbox has been switched back on, another process holds the interface (a second installer, the old `usb_install.py`), or the signature does not match the granted entitlements.

**Fix.** The code gets its own error case instead of a bare number — in all three places where it can occur (`claim_interface`, reading, writing):

```swift
if claimResult == Self.errorAccess { throw InstallError.accessDenied }
```

`InstallError.accessDenied` carries a localized plain-text message that ends up in the footnote of the action bar and in the log. For the build side of the problem see [[operations/build-configuration]].

---

## 5. The UI hangs when the session ends without a completion message

**Symptom.** Very rare and hard to reproduce: the transfer flow ends without any of the completion events (`finished`, `cancelled`, `failed`) reaching the UI. The state stays on "running".

**Cause.** All feedback travels through an `AsyncStream`. The session writes into it, a `Task { @MainActor }` reads out of it. If the stream ends without a completion event having been written first, the `for await` loop simply falls out of its body — and nobody resets the phase.

**Fix.** A fallback after the loop:

```swift
eventTask = Task { @MainActor [weak self] in
    for await event in stream {
        self?.apply(event)
    }
    // The stream ended without a terminal event arriving. Without this
    // fallback the UI would stay stuck on "in progress" with "Cancel"
    // still enabled, even though nothing is happening any more.
    guard let self, self.isBusy else { return }
    self.progress = nil
    self.phase = .idle
    self.appendLog(String(localized: "Sitzung ohne Abschlussmeldung beendet."))
}
```

The `isBusy` check makes sure the fallback does nothing in the normal case — there the phase is already `.finished`, `.idle` or `.failed`.

**Why a stream at all and not many small tasks?** The comment above `SessionEvent` says it: individual unstructured `Task { @MainActor }` calls guarantee **no ordering**. Progress values and log lines could arrive out of order, and in the worst case the completion event would arrive before the last progress value. The stream is exactly one ordered channel.

For the same reason a separate `DoneCounter` (with an `NSLock`) counts the finished files **on the session thread** before the event is sent off — otherwise the final "x titles transferred" result would depend on the delivery order.

---

## 6. "Nintendo Nintendo Switch" in the connection message

**Symptom.** The log reported `Verbunden: Nintendo Nintendo Switch`.

**Cause.** The message concatenated manufacturer and product. But the console's product string descriptor already contains the manufacturer name — and the same effect occurs with the fallback values in `USBTransport.stringDescriptor` (`"Nintendo"` and `"Nintendo Switch"`).

**Fix.** Use only `product`, with the reasoning in the code so that nobody "fixes" it back:

```swift
case .device(let info):
    phase = .transferring
    // info.product already contains "Nintendo Switch" — prefixing the
    // manufacturer would produce "Nintendo Nintendo Switch".
    if let serial = DeviceSerial.display(info.serial) {
        deviceSummary = "\(info.product) · \(serial)"
        appendLog(String(localized: "Verbunden: \(info.product) (Seriennummer \(serial))"))
    } else {
        deviceSummary = info.product
        appendLog(String(localized: "Verbunden: \(info.product)"))
    }
```

Why the serial goes through `DeviceSerial.display` is covered in case 11.

`DeviceInfo.manufacturer` is still determined, just not displayed.

---

## 7. The window starts at the wrong size

**Symptom.** At launch the window is far too large — with a lot of empty space below the empty drop zone. The size matched the state at the last quit, typically with a filled queue and an expanded log.

**Cause.** AppKit automatically restores the last saved window frame. Here, though, the window size is a **function of the content** — and at launch the content is always the empty state.

**Fix.** Switch persistence off and fit to the content once, with a delay:

```swift
// On launch AppKit restores the last saved frame — turn that
// persistence off and fit to the content once.
window.setFrameAutosaveName("")
window.isRestorable = false
DispatchQueue.main.asyncAfter(deadline: .now() + 0.15) { [weak self] in
    self?.fitWindowToContent()
}
```

The delay is necessary because at the time of `viewDidMoveToWindow` SwiftUI has not yet measured a reliable ideal size. Two neighbouring pitfalls from the same file are described in [[ui/window-and-views]]: with `NSHostingView`, `fittingSize` can silently return zero (hence `intrinsicContentSize` first), and the window origin has to be recomputed against the top left corner, because macOS coordinates start at the bottom left.

---

## 8. Cancellation does not take effect immediately

**Symptom.** "Cancel" is pressed but the transfer keeps running for a moment.

**Explanation, not a bug.** Cancellation is a flag that the USB thread polls — it is not interrupted. It is polled in three places:

| Site | Cadence |
|---|---|
| Wait loop in `open` | every 250 ms (`usleep(250_000)`) |
| Read loop | every 500 ms (read timeout) |
| Write loop | per block, at the latest after 5 s (write timeout) |

The worst case is therefore a stalled write block. That is precisely why the write timeout is **finite**: without it the session would be uncancellable as soon as the console stalls in the middle of a block.

The flag itself is a small class with an `NSLock`, not a model property:

```swift
/// Cancellation flag with atomic access. Read from the session's cancel closure —
/// which must never wait on MainActor state, otherwise the USB thread deadlocks
/// against the main thread.
fileprivate nonisolated final class CancelFlag: @unchecked Sendable
```

Accessing `@Observable` state from the `cancel` closure would be the classic deadlock: the USB thread waits on the MainActor, the MainActor waits on the UI, which waits on the transfer. See [[architecture/concurrency-and-cancellation]].

---

## 9. Overall progress jumps over a failed file

**Symptom.** If a file was unreadable, the overall bar nevertheless advanced by its full size — the display ran ahead of reality.

**Fix.** `InstallSession.transferFile` returns a boolean, and only a `true` counts:

```swift
// Only count bytes that were actually transferred, otherwise the
// overall progress jumps across a file that failed.
if transferred {
    completedBytes += items[index].byteCount
}
```

Part of the behaviour on a file error is also (see [[protocol/install-session-flow]]): an error packet goes to the Switch, the file is marked `.failed` — and the command loop keeps running. Sphaira then aborts the installation but still sends the quit command, which is answered normally. The session therefore ends in an orderly fashion instead of with an abrupt USB drop.

---

## 10. A successful install reported as "skipped"

**Symptom.** The console visibly installs a title in full — no error on screen, size looks right —
yet Sphaira Connect reports it as skipped: "the Switch requested only 4.3 GB of 4.3 GB." Both
numbers round to the same display value, so the message reads as nonsensical.

**Cause.** The completion check compared the raw byte sum against the file size with no tolerance:
`tracker.sentBytes >= Int64(size)`. NSP/XCI containers pad their last entry to an alignment
boundary — a handful of trailing bytes that carry no content and that Sphaira correctly never
requests, because it already knows from the container header that there is nothing left to read.
`ByteFormat.size` rounds to one decimal place, so a shortfall of a few hundred bytes to a few
kilobytes on a multi-gigabyte file is invisible in the displayed numbers even though the raw
comparison still fails.

**Fix.** A small, explicitly named tolerance absorbs exactly that trailing padding without masking
a genuine skip (which the field case that motivated this looked like — a title short by roughly a
gigabyte, several orders of magnitude larger). This was the first version of the fix; the
tolerance was later widened, see the second field case below:

```swift
/// NSP/XCI containers pad their last entry to an alignment boundary that
/// the Switch never explicitly requests — a handful of trailing bytes it
/// already knows are not content. Within this margin, a transfer still
/// counts as complete instead of being reported as skipped.
private nonisolated static let completionTolerance: Int64 = 4096

guard tracker.sentBytes >= Int64(size) - Self.completionTolerance else {
    // ... skipped ...
}
```

**Rule of thumb.** A shortfall of a few KB on a multi-GB file is container padding; a shortfall of
tens or hundreds of MB (or more) is a genuine skip — already-installed or rejected. 4096 bytes
comfortably covers known PFS0/HFS0 entry alignment while staying negligible next to either case.

**Follow-up bug in the same fix.** The per-file `.done`/`.skipped` state was corrected, but the
*progress numbers* used for the overall-session summary were not: `emitProgress(force: true)` still
reported `tracker.clampedSent` (the raw, tolerance-short byte count) as `itemSent`/`overallSent`. In
a batch install, the very last progress snapshot for the last file is never superseded by a later
update — so `ProgressPanelView.isComplete` (`overallSent >= overallTotal`, no tolerance) kept seeing
a shortfall and showed "Transfer incomplete" with a warning triangle even though every file in the
batch had actually finished (log: "Fertig — N Datei(en) übertragen"). Fixed by reporting the file's
full size once it counts as complete, instead of the raw clamped count:

```swift
let succeeded = tracker.sentBytes >= Int64(size) - Self.completionTolerance
emitProgress(force: true, sentOverride: succeeded ? Int64(size) : nil)

guard succeeded else { /* ... skipped ... */ }
```

**Second field case: 4096 bytes were not enough.** A 994 MB update NSP (BotW v786432) installed
fine and was still reported as skipped, with a shortfall of roughly 100 KB. NSPs from dumpers carry
metadata entries Sphaira does not need and never reads (`*.cnmt.xml`, `*.nacp.xml`,
`*.legalinfo.xml`, `*.programinfo.xml`, sometimes `*.cert`), together some hundred kilobytes. The
constant `completionTolerance` is gone; the decision now lives in `Core/TransferCompletion.swift`:

```swift
nonisolated enum TransferCompletion {
    static let shortfallTolerance: Int64 = 4 * 1024 * 1024
    static let minimumFraction = 0.5

    static func isComplete(sentBytes: Int64, totalBytes: Int64) -> Bool {
        guard totalBytes > 0 else { return true }
        guard sentBytes < totalBytes else { return true }
        let shortfall = totalBytes - sentBytes
        guard shortfall <= shortfallTolerance else { return false }
        return Double(sentBytes) / Double(totalBytes) >= minimumFraction
    }
}
```

The absolute bound covers padding and unread metadata. The relative floor keeps a small file that
was skipped right after its header from being waved through just because its shortfall is small in
absolute terms. The rule of thumb above therefore reads today: up to 4 MiB short is fine if at
least half the file was requested, everything else is a skip.

---

## 11. "Seriennummer SerialNumber" and a session that never starts

**Symptom.** The device line reads "Seriennummer SerialNumber", like a broken format string, and
the session never gets going.

**Cause.** The homebrew USB stack on the Switch (libnx `usbComms`) defaults its serial string
descriptor to the literal `SerialNumber`. Sphaira overrides it with the console's real serial; apps
that keep the default (Awoo, Tinfoil, …) present the placeholder. Such an app owns the USB interface
but never sends an SPH0 packet.

**Fix.** `Core/DeviceSerial.swift` normalises the descriptor: `display` returns `nil` for a missing,
empty or placeholder value, and the model then shows only the product. `isPlaceholder` additionally
triggers a log line saying that the console reports the libnx default and probably runs another app
instead of Sphaira. `USBTransport` now falls back to an empty string instead of "unbekannt" when the
descriptor cannot be read. The waiting hint in `RootView` and the log also state that only Sphaira
from 1.0.0 on speaks this protocol.

---

## Quick diagnosis

| Observation | First place to look |
|---|---|
| Progress at 100 % immediately | Case 1 — `ProgressTracker.record` |
| "Running" after the end | Case 2 — synchronous `close()` |
| `badMagic` / `checksumMismatch` mid-run | Case 3 — partial bytes on timeout |
| Error code `-3` | Case 4 — sandbox or a second process |
| UI hangs with no message | Case 5 — fallback in `eventTask` |
| Window too large at launch | Case 7 — frame persistence |
| Cancellation reacts sluggishly | Case 8 — flag cadence, not a bug |
| Bar runs ahead of reality | Case 9 — failed file counted |
| A visibly successful install reported as "skipped" | Case 10 — completion tolerance |
| Serial shown as `SerialNumber`, session never starts | Case 11 — another app holds the USB interface |
