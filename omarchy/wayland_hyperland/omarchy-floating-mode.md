# Omarchy floating mode: the "simpler" non-tiling Hyprland setup

Omarchy 4.5 / 4.6, Hyprland 0.56. Notes from December 2026.

Omarchy runs Hyprland as a tiling window manager by default. Starting with
4.5, any workspace can be switched to a **floating** layout that works like
macOS or Windows: free-floating windows with titlebars and a dock. DHH calls it
an "onramp" for people who aren't ready for tiling yet. Tiling stays the
default.

## DHH's tweets

| Date (approx.) | Tweet | Gist |
| --- | --- | --- |
| Nov 2026 (4.5) | [x.com/dhh/status/2119492197938540627](https://x.com/dhh/status/2119492197938540627) | Reply to @darin_gordon: you can run Omarchy with floating windows in 4.5, hit `Super + L` twice |
| Dec 2026 (4.6) | [x.com/dhh/status/2127350549762941277](https://x.com/dhh/status/2127350549762941277) | 4.6 brings many floating-mode improvements, easy toggle in/out of tiling, new dock. "the onramp is now much less steep" |
| Dec 2026 (4.6) | [x.com/dhh/status/2127683606055108847](https://x.com/dhh/status/2127683606055108847) | "a tiling man through-and-through" but pleased with the floating-window titlebars in 4.6 |

## Official docs

- Manual, Windows & Workspaces: <https://omarchy.org/manual/navigation/>
  - [Dwindle vs scrolling layout](https://omarchy.org/manual/navigation/#dwindle-vs-scrolling-layout)
  - [The default layout](https://omarchy.org/manual/navigation/#the-default-layout)
  - [Floating workspaces](https://omarchy.org/manual/navigation/#floating-workspaces)
  - [The dock](https://omarchy.org/manual/navigation/#the-dock)
- Release notes:
  - [Omarchy 4.5](https://omarchy.org/news/2026/11/omarchy-4-5/) (Nov 4, 2026), section "Floating workspaces with a dock"
  - [Omarchy 4.6](https://omarchy.org/news/2026/12/omarchy-4-6/) (Dec 2, 2026), sections "A dock on every workspace" and "Tiling, refined"
- PRs, for how it works under the hood:
  - [#14482](https://github.com/omacom/omarchy/pull/14482) adds floating to the layout cycle, plus titlebars (a hyprbars fork, `omarchy-hyprland-titlebars`)
  - [#15263](https://github.com/omacom/omarchy/pull/15263) adds the dock and `Super + M` minimize
  - [#20795](https://github.com/omacom/omarchy/pull/20795) keeps windows where they were tiled when a workspace switches to floating (4.6)

## How to use it

Layout is **per workspace** and survives restarts.

| Action | How |
| --- | --- |
| Cycle the workspace layout | `Super + L` (`Super + Alt + L` goes back) |
| Same, by mouse | click the layout mark in the top bar (square = dwindle, triangle = floating, circle = scrolling) |
| Make floating the default for new/empty workspaces | Omarchy menu > Appearance > Workspace Layout > Floating, or `omarchy hyprland workspace layout default floating` |
| Show the current workspace's layout | `omarchy hyprland workspace layout current` |
| Minimize to the dock | `Super + M` (floating workspaces only) |
| Maximize | double-click the titlebar |
| Open the app grid | `Super + Alt + Space` |
| Move or pin dock apps | `omarchy dock position left`, `omarchy dock pin org.gnome.Nautilus` |
| Float a single window on a tiled workspace | `Super + T` |

The `Super + L` order changed between releases:

- 4.5: tiling (dwindle) -> scrolling -> floating. Hence "hit Super + L twice".
- 4.6: tiling -> floating -> scrolling. One press gets you floating.

Changing the default only affects empty workspaces. Workspaces that already
have windows keep their layout.

## Under the hood

Hyprland has no "floating" layout. Omarchy fakes one: on a floating workspace
it floats every window through a window rule, turns on the titlebar plugin, and
records the mode itself. On a 4.5 install the pieces are in:

- `/usr/share/omarchy/default/hypr/bindings/tiling.lua` binds `SUPER + L` to
  `omarchy-hyprland-workspace-layout-toggle`
- `/usr/share/omarchy/default/hypr/workspace-modes.lua` holds the per-workspace modes
- `/usr/share/omarchy/default/hypr/workspace-layouts.lua` restores saved layouts at startup

## Related

- [omarchy-plugin-anatomy.md](../omarchy-plugin-anatomy.md)
- Fullscreen desktop, a different kind of "simpler" view: `omarchy toggle fullscreen desktop`
  hides the top bar and removes gaps.
