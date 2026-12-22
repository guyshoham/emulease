# emulease

Small command line tools that let several AI coding agents use Android emulators and iOS simulators on one Mac.

They solve two problems:

1. **Two agents use the same device.** One agent installs an app while the other one reads the screen. `emu` gives each agent its own device.
2. **Screen reads are expensive.** A raw iOS accessibility dump can be more than 50,000 tokens. `ui tree` prints the same screen in a few hundred.

![Demo: two agents on one simulator, where a tap opens the wrong screen, and then the same steps with one simulator for each agent](docs/demo.gif)

This is a real recording on iOS simulators. A script plays both agents. The orange marker is added in the edit, and the waits are cut.

## Results

![Bar chart: a raw dump is 6,141 to 99,085 tokens for each screen, and ui tree is 257 to 473](docs/benchmark.svg)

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
./emu list                                       # who holds each device
./emu release "$ANDROID_SERIAL" --stop
```

`emu acquire` creates a new device if all are in use. To wait for a free one, add `--wait`.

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

## Use it with an agent

The repository is also a [Claude Code skill](SKILL.md). Clone it into your skills folder:

```bash
git clone https://github.com/guyshoham/emulease.git ~/.claude/skills/emulease
```

An agent can fail to load a skill, so also add the main rule to your `CLAUDE.md`:

```
Before any emulator or simulator command, load the emulease skill and lease a device.
```

Other agents can read `SKILL.md` too, but they must set `EMU_OWNER_PID` to a process that lives as long as the agent.
Without it, the owner can be a short-lived shell, and the lease ends with it.

## How the lease works

- A lease is a folder. `mkdir` is atomic, so only one process can create it.
- The lease records the owner's process id and its start time. The start time detects a process id that the system used again.
- If the owner process is gone, the next `acquire` takes the lease back. A crashed agent does not block a device.
- `emu` does not touch a running device that it did not boot, and it never uses a real phone.

### The bug in the first version

The first version took back a dead owner's lease with an atomic rename. That was not enough:

```mermaid
sequenceDiagram
    participant A as Agent A
    participant L as Lease folder
    participant B as Agent B
    Note over L: Old owner is dead
    A->>L: Read the owner
    L-->>A: Dead
    B->>L: Read the owner
    L-->>B: Dead
    B->>L: Rename the old lease, create a new one
    Note over L: B owns the device
    A->>L: Rename the lease, create a new one
    Note over L: A owns it too
```

Now both agents have the same device. The rename was atomic, but the check before it was out of date.
The fix puts the check and the takeover under one `flock`. In `emu-selfcheck`, 8 processes compete for one dead lease.
The first version let up to 7 of them win. Now exactly 1 wins.

## Tests

```bash
./emu-selfcheck   # lease logic, no device needed
./ui-selfcheck    # parsing, no device needed
```

## Limits

- `emu release` refuses to free the lease of another live owner, but `--force` overrides it. This prevents mistakes, not a hostile process.
- `ui tree` shows only what the app gives to the accessibility system. A control with no label appears as `Button ""`.
- `uiautomator` can fail on a screen that moves. `ui tree` tries 3 times and then exits with an error. `ui shot` is the alternative.
- A cloned AVD stays on disk after its release, because `emu` uses it again. To delete one, run `avdmanager delete avd -n Pool_1`.
