# Record a PR demo video of a Chrome window on Omarchy, hands free

Omarchy 4.x, Hyprland 0.56, wf-recorder 0.6, gh 2.103.

I verify features by letting Claude Code drive Chrome through claude-in-chrome.
Once it works I want a short mp4 of the same steps on the GitHub PR, without
me clicking a region picker or editing video. The script that strings the
pieces together lives in `jds_config_omarchy/bin/pr-record` (`make deploy`
symlinks it into `~/bin`).

The first version recorded a region of the real screen with
gpu-screen-recorder. That broke as soon as two Claude sessions wanted to demo
two web stacks at once: one laptop screen, one shared state file, and each
`start` switching workspace under the other. The current version gives every
recording its own Chrome window on its own off-screen output.

## The workflow

```bash
pr-record open --profile work      # new Chrome window on a headless output; prints rec1
# ... Claude creates its tab group (it lands in that window) and navigates ...
pr-record start rec1               # close the placeholder tab, start recording
# ... Claude runs the steps through claude-in-chrome ...
pr-record stop rec1                # stop, close the window, pack, print ~/Videos/pr-record-<ts>-rec1.mp4
pr-record attach 1234 ~/Videos/pr-record-<ts>-rec1.mp4
```

Any number of these can run at once (`pr-record status` lists them). Nothing
appears on the real screen, focus and the mouse stay put, and every video is
1600x1000 with the tab strip and URL bar in it. `start`, `stop` and `attach`
all take an explicit id or file, so one session cannot stop or post another
session's video.

## How the off-screen part works

**A headless output per recording.** Hyprland can create a virtual monitor at
runtime, and a window on it renders normally even though no one can see it:

```bash
hyprctl output create headless pr-record-1
hyprctl eval 'hl.monitor({ output = "pr-record-1", mode = "1600x1000@30", position = "-10000x0", scale = 1 })'
# ... later
hyprctl output remove pr-record-1
```

**gpu-screen-recorder cannot record it.** It captures through KMS and only
lists real displays ("failed to find monitor by name"), for monitor and region
capture alike. `grim` could screenshot the headless output, which showed the
wlr-screencopy path works there, and `wf-recorder` uses that path:

```bash
wf-recorder -o pr-record-1 -r 30 -c libx264 -p preset=veryfast -p crf=18 -f raw.mp4
```

Stop it with SIGINT so it finalizes the mp4. `timeout -s INT ... | tail` is a
bad way to test that: the signal takes the whole pipeline down with exit 130.

**Position matters.** With the default `position = "auto"` rule on the laptop
panel, a headless output at any x >= 0 shoves the real monitor to the right
(`10000x0` moved eDP-1 to x=11600). A negative x leaves the real monitor at
0,0, and the gap keeps the mouse from wandering onto the invisible output.
Recording N sits at `-(10000*N)x0`.

**Fill the output but keep Chrome's toolbar.** The Omarchy bar and the window
gaps show up on a new output too. Hyprland can make a window fullscreen
without telling the client, so Chrome keeps its tab strip and URL bar:

```bash
hyprctl eval 'return hl.dispatch(hl.dsp.window.fullscreen_state({ internal = 2, client = 0, window = "address:0x..." }))'
```

**Use a named workspace, bound before the output exists.** A new output grabs
the next numbered workspace, which Super+N can then focus, moving keyboard
focus somewhere invisible. A named workspace is out of reach of those keys. The
rule has to go in before `output create`, with `default = true`, or the output
comes up showing an empty numbered workspace and the window is on a workspace
that is not displayed:

```bash
hyprctl eval 'hl.workspace_rule({ workspace = "name:pr-record-1", monitor = "pr-record-1", default = true })'
hyprctl output create headless pr-record-1
hyprctl eval 'return hl.dispatch(hl.dsp.window.move({ workspace = "name:pr-record-1", follow = false, window = "address:0x..." }))'
```

`follow = false` is what keeps focus on the real screen. Do not use
`hl.dsp.focus({ workspace = ... })` to activate the workspace: it moves focus
and warps the pointer to the headless output.

## Getting the session's tab into the right window

**The extension puts a new tab group in the profile's newest window.** The
tool description says `createIfEmpty` opens a new window; here it did not, the
group landed in an existing window as a background tab. Nothing a page or the
extension tools can do moves a tab to its own window (`window.open` popups are
blocked, and a clicked one did not join the group). What works is ordering:
open a fresh window of that profile first, then create the tab group.

```bash
google-chrome-stable --profile-directory="Profile 1" --new-window file:///run/user/1000/pr-record/rec1/placeholder.html
```

The placeholder page's `<title>` is how the script finds the new window in
`hyprctl clients -j`, and how `start` knows the placeholder is still the tab
showing. A session that already has a tab group must close its tabs first, or
the group stays where it was.

**Close the placeholder without focusing the window.** The session's tab is
created in the background, so the recording would show the placeholder.
Hyprland can deliver a shortcut to a specific window:

```bash
hyprctl eval 'return hl.dispatch(hl.dsp.send_shortcut({ mods = "CTRL", key = "W", window = "address:0x..." }))'
```

If the whole window disappears, the placeholder was the only tab, meaning the
session never created its tab there. `start` reports that instead of recording
nothing.

**Only one recording may be between `open` and `start`.** A second window
opened in that gap would become "newest" and catch the first session's tab
group. `open` takes a lock (an atomic `mkdir`) that `start` releases; a second
`open` waits for it.

**Clicks and typing work off screen.** claude-in-chrome drives the page through
the debugger, so the window never needs compositor focus.

## Things that were not obvious

**Hyprland 0.56 dispatches in Lua.** `hyprctl dispatch focuswindow address:0x..`
fails with "')' expected", and `hyprctl keyword` answers "keyword can't work
with non-legacy parsers. Use eval." The working form is

```bash
hyprctl eval 'return hl.dispatch(hl.dsp.focus({ window = "address:0x55a02e6972c0" }))'
```

Check that the output is `ok`; the exit status is not reliable. To find out
what exists, make Lua list it in an error message:

```bash
hyprctl eval 'local t={} for k in pairs(hl.dsp.window) do t[#t+1]=k end error(table.concat(t," "))'
```

**A ghost mouse pointer gets painted on headless outputs.** Whenever an output
is added or removed, a stale copy of the pointer appears on the headless
outputs at the pointer's coordinates, and stays until the pointer next moves.
With no one at the mouse it sits in the video for the whole recording, and
opening a second recording paints it onto the first. Re-setting the pointer to
where it already is clears it without visibly moving anything:

```bash
read -r x y < <(hyprctl cursorpos | tr -d ,)
hyprctl eval "return hl.dispatch(hl.dsp.cursor.move({ x = $x, y = $y }))"
```

The script does this after every output change and again right before
recording.

**Chrome can pull focus onto the invisible output.** Opening a link from
another program (`google-chrome-stable <url>`) lands in the profile's newest
window and asks the compositor to activate it. Omarchy sets
`focus_on_activate = true`, so focus jumped to the headless output. The
per-window `no_focus` prop does not stop this; turning activation off for that
window does:

```bash
hyprctl eval 'return hl.dispatch(hl.dsp.window.set_prop({ prop = "focus_on_activate", value = "0", window = "address:0x..." }))'
```

The link still opens in the recording window; it just no longer takes focus.

**Claude-driven steps have dead air.** Every browser tool call is a few seconds
apart, so the raw recording is mostly a still image. Instead of speeding the
whole thing up, drop the frames that do not change:

```bash
ffmpeg -i raw.mp4 \
  -vf "mpdecimate=max=14,setpts=N/FRAME_RATE/TB,scale='min(1600,iw)':-2" \
  -r 30 -c:v libx264 -crf 28 -preset slow -pix_fmt yuv420p -movflags +faststart -an out.mp4
```

`mpdecimate` drops frames identical to the previous one; `max=14` keeps every
15th idle frame so a pause still reads as a pause (5 s becomes a third of a
second). `setpts` re-times what survives to a steady 30 fps. The output stays
at the recorded 1600 px so the URL bar and small text are 1:1; a short
search-and-load walkthrough packed to 0.3 MB.

**GitHub limits.** Images and GIFs max 10 MB. Video is 10 MB on free repos and
100 MB on paid org repos, H.264 recommended, mp4/mov/webm accepted. The script
warns above 10 MB (`pr-record pack RAW.mp4 --width 1280` shrinks it).
`gh pr comment --attach` and `gh pr edit --attach` upload and embed the player,
no drag and drop needed.

**No real pointer in the video.** claude-in-chrome clicks without moving the
real cursor. The extension draws its own small marker at the click point, which
does show up. The extension's `gif_creator` tool adds action labels and can be
clearer for a 15 second clip, but GIF is a poor fit for anything approaching
2 minutes.

**EXIT traps do not run on SIGTERM by default.** `open` cleans up its
half-built output and window from an EXIT trap; without
`trap 'exit 130' INT TERM` an interrupted `open` left them behind.

**`((i++))` under `set -e`.** Post-increment from 0 evaluates to 0, which is a
non-zero exit status, which aborts the script. Use `i=$((i + 1))`.
