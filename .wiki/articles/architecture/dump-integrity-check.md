---
title: "Dump Integrity Check — ContainerIntegrity, Withheld Items and the Index Map"
created: 2026-12-10
updated: 2026-12-23
category: architecture
tags: [integrity, nsp, xci, pfs0, hfs0, sha256, queue, core]
status: current
related:
  - architecture/queue-and-file-scanning
  - architecture/concurrency-and-cancellation
  - protocol/install-session-flow
  - operations/testing-strategy
  - architecture/system-overview
  - ui/window-and-views
code_refs:
  - Sphaira Connect/Core/ContainerIntegrity.swift
  - Sphaira Connect/Core/InstallItem.swift
  - Sphaira Connect/Features/InstallerModel.swift
  - Sphaira Connect/Features/Views/QueueListView.swift
  - SphairaCoreTests/Tests/SphairaCoreTests/ContainerIntegrityTests.swift
---

# Dump Integrity Check

Every file that lands in the queue is checked in the background for dump damage. A dump
that is proven broken is not sent at all: the Switch would reject it only after gigabytes
of transfer (`NcaBadMagic`). The check lives in `Sphaira Connect/Core/ContainerIntegrity.swift`
and needs no keys, it relies on what the containers carry themselves.

## What is checked

| Container | Detected by | Check |
|---|---|---|
| NSP (PFS0) | magic `PFS0` at offset 0 | No hashes in the format. The directory must be valid and inside the file, and the first 0x200 bytes of every NCA entry must look like an encrypted header: all zeros or all 0xFF is a dump gap. |
| XCI | magic `HEAD` at offset 0x100 | Every HFS0 entry stores a SHA-256 over the first `hashedSize` bytes of its file, and the root partition hashes each sub-partition header. All of them are compared, plus the same NCA head check. |

Two special cases come out of `parse`:

- An XCI with `HEAD` at 0x1100 has a prepended key area of 0x1000 bytes. Sphaira expects
  the gamecard header at 0x100, so this is reported as corrupt with that reason.
- Anything else is `notVerifiable` ("neither PFS0 nor XCI"). `.xcz` is rejected by extension
  before the file is opened, because it is compressed and its hashes cannot be checked.

Only the **secure** partition of an XCI matters for an install. Hash damage in `update`,
`normal` or `logo` is reported as a warning, no matter whether it sits in an entry or in the
partition header that the root hashes. In `secure` both count as corrupt. An entry that ends
behind the end of the file follows the same split. A broken root directory, or a partition
whose hashed header lies outside the file, is always corrupt.

## Quick pass and deep pass

`ContainerIntegrity.check(url:deep:cancel:progress:)` never throws and returns a `Report`
with a `Verdict`:

```swift
enum Verdict: Equatable, Sendable {
    case ok
    case notVerifiable(String)   // nothing is known either way
    case warning(String)         // suspicious but not proven damaged
    case corrupt(String)         // proven damaged
}
```

The quick pass does structure, hashes and NCA heads (entries named `.nca` or `.ncz`, in an XCI
only those in `secure`). If several warnings come up, the report carries the first one. With `deep: true` it additionally
streams through every install-relevant NCA entry in 4 MiB chunks and looks for runs of
zero bytes of at least 256 KiB (`zeroRunThreshold`). NCA content is encrypted, so such a
run cannot be genuine data. Because a homebrew NCA could in theory carry plaintext
sections, a zero run is only ever a **warning**. `progress` receives 0…1 during the deep
pass, and a set `cancel` ends the check with `notVerifiable`.

## How the model runs it

`InstallItem` carries the result next to its transfer state:

```swift
enum Integrity: Equatable, Sendable {
    case unchecked
    case checking(Double)                       // deep pass, fraction 0…1
    case verified(ContainerIntegrity.Verdict)
}
```

`InstallerModel.add` calls `scheduleIntegrityChecks(for:)` with the freshly added items:

- One `Task.detached(priority: .utility)` per batch walks the files one after the other,
  first the quick pass, then the deep pass only if the quick one came back `.ok`.
- Each batch first awaits the previous `integrityTask`, so two drops never compete for
  the disk.
- Results travel through one ordered `AsyncStream` back to the MainActor, the same
  pattern as the session events ([[architecture/concurrency-and-cancellation]]), and are
  applied by item `id`, so an item removed in the meantime is simply ignored.
- A corrupt or warning verdict is also written to the log.
- Running checks are stopped through their own `CancelFlag` (`cancelIntegrityChecks`),
  which is then replaced by a fresh one for the next batch. `clearAll()` and `start()`
  both do this.

## Withheld items and the index map

`canStart` is true only if at least one item is not corrupt. In `start()` the queue is
split:

- A corrupt item is set to `.failed("nicht gesendet — Dump beschädigt: …")` and stays
  behind.
- Every other item goes into `sessionItems`, and its queue position is appended to
  `indexMap`.

`InstallSession` only ever sees `sessionItems`. Its indices (`packet.arg3`,
`onItemState(index:)`) therefore refer to the session list, and the model translates
them back with `indexMap[index]` before it touches the queue. Because `start()` cancels
the running checks, items that are still `unchecked` or `checking` at that moment are
sent as they are; only a finished `corrupt` verdict withholds a file.

## In the queue list

`QueueListView` shows the result only while an item is `.queued`: a second line with
"Prüfe Dump-Integrität … n %" during the deep pass or the reason of a warning or corrupt
verdict, and a shield icon next to the size (`checkmark.shield`, `exclamationmark.shield`,
`xmark.shield.fill`, `shield.slash` for not verifiable).

## Pitfalls

- **The file is over the contract's line limit.** `ContainerIntegrity.swift` has 421 lines,
  `CONTRACT.md` allows 400.
- **Interrupted checks are not resumed.** `start()` and `clearAll()` stop the running batch. The
  file being checked at that moment ends as `notVerifiable` ("Prüfung abgebrochen"), the ones
  behind it stay `unchecked`, and nothing schedules them again while they remain in the queue.
- **A warning does not block.** Zero runs and damage outside `secure` are shown, the file
  is still transferred.
