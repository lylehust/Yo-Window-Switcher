# Yo Window Switcher

![App Screenshot](YoWindowSwitcher.png)

A keyboard-driven window switcher for macOS. Press a hotkey to bring up a floating frosted-glass panel showing all open windows with Vim-style hint labels — press the hint key to switch to that window instantly.

## How It Works

1. Press **Option+w** (customizable) to open the switcher panel
2. Each open window gets a hint key label (A, S, D, F, ...)
3. Press the hint key to switch to that window
4. Press **Escape** or the hotkey to dismiss

### Window shortcuts

1. With the switcher open, press **M**, then a window's hint key, then **0–9** — for example **M**, **S**, **2** assigns **⌥2** to the window hinted **S**
2. Press the assigned shortcut (e.g. **⌥2**) at any time to switch directly to that window
3. Press **⇧⌥W** (customizable) to open the **Shortcut Panel** — thumbnails of the windows with assigned shortcuts, each with its shortcut and a **Clear** button, plus **Clear All** at the bottom
4. Press **Escape** to close the Shortcut Panel

Up to 10 windows can have a shortcut (**⌥0–⌥9**). **M** is reserved for assigning shortcuts, so it is not used as a window hint. Press **Escape** while assigning to cancel.

![Shortcut Panel](Shortcut%20Panel.png)

## Features

- **Window thumbnails** — real window previews via ScreenCaptureKit
- **Per-window switching** — each on-screen window gets its own entry
- **Dynamic column layout** — 2 to 6 columns, automatically chosen to maximize thumbnail size while filling the panel
- **Floating frosted-glass panel** — semi-transparent, centered, 80% width, 90% height
- **Vim-style hints** — home row keys first for fastest reach
- **Customizable hints** — font, size, color, badge size/color, and position (center or any corner)
- **Customizable hotkey** — record any key combination in Preferences
- **Window shortcuts** — assign ⌥0–⌥9 to up to 10 windows: press M, a window's hint key, then 0–9; press the shortcut anytime to switch directly
- **Shortcut Panel** — ⇧⌥W (customizable) shows thumbnailed windows with shortcuts, with Clear and Clear All
- **Launch at Login** — toggle in the menu bar
- **Conflict detection** — warns if shortcut conflicts with system shortcuts
- **Menu bar only** — no Dock icon, always running, lightweight
- **Automatic update checks** — "Check for Updates…" in the menu, plus a once-a-day background check (toggle in Preferences)
- **Universal binary** — works on Apple Silicon and Intel Macs
- **Multi-monitor aware** — selecting a window moves the pointer to its center, so the window comes forward on its own display
- **Preferences window in the switcher** — the app's own Preferences window is listed like any other window
- **14-day free trial + $9 lifetime license** — one-time purchase, offline license verification

## Pricing & License

Yo Window Switcher is free to try for **14 days**. After that it is a **one-time $9 USD** purchase for a lifetime license — no subscription.

- **Buy:** https://buy.yowindowswitcher.com
- **After the trial:** the first time you use the app each day, it reminds you to buy. Close the reminder (x, OK, or Buy License) and you can keep using the app for the rest of that day. Once a license is activated the reminder stops for good.
- **Activate:** menu bar → **Preferences…** → **License** → paste the license key you received after purchase. Licenses are verified offline with an Ed25519 signature — no account or network needed.
- **Lost your key?** Enter the email you used at checkout at https://buy.yowindowswitcher.com/buy (the "Already purchased?" form).

## Permissions

- **Screen Recording** — required for live window previews via ScreenCaptureKit
- **Accessibility** — required for per-window switching (brings the specific window to front)

## Requirements

- macOS 14 (Sonoma) or later

## Installation

1. Open the DMG
2. Drag **Yo Window Switcher** to the **Applications** folder
3. Launch from Applications
4. Grant Screen Recording and Accessibility permissions when prompted

## Usage

| Action | Shortcut |
|--------|----------|
| Open window switcher | Option+w |
| Switch to window | Press the hint key |
| Assign a window shortcut | In the switcher: M → window hint key → 0–9 |
| Switch with an assigned shortcut | Option+0 … Option+9 |
| Open Shortcut Panel | Shift+Option+W |
| Clear a window shortcut | Shortcut Panel → Clear |
| Clear all window shortcuts | Shortcut Panel → Clear All |
| Dismiss panel | Escape/hotkey |
| Preferences | Menu bar → Preferences... |
| Buy a license | Menu bar → Buy License… |
| Activate a license | Preferences… → License → paste the key |

## Version History

**0.9.7** — Window shortcuts: assign ⌥0–⌥9 to windows (M → hint → digit) and manage them in the Shortcut Panel (⇧⌥W, customizable) with Clear and Clear All  
**0.9.6** — Automatic update checks (once per day, toggle in Preferences) and "Check for Updates…" in the menu  
**0.9.5** — Preferences shows the trial days left; after the trial, a once-a-day reminder window with Buy License  
**0.9.4** — Choosing the app's own Preferences window in the switcher now brings it to the front too  
**0.9.3** — Moving the pointer to the center of the chosen window when switching (multi-monitor friendly)  
**0.9.2** — Fixed: the Preferences window now appears in the switcher panel  
**0.9.1** — Licensing: 14-day free trial, $9 lifetime purchase through Paddle, license activation  
**0.9** — Customizable hint appearance: font, size, text color, badge size/color, and position (center or corners)  
**0.8** — Layout fits many windows, CGWindowID window matching, safer hotkey recording, clearer logging, accessibility reporting  
**0.7** — Semi-transparent panel background, minor cleanup  
**0.6** — Launch at Login fix for older macOS (LaunchAgent fallback)  
**0.5** — Dynamic 2-6 column layout, fixed 90% panel height, larger hint badges  
**0.2** — ScreenCaptureKit, per-window switching, 4-column auto-sizing grid  
**0.1** — Initial release
