# Mac EQ

A per-app volume mixer, system-wide EQ and effects rack for macOS. No virtual audio driver to install.

- **Mixer:** volume, pan, mute, solo and output choice for each app.
- **Equalizer:** a parametric EQ and limiter for each output device, plus a graphic EQ page.
- **Effects:** 20 real-time effects, set separately for each app on each output.
- **Basic and Pro layouts.**

## Download

Get `MacEQ.zip` from **[Releases](../../releases/latest)**.

Apple Silicon only. Requires **macOS 26 or later**.

## Install

1. Unzip it and drag **MacEQ.app** into your **Applications** folder.
2. Open **Terminal** and run:

   ```bash
   xattr -dr com.apple.quarantine /Applications/MacEQ.app
   ```

3. Open MacEQ.

Step 2 is needed because the app is not notarised by Apple (that needs a paid developer account).
Without it macOS says the app "is damaged and can't be opened". Because Apple hasn't checked it,
only install it if you trust where you got it.

## Permission

Mac EQ asks to record system audio. It needs this to adjust each app's sound. If audio goes silent,
check **System Settings > Privacy & Security > Screen & System Audio Recording**.

If anything sounds wrong, press **Shift-Command-.** to release all apps, or quit Mac EQ.

---

Source is kept private; this repository holds the built app only.
