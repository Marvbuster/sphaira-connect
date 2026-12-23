---
title: "Window and Views — RootView, WindowStyleConfigurator and the View Building Blocks"
created: 2026-07-26
updated: 2026-12-23
category: ui
tags: [swiftui, appkit, nswindow, rootview, views, layout]
status: current
related:
  - ui/design-system-liquid-glass
  - architecture/system-overview
  - architecture/queue-and-file-scanning
  - architecture/dump-integrity-check
  - protocol/progress-tracking
  - protocol/rcm-payload-injection
  - operations/troubleshooting
code_refs:
  - Sphaira Connect/Features/Views/RootView.swift
  - Sphaira Connect/Shared/WindowStyleConfigurator.swift
  - Sphaira Connect/Features/Views/StatusPill.swift
  - Sphaira Connect/Features/Views/DropZoneView.swift
  - Sphaira Connect/Features/Views/QueueListView.swift
  - Sphaira Connect/Features/Views/ProgressPanelView.swift
  - Sphaira Connect/Features/Views/LogConsoleView.swift
  - Sphaira Connect/Features/Views/ModeSwitcherView.swift
  - Sphaira Connect/Features/Views/CountdownBadgeView.swift
  - Sphaira Connect/Features/Views/RCMPresetView.swift
  - Sphaira Connect/Features/Views/RCMPayloadPickerView.swift
---

# Window and Views

The interface has no navigation and no second screen — it is **one** window with a switch between two modes (Sphaira installation and RCM payload) that fits its size to the content and its base color to the phase of the transfer. The assembly lives entirely in `RootView`; the window itself is configured by `WindowStyleConfigurator`, an `NSViewRepresentable` with no visible content. The building blocks below it (mode switcher, countdown, drop zone, queue, progress, log, status indicator and the two RCM views) are pure presentation: they take values in and hand actions back out as closures.

## RootView — the ZStack

```swift
ZStack {
    VisualEffectBlur()
        .ignoresSafeArea()
    backgroundTint
        .ignoresSafeArea()
        .animation(.easeInOut(duration: 0.35), value: model.phase)

    content
        .padding(.horizontal, Spacing.xl)
        .padding(.top, Spacing.md)
        .padding(.bottom, Spacing.lg)

    // Configures the NSWindow and lets it follow the content with animation.
    WindowStyleConfigurator(sizeKey: sizeKey)
        .allowsHitTesting(false)
        .frame(width: 0, height: 0)
}
```

Four layers from bottom to top: desktop blur, state color, content, window configuration. The building blocks of the first two layers are described in [[ui/design-system-liquid-glass]].

`WindowStyleConfigurator` sits in the stack as a 0×0 view with hit testing switched off. That is the usual way to reach the surrounding `NSWindow` from SwiftUI without changing the view hierarchy.

The state color comes from a single computed property — since v1.1 it switches on whichever of the
two modes ([[architecture/system-overview]]) is currently selected:

```swift
private var backgroundTint: Color {
    if mode == .rcm {
        switch rcmModel.phase {
        case .preparing, .injecting: return Colors.backgroundTintActive
        case .failed: return Colors.backgroundTintError
        case .idle, .succeeded: return Colors.backgroundTint
        }
    }
    return switch model.phase {
    case .transferring, .waitingForSwitch: Colors.backgroundTintActive
    case .failed: Colors.backgroundTintError
    case .idle, .finished: Colors.backgroundTint
    }
}
```

Note that `.finished`/`.succeeded` get the calm blue back, not the green. The green signals
**activity**, not success — for success there is the footnote in the action bar and the green check
mark in the progress panel. `.waitingForSwitch` shares its color with `.transferring`, because from
the user's point of view the waiting is already part of the running transfer.

## Header and status indicator as overlays

Because the title bar is transparent and the content reaches up underneath it, the title and the
status indicator do not live in the content stack but as overlays with a negative offset in the
title-bar zone:

```swift
.overlay(alignment: .topLeading) {
    Text("\(Text("Sphaira ").fontWeight(.medium))\(Text("Connect").fontWeight(.heavy))")
        .font(.system(size: 14))
        .fontWidth(.expanded)
        .foregroundStyle(.white.opacity(0.9))
        .padding(.leading, 80)
        .offset(y: -22)
        .accessibilityHidden(true)
}
.overlay(alignment: .topTrailing) {
    StatusPill(
        attached: mode == .install ? model.switchAttached : rcmModel.rcmAttached,
        deviceSummary: mode == .install
            ? model.deviceSummary
            : (rcmModel.rcmAttached ? String(localized: "Switch · RCM") : nil)
    )
        .padding(.trailing, 14)
        .offset(y: -24)
}
```

The `padding(.leading, 80)` keeps clear of the traffic-light buttons, which `WindowStyleConfigurator` deliberately leaves visible. The title is `accessibilityHidden` — it is decoration, and the window name is in the window list anyway.

`StatusPill` shows a dot plus text and switches with an animation (`.easeInOut(duration: 0.35)`) between green (connected, with a glow via `shadow`) and translucent white (not connected). The text has three tiers: the device summary of the last session as long as a device is attached ("Switch · RCM" in RCM mode), otherwise "Switch verbunden", otherwise "Keine Switch". For assistive technology, `accessibilityLabel("Verbindungsstatus: \(text)")` stands in for both.

**The remaining-time countdown (v1.2) is deliberately *not* an overlay.** A first attempt placed it
exactly there, floating above the content — it visibly covered the mode switcher instead of the
window growing to make room. It lives inside `content` instead, as the first element above
`ModeSwitcherView`, so it participates in the normal layout and the `sizeKey`-driven resize like
everything else. Details in the content section below.

## The sizeKey

```swift
private var sizeKey: String {
    "\(mode.rawValue)-\(model.items.count)-\(showsProgress)-\(model.isLogExpanded)-\(model.isBusy)-\(rcmModel.isLogExpanded)-\(rcmModel.isBusy)-\(displayedRemainingSeconds != nil)"
}
```

This is the trigger for resizing the window: exactly the states that change the height of the content, across both modes — including now whether the countdown badge is showing. The string itself is meaningless — only its **change** counts. Deliberately not included are progress values, log lines and phase changes without layout consequences; otherwise the window would try to re-measure itself several times per second during a transfer.

## The content and its transitions

`content` shows the mode switcher and below it either `installerContent` or `rcmContent`. The installer half:

```swift
if model.items.isEmpty {
    DropZoneView(isCompact: false, isEnabled: !model.isBusy, onURLs: addAnimated)
        .transition(.opacity.combined(with: .scale(scale: 0.97)))
} else {
    QueueListView(items: model.items, isBusy: model.isBusy) { item in
        withAnimation(.snappy(duration: 0.3)) { model.remove(item) }
    }
    .transition(.opacity.combined(with: .move(edge: .top)))

    DropZoneView(isCompact: true, isEnabled: !model.isBusy, onURLs: addAnimated)
}
```

Ahead of `ModeSwitcherView`, `content` conditionally includes the countdown badge:

```swift
if let seconds = displayedRemainingSeconds {
    CountdownBadgeView(remainingSeconds: seconds)
        .frame(maxWidth: .infinity)
        .transition(.opacity.combined(with: .move(edge: .top)))
}
```

Being part of the same `VStack` as everything else is what makes the window grow to fit it instead
of it overlapping the switcher underneath — see [[architecture/system-overview]] and the sizeKey
above. `.transition` has to sit at *this* call site (where the view is conditionally inserted or
removed) to have any effect; putting one inside `CountdownBadgeView`'s own body, as a first attempt
did, is silently inert — that view is never itself conditionally shown or hidden from its own
perspective.

The drop zone exists in both states — empty as a large area (230 pt tall), filled as a narrow strip (44 pt) below the list. After that come, conditionally, the waiting row (`ProgressView`, a hint text and a second line saying that only Sphaira from 1.0.0 on works, only for `.waitingForSwitch`), the progress panel, the log and the action bar.

Whether the progress panel appears is decided by:

```swift
private var showsProgress: Bool {
    switch model.phase {
    case .transferring, .finished: model.progress != nil
    default: false
    }
}
```

`.finished` is included on purpose: the final state stays on screen after the end instead of being faded out. For `.failed` and after a cancellation the panel disappears — there `InstallerModel` sets `progress` to `nil`.

The animations are attached to the `content` block rather than to the individual parts, keyed to `mode`, `items.isEmpty`, `showsProgress`, the `phase` of both models and `displayedRemainingSeconds`. This makes the switch between drop zone and list run as **one** movement.

The RCM half stacks `RCMPresetView`, `RCMPayloadPickerView`, a note that the injection never starts on its own, a small progress card (while `rcmModel.isBusy` or after success), the RCM log and its own action bar. What happens behind it is described in [[protocol/rcm-payload-injection]].

## Action bar

In the installer there are three buttons, each with its own rule:

| Button | Kind | Enabled when |
|---|---|---|
| `Liste leeren` (clear list) | `.clear` | entries present **and** not busy |
| `Abbrechen` (cancel) | `.red` | only visible while `model.isBusy` |
| `Installieren` (install) | `.green` | `model.canStart` |

"Abbrechen" is not disabled but faded in and out (`.transition(.opacity.combined(with: .scale(scale: 0.9)))`). To its left sits the footnote: for `.failed` the error message in red (limited to two lines), for `.finished` the number of transferred titles in green, otherwise nothing.

All three carry an `accessibilityLabel` that is more meaningful than the visible caption ("Übertragung zur Switch starten" instead of "Installieren").

The RCM action bar has a single orange button, "Payload injizieren", enabled by `rcmModel.canInject`: a payload is selected, a console in RCM mode is attached and nothing is running. Its footnote shows an error, the success message or "Keine Switch im RCM-Modus".

## WindowStyleConfigurator

The `NSViewRepresentable` creates a private `ConfigView` that does three things.

**1. Make the title bar transparent** — on the first `viewDidMoveToWindow`:

```swift
window.titleVisibility = .hidden
window.titlebarAppearsTransparent = true
window.isOpaque = false
window.backgroundColor = .clear
window.styleMask.insert(.fullSizeContentView)
window.isMovableByWindowBackground = true
```

`isOpaque = false` and `backgroundColor = .clear` are the prerequisite for `VisualEffectBlur` being able to let the desktop show through at all. `fullSizeContentView` pulls the content up underneath the title bar — only then do the overlays above work. The traffic-light buttons are explicitly set visible again.

**2. Switch off frame persistence:**

```swift
// On launch AppKit restores the last saved frame — turn that
// persistence off and fit to the content once.
window.setFrameAutosaveName("")
window.isRestorable = false
DispatchQueue.main.asyncAfter(deadline: .now() + 0.15) { [weak self] in
    self?.fitWindowToContent()
}
```

Without these three lines the app starts at the size it had when it was last quit — typically with an expanded list and an open log, even though at launch only the empty drop zone is on screen. The case is described in [[operations/troubleshooting]].

**3. Follow the content** — `refitIfNeeded(key:)` remembers the last `sizeKey`:

```swift
guard let previous = lastKey else {
    lastKey = key
    return
}
guard previous != key else { return }
lastKey = key
// Let SwiftUI commit the new layout first, then resize.
DispatchQueue.main.asyncAfter(deadline: .now() + 0.1) { [weak self] in
    self?.fitWindowToContent()
}
```

The first call only sets the key and does **not** resize — otherwise the fit from `viewDidMoveToWindow` would run twice. The 0.1 second delay is necessary because `updateNSView` runs before SwiftUI has finished computing the new layout; measuring immediately returns the old size.

The measurement itself:

```swift
// NSHostingView reports the SwiftUI ideal size via intrinsicContentSize;
// fittingSize can silently return zero.
var fitting = content.intrinsicContentSize
if fitting.width <= 100 || fitting.height <= 100 {
    fitting = content.fittingSize
}
guard fitting.width > 100, fitting.height > 100 else { return }
var frame = window.frameRect(forContentRect: NSRect(origin: .zero, size: fitting))
let old = window.frame
frame.origin = NSPoint(x: old.origin.x, y: old.maxY - frame.height) // keep the top-left corner fixed
window.setFrame(frame, display: true, animate: true)
```

Three pitfalls are baked in here: with `NSHostingView`, `fittingSize` may silently return zero (hence `intrinsicContentSize` first), implausible values below 100 pt are discarded rather than applied (otherwise the window shrinks to postage-stamp size), and the origin is recomputed against the **top left** corner, because macOS coordinates start at the bottom left — without that line the window would grow upwards instead of downwards.

The minimum width does not come from here but from `RootView`: `.frame(minWidth: 560)`.

## The building blocks

### DropZoneView

A `Button` with `.buttonStyle(.plain)`, a dashed border and `.onDrop(of: [.fileURL], isTargeted:)`. Hovering is acknowledged clearly: accent color instead of white, stroke width 2 instead of 1.5, `scaleEffect(1.015)`, symbol change via `.contentTransition(.symbolEffect(.replace))`.

One detail matters when dropping:

```swift
_ = provider.loadObject(ofClass: URL.self) { url, _ in
    guard let url else { return }
    // The provider delivers on an arbitrary queue — hop back to the MainActor.
    Task { @MainActor in deliver([url]) }
}
```

`NSItemProvider` calls its completion block on an arbitrary queue, but `onURLs` writes into the `@Observable` model. Hopping to the MainActor is mandatory, not politeness. A side effect: every dropped URL arrives individually, so `InstallerModel.add(urls:)` is called once per file and has to guard against duplicates itself, which it does. Files dropped together therefore land in the queue in delivery order, not sorted as a group.

The click path goes through `NSOpenPanel` with `canChooseDirectories = true` and `allowsMultipleSelection = true`; resolving the folders is then handled by `ItemScanner` — see [[architecture/queue-and-file-scanning]].

### QueueListView

The list computes its own height instead of leaving it to SwiftUI:

```swift
private var listHeight: CGFloat {
    let rows = CGFloat(items.count)
    let content = rows * Self.rowHeight + max(0, rows - 1) * Self.rowSpacing + Spacing.sm * 2
    return min(content, Self.maxListHeight)
}
```

With `rowHeight` 40, `rowSpacing` 2 and `maxListHeight` 320, the window therefore grows along up to seven entries, from the eighth on the list scrolls. This is exactly why `items.count` is part of the `sizeKey`.

Every row shows a state symbol (dotted circle / spinner / green check mark / yellow arrow for skipped / red warning triangle), the name with `truncationMode(.middle)`, underneath the cause in red for a failed and in yellow for a skipped file, the size in monospace and the remove button. The entry currently being transferred is backed with `Colors.accent.opacity(0.22)`. The remove button is disabled during the transfer and dimmed to 0.25 opacity. While an entry is queued, the row also shows the result of the dump check, as a second line and a shield icon ([[architecture/dump-integrity-check]]).

### ProgressPanelView

Two bars (overall in the accent color, current file in green), a header with "x von y", below it speed, remaining time and transferred-of-total size — all in monospace so the numbers do not jitter as they count.

`isFinished` sets the speed to `ByteFormat.rate(.nan)` (i.e. "–") and the remaining time likewise, and it changes the headline. The bars keep showing the real state and are not forced to 100 %. If every byte went over (`overallSent >= overallTotal`), the headline reads "Übertragung abgeschlossen" with a green check mark, otherwise "Übertragung unvollständig" with a yellow warning triangle.

The bar has a lower bound:

```swift
Capsule()
    .fill(tint.gradient)
    // Minimum width = height, so the capsule never collapses into a line.
    .frame(width: max(height, geo.size.width * fraction))
```

At 0 % a capsule with width 0 would otherwise be a visual glitch.

The counting is guarded against outliers: `min(progress.itemIndex + 1, max(totalCount, 1))` and `max(totalCount, 1)` prevent "3 von 2" and "1 von 0".

### LogConsoleView

A `DisclosureGroup` with an animated binding (`$isExpanded.animation(.snappy(duration: 0.3))`), containing a 150 pt tall `ScrollView` in monospace. Every line carries a timestamp (`hour(.twoDigits(amPM: .omitted))`, minute, second) in tertiary color and the text in secondary, with `.textSelection(.enabled)` for copying.

Auto-scrolling hangs off the line count, not the content:

```swift
.onChange(of: lines.count) {
    guard let last = lines.last else { return }
    withAnimation(.easeOut(duration: 0.2)) {
        proxy.scrollTo(last.id, anchor: .bottom)
    }
}
```

In addition, `onAppear` jumps to the end — otherwise the log would sit at the top when expanded, even though the interesting lines are at the bottom. The empty state has its own branch ("Noch keine Einträge.") so that the card does not appear as a blank area.

### ModeSwitcherView

Extracted out of `RootView` to keep it under the 400-line limit from `CONTRACT.md`. A two-button
segmented switch (`RootViewMode.install`/`.rcm`) with a `matchedGeometryEffect` highlight that
slides between them on `.snappy(duration: 0.28)`. Disabled and dimmed to 0.55 opacity while either
model reports `isBusy`, so the mode cannot change mid-transfer.

### RCMPresetView and RCMPayloadPickerView

`RCMPresetView` puts two cards side by side, Hekate and Fusée. A click uses the stored file or opens the file picker if there is none yet, the pencil changes the file, the download menu lists official releases and the context menu removes the preset. `RCMPayloadPickerView` is the drop area for a single `.bin` file. It looks like the drop zone but only takes one file and no folders.

### CountdownBadgeView

Extracted to its own file to stay under the line limit once it was added in v1.2. A presentational
view: it takes a plain `remainingSeconds: Double` (visibility and placement are the caller's job,
see the content section above) and renders it large (`size: 34, weight: .bold, design: .rounded`),
with `.monospacedDigit()` so the digits don't jitter horizontally and
`.contentTransition(.numericText(countsDown: true))` for the native SwiftUI "counting down" digit
animation.

**Why the value it receives is throttled, not raw.** `ProgressTracker` emits a fresh sample roughly
every 100 ms, but each `.snappy(duration: 0.3)` animation takes 300 ms. Binding the badge directly
to the raw per-tick value — the first attempt at this feature did exactly that — retriggers a new
animation before the previous one finishes, for the *entire* transfer: the badge never reaches a
resting frame, and looks restless throughout rather than just at the start. `RootView` decouples
the two: `rawRemainingSeconds` is the per-tick estimate (also withheld as `.nan` until
`ProgressTracker.tickCount` reaches 3, so the exponential smoothing has a moment to settle before
anything is shown at all); `refreshCountdown(with:)`, called from `.onChange(of: rawRemainingSeconds)`,
copies it into `displayedRemainingSeconds` — the value the badge actually renders — at most once a
second once a settled number is already showing. `displayedRemainingSeconds` is what
`.animation(.snappy(duration: 0.3), value:)` is keyed to, so appearing, disappearing and each
once-a-second update all get a full, uninterrupted animation cycle — a clock ticking down, not a
number scrubbing.
