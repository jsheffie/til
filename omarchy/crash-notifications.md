# Silence and dismiss Omarchy's "Process crashed: ... Click to diagnose with AI" toasts

Omarchy 4.5.0.

boomer runs mostly headless and I only look at its screen now and then through a
Comet KVM. A `node` process kept crashing, and every crash put another
"Process crashed: node / Click to diagnose with AI" toast on the screen.
Moving the mouse over the KVM to close each one was a pain.

## Where the toasts come from

`omarchy-crash-watch.service` is a user unit that runs `/usr/bin/omarchy-crash-watch`.
It follows the journal for systemd-coredump entries (`journalctl -f`) and
sends a critical toast for each crash. Clicking the toast runs
`omarchy-agent-crash <pid>`, which opens your default coding agent with the
`diagnose-crash` skill.

It skips a crash when:

- the crash belongs to another user (root, Docker containers, and so on)
- no default agent is set (`omarchy-default-agent` prints nothing)
- the program is muted (see below)
- the same program already sent a toast in the last 60 seconds
  (`OMARCHY_CRASH_DEDUPE_SECONDS`)

Turning toasts off doesn't stop crashes from being recorded.
`coredumpctl list` still shows every one.

## Mute just the noisy programs

```bash
omarchy crash mute node        # mute (the name is the executable's basename)
omarchy crash mute pnpm
omarchy crash mute             # list what is muted
omarchy crash mute node off    # toasts back on for node
```

Each mute is a flag file in `~/.local/state/omarchy/toggles/crash-ignore/`.
The watcher checks it on every crash, so muting takes effect without a restart.

## Turn all crash toasts off

```bash
omarchy-toggle-crash-capture   # run it again to turn toasts back on
```

The menu has the same switch under Trigger > Toggle > Crash Capture. The
command stops the service and creates
`~/.local/state/omarchy/toggles/crash-capture-off`. The unit has
`ConditionPathExists=!` on that file, so it stays off across logins.

## Dismiss toasts from the keyboard

| Keys | Action |
|---|---|
| `Super + Shift + ,` | Dismiss all notifications |
| `Super + Alt + ,` | Dismiss the last notification |
| `Super + ,` | Act on the last one: dismiss it, open it, or focus it |
| `Super + Ctrl + Alt + ,` | Turn notification silencing (do not disturb) on or off |
| `Super + Shift + Alt + ,` | Notification history |

Crash toasts are sent as critical, so do not disturb may not hide them.

## Dismiss toasts remotely

Those keybindings are shell IPC calls, so the same calls work over SSH with no
display access:

```bash
ssh boomer omarchy-shell notifications dismissAll
ssh boomer omarchy-shell notifications dismissOne
ssh boomer omarchy-notification-dismiss "Process crashed"   # by summary substring
```

## The crash itself

`coredumpctl list` showed `/usr/bin/node` aborting (SIGABRT, about 450MB of
core) every 10 to 40 minutes. Its parent `node` or `pnpm` aborted a second
later. That pattern usually means Node hit its memory limit
("JavaScript heap out of memory"). Look at the stack with:

```bash
coredumpctl list --since -1d
coredumpctl info <PID>
```
