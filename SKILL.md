---
name: emulease
description: Lease an Android emulator or iOS simulator and read its screen in few tokens. Use before any adb, simctl, axe, emulator or simulator command, to run or check an app on a device, and to tap, screenshot or record one.
---

# emulease

Other agents use devices on this Mac at the same time. Work only on a device that you **lease**.
`emu` and `ui` are in this skill's folder. Run them by absolute path.

## Steps

1. **Lease.** Run `emu acquire ios` or `emu acquire android`. It boots a device if needed and prints its id. Add `--wait` to wait for a free device and not create a new one. If you ask again, you get the same device.
2. **Address the lease in every command.** Shell variables do not survive between tool calls, so start each call with one of these:
   - `export IOS_UDID=$(<folder>/emu acquire ios)`, then `axe ... --udid "$IOS_UDID"` and `xcrun simctl ... "$IOS_UDID"`
   - `export ANDROID_SERIAL=$(<folder>/emu acquire android)`, then `adb -s "$ANDROID_SERIAL" ...`
3. **Do the work.** Put the steps in one call: act, wait a moment, then `ui tree`.
4. **Release.** Run `emu release <id> --stop` when the whole task is finished, also after a failure. Done means that `emu list` shows no lease of yours.

`emu list` shows who holds each device. If `emu release` says that a device belongs to another owner, leave it. `--force` is for the user to decide.

## Read the screen

- **`ui tree ios|android`** is the default. It prints one element per line: `Type "label" @x,y wxh`. Use it to find a tap target, to check text, and to confirm that a step worked. It replaces raw `axe describe-ui` and `uiautomator dump`, which can be 100 times larger.
- **`ui shot ios|android`** saves a small JPEG and prints its path. Read that file to judge looks: layout, color, spacing.

## Act on the screen

Tap the center of an element: x + w/2, y + h/2. Read the screen again after it changes, because old positions are then wrong.

- iOS (points): `axe tap -x X -y Y --udid "$IOS_UDID"`, `axe swipe`, `axe type`
- Android (pixels): `adb -s "$ANDROID_SERIAL" shell input tap X Y`, `input swipe`, `input text`
- Motion: record with `xcrun simctl io "$IOS_UDID" recordVideo` or `adb -s "$ANDROID_SERIAL" shell screenrecord`, then read a contact sheet of frames made with ffmpeg.

`axe` swipes do not trigger iOS screen-edge gestures, such as swipe back. Use a temporary XCUITest for those: `press(forDuration:thenDragTo:)` from x=1.
