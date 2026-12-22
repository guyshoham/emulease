# agent-device-tools

Small command line tools that let several AI coding agents use Android emulators and iOS simulators on one Mac.

They solve two problems:

1. **Two agents use the same device.** One agent installs an app while the other one reads the screen. `emu` gives each agent its own device.
2. **Screen reads are expensive.** A raw iOS accessibility dump can be more than 50,000 tokens. `ui tree` prints the same screen in a few hundred.

## Results

One screen each, measured with `./bench` on an iOS 27.2 simulator and an API 37 emulator, in Hebrew.
Tokens are estimates (bytes / 4).

| Screen | Raw dump | `ui tree` |
|---|---|---|
| iOS Settings | 99,085 | 257 |
| iOS Safari | 54,627 | 473 |
| iOS Contacts | 76,483 | 380 |
| Android Settings | 7,293 | 400 |
| Android Display settings | 6,141 | 332 |
| Android Wi-Fi settings | 7,362 | 341 |

The raw dumps contain more data than `ui tree` prints. `ui tree` keeps the type, the label, the position and the size.

## Requirements

- macOS, Python 3.9 or later
- Android: the Android SDK (`adb`, `emulator`) and one AVD
- iOS: Xcode and [`axe`](https://github.com/cameroncooke/AXe)

There are no Python packages to install.

## Use

```bash
export ANDROID_SERIAL=$(./emu acquire android)   # boots a device, or clones one if all are in use
./ui tree android
./ui shot android                                # small JPEG, prints its path
./emu release "$ANDROID_SERIAL" --stop
```

For iOS, use `export IOS_UDID=$(./emu acquire ios)` and `ui tree ios`.

`ui tree` prints one element per line. On Android, `*` marks an element that you can tap:

```
ImageButton* "Navigate up" @891,63 147x147
TextView "Brightness" @42,596 975x51
```

| Variable | Use |
|---|---|
| `EMU_BASE_AVD` | The AVD to clone. The default is `Medium_Phone_API_37.0`. |
| `EMU_OWNER_PID` | The process that owns the lease. The default is `CLAUDE_PID`, then the parent process. |
| `EMU_LABEL` | The name that `emu list` shows. |
| `EMU_LOCK_DIR` | The lock folder. The default is `~/.claude/emulators/locks`. |

## How the lease works

- A lease is a folder. `mkdir` is atomic, so only one process can create it.
- The lease records the owner's process id and its start time. The start time detects a process id that the system used again.
- If the owner process is gone, the next `acquire` takes the lease back. A crashed agent does not block a device.
- `emu` does not touch a running device that it did not boot, and it never uses a real phone.

### The bug in the first version

The first version took back a dead owner's lease with an atomic rename. That was not enough:

1. Agents A and B both read the lease and see a dead owner.
2. B renames the old lease and creates its own.
3. A still acts on its old check. It renames B's new lease and creates its own.

Now both agents have the same device. The rename was atomic, but the check before it was out of date.
The fix puts the check and the takeover under one `flock`. In `emu-selfcheck`, 8 processes compete for one dead lease.
The first version let up to 7 of them win. Now exactly 1 wins.

## Tests

```bash
./emu-selfcheck   # lease logic, no device needed
./ui-selfcheck    # parsing, no device needed
```

## Limits

- `emu` has no access control. Any process can release any lease by name.
- `ui tree` needs accessibility labels. It cannot show an iOS element that has no label.
- `uiautomator` can fail on a screen that moves. `ui tree` then exits with an error, and `ui shot` is the alternative.
- A cloned AVD stays on disk after its release, and `emu` uses it again.
