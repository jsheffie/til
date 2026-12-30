# herdr-agent-grid plugin

A fullscreen "command center" popup for herdr: one card per agent, across every
workspace in the session, working agents first. Installed on lucy on 2026-12-14
(herdr 0.9.5) to answer "what is working, and in which workspace?" without
squinting at the sidebar.

- Repo: <https://github.com/jeffarese/herdr-agent-grid> (Rust, MIT)
- Plugin id: `herdr-agent-grid`, version 2.2.0
- Pinned commit: `ba0595c7d426375a5a6788f4ce55cc4c0385f965` (the `v2.2.0` tag)
- Open it: `ctrl+space a` (`prefix+a`)

## What a card shows

```text
╭─   07  claude ──────────────────────────╮
│ ✻ Opus 5.5@high                         │   harness icon, model@effort
│ AI-Robert-Gedies                        │   tab / pane name
│ Last  Bash  ·  returned                 │   last tool call
│ Time  12h 35m  ·  Call 12h 04m          │   session age, time since last call
│ API   ≥~$1.20  ·  ≥4.1m tokens          │   API-equivalent cost, tokens
│ ○ IDLE  h6-Robert-review                │   state + workspace label
│ » No, the issue does ask for it to sta… │   latest assistant message
╰─────────────────────────────────────────╯
```

The header has the totals: `1 ACTIVE / 25 TOTAL`, a working / done / idle count,
and `25 agents · 20 workspaces`. The footer repeats the selected card's
workspace.

- There is no setting for which fields a card shows (v2.2.0 has no config file,
  only the env vars below). It is decided by card height, in `src/view.rs`:

  | Card height | Where the workspace goes |
  |---|---|
  | 12+ rows | its own line under the name, state badge on the right |
  | 9 to 11 rows | on the state row (as in the card above), unless the agent has subagents, which take that slot |
  | under 9 rows | dropped, the latest message takes the slot |

  Cards shrink as more agents share a page. To get taller cards: `d` hides
  completed and idle agents, `/` filters, or make the window bigger. The footer
  always shows the selected card's workspace. On lucy's full-size window
  (about 310x58) cards are 16 rows, so the workspace always has its own line.
- The name line is the **tab** label, falling back to the terminal title when
  the tab has none. It is not the pane name, so two agents in one tab show the
  same name.
- Cost is an estimate from bundled model rates and local Claude / Codex logs,
  not a bill. `~` estimated, `≥` partial, `Unavailable` for unknown models.

## Keys inside the grid

| Key | Action |
|---|---|
| arrows or `h/j/k/l`, Tab | select a card |
| Enter or click | jump to that agent's pane and close the grid |
| `/` | filter by name, task, workspace, status or tool |
| `d` | hide / show completed and idle agents |
| `z` | expand details for the selected card |
| `s` | show the selected agent's subagents as cards (`a` toggles all agents') |
| PgUp / PgDn, `[` / `]` | change page |
| `r` | refresh now |
| Esc / `q` | back out, clear filter, or close |

## Install (how it was done)

The herdr config and plugin list are managed from
`~/workspace/jds_config_omarchy/herdr` (see its `README.md` and `Makefile`), so
the install went through that repo instead of editing `~/.config/herdr` by hand.

1. Added the plugin to `PLUGINS` in the `Makefile`, pinned to the commit above:

   ```make
   PLUGINS := smarzban/herdr-file-viewer@78441da81e63d5fc416ab63fa99d006161595523 \
              jeffarese/herdr-agent-grid@ba0595c7d426375a5a6788f4ce55cc4c0385f965
   ```

2. Added the keybinding to `config.toml`:

   ```toml
   [[keys.command]]
   key = "prefix+a"
   type = "plugin_action"
   command = "herdr-agent-grid.open"
   description = "open agent grid"
   ```

3. Installed and reloaded:

   ```sh
   cd ~/workspace/jds_config_omarchy
   make -C herdr plugins   # herdr plugin install jeffarese/herdr-agent-grid --ref <commit> --yes
   make -C herdr install   # config check, diff, backup, copy to ~/.config/herdr, reload servers
   ```

4. Pressed `ctrl+space shift+r` in each open herdr window. `make install`
   reloads the **servers** only; keybindings are a **client** setting, so a
   window keeps its old keys until that in-UI reload.

The one-liner equivalent on a machine without the config repo:

```sh
herdr plugin install jeffarese/herdr-agent-grid --ref v2.2.0
herdr plugin action invoke herdr-agent-grid.open
```

### What the install runs

The manifest's only build step is `sh install.sh --prepare-only`. With `cargo`
on PATH (lucy has it, Rust 1.88+ needed) it builds from source with
`cargo build --release --locked`. Without `cargo` it downloads the release
binary for the platform and checks it against the release's `SHA256SUMS`.

`--prepare-only` stops there. It does **not** run the plugin's own
`herdr-agent-grid install`, which would link the plugin and write `Cmd+G`,
`prefix+A` and `Ctrl+Alt+G` bindings into `config.toml` itself. That is why the
binding above is added by hand.

The plugin has no startup hooks, event hooks or daemon. It only runs while the
popup is open.

## Where things live

| Path | What |
|---|---|
| `~/.config/herdr/plugins.json` | registry of installed plugins |
| `~/.config/herdr/plugins/github-installations/herdr-agent-grid-*/…/checkout` | the checkout and `bin/herdr-agent-grid` |
| `~/.config/herdr/plugins/config/herdr-agent-grid` | plugin config dir (empty, nothing needed) |
| `~/.config/herdr/config.toml.bak.20261214-230035` | live config from before the binding was added |

## Options

Environment variables, read by the plugin binary:

| Variable | Values |
|---|---|
| `HERDR_AGENT_GRID_ICONS` | `auto` (default), `font`, `unicode`, `ascii` |
| `HERDR_AGENT_GRID_MOTION` | `on` (default), `off` |
| `HERDR_AGENT_GRID_THEME` | `light` for darker accents on a light terminal |
| `HERDR_AGENT_GRID_CLAUDE_DIRS` | extra Claude config roots, `:` separated |

Panes inherit the herdr **server's** environment, so these have to be set where
the server starts, not in a shell inside a pane.

Try it without herdr data: `bin/herdr-agent-grid --demo` from the checkout.

## Useful commands

```sh
herdr plugin list                                     # installed plugins and pinned commits
herdr plugin action list --plugin herdr-agent-grid    # the one action: open
herdr plugin action invoke herdr-agent-grid.open      # open the grid without the key
herdr plugin log list --plugin herdr-agent-grid       # command logs if it fails to open
herdr plugin update herdr-agent-grid                  # refetch the recorded ref
```

`plugin update` refetches the ref recorded at install. That ref is a commit, so
it never moves: to upgrade, bump the commit in the `Makefile`, then
`herdr plugin uninstall herdr-agent-grid` and `make -C herdr plugins`.

## Uninstall

```sh
herdr plugin uninstall herdr-agent-grid
```

Then remove the `[[keys.command]]` block from `config.toml`, drop the entry
from `PLUGINS`, and `make -C herdr install`.

## Caveats

- megan does not have this plugin or binding yet. `herdr --remote` attaches use
  the client's keybindings, and plugins run on the server, so `prefix+a` only
  works from megan once megan's `[keys]` block has the same entry.
- Plugins are unsandboxed code running as your user. This one was read before
  installing (manifest and `install.sh` at the pinned commit).

## Alternatives looked at

| Plugin | Why not (for now) |
|---|---|
| `ivanusong/herdr-plugin-agent-overview` | fullscreen live terminal tiles grouped by workspace, but v0.1.0 and hides blocked agents |
| `baeroe/herdr-overview` | live tiles of every space, mirrors terminal content instead of summarising status |
| `douglascorrea/herdr-agent-inbox` | 80% popup tree under workspace headers, but also re-sorts the sidebar via a daemon |
| `loofare/herdr-portal` | board grouped by state, not by workspace |
| `hhdebb/herdr-radar`, `kriuchkov/herdr-scope` | enrich the sidebar only, not fullscreen |

Browse the rest at <https://herdr.dev/plugins> or
`gh search repos --topic herdr-plugin --sort stars`.
