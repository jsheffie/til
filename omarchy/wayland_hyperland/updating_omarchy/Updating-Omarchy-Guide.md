# Updating Omarchy

Written against Omarchy 4.5.0-3 (stable channel) on boomer and lucy, December
2026. Both are btrfs + Limine + snapper installs, so rollback via snapshots
works.

Logs per machine: [updated_lucy.md](updated_lucy.md), [updated_boomer.md](updated_boomer.md).

## TL;DR

```bash
omarchy update available   # e.g. "omarchy 4.5.0-3 -> 4.6.0-1"
omarchy update             # alias: omarchy up. Or Super + Space > Update > Omarchy
# reboot when it asks, then add a row to updated_<host>.md
```

Never update with plain `sudo pacman -Syu` or `yay -Syu`. That skips the
snapshot, the Omarchy migrations, and the boot check. Omarchy installs a
pacman guard (`omarchy update pacman guard`) to push you back to `omarchy update`.

## Before you start

1. Read the release notes for the version you're getting:
   <https://omarchy.org/news/> (for example
   [4.6](https://omarchy.org/news/2026/12/omarchy-4-6/) changes the
   `Super + L` order and drops `Super + P`).
2. Plug in the laptop and leave time for a reboot.
3. Commit or push anything you care about. A snapshot rolls back the system,
   not your home directory.
4. Record the current state in the machine's log (the commands are at the top
   of each log file).

## What `omarchy update` does

From `/usr/share/omarchy/bin/omarchy-update`, in order:

1. Logs everything to `/tmp/omarchy-update.log` and takes an update lock.
2. Checks free disk space (`omarchy update requires free space`).
3. Asks to confirm (skip it with `-y`), then asks for sudo once and keeps it
   alive for the whole run.
4. Prunes the pacman cache, then **takes a snapper snapshot** (`omarchy snapshot create`).
5. Stops the machine from sleeping during the update.
6. Updates the dev checkout if one is linked, refreshes keyrings.
7. Upgrades system packages with pacman, which pulls the new `omarchy` package.
8. Restarts the shell if migrations are pending, then runs **`omarchy migrate`**.
   Migrations update your configs to match the new version.
9. Removes orphaned packages, checks the log for known failures.
10. Restarts the services that need it and runs your `post-update` hooks
    (`~/.config/omarchy/hooks/post-update.d/`).
11. Updates mise tools and AUR packages.
12. **Verifies the boot files** (`omarchy update boot`). If that fails, it tells
    you not to reboot.
13. Offers a reboot if the kernel or other core packages changed.

## After the update

```bash
omarchy version                 # confirm the new version
omarchy update analyze logs     # re-check the log for known problems
omarchy migrate --pending       # should print nothing
```

Then add a row to `updated_<host>.md` with the date, version, kernel,
Hyprland, and anything that broke or changed.

## If something goes wrong

- **The update stopped with an error:** read the red message, fix what it
  says, and run `omarchy update` again. The full output is in
  `/tmp/omarchy-update.log`, which is gone after a reboot. Copy it somewhere
  first if you need it.
- **`error: failed to commit transaction (conflicting files)`:** a package
  wants to install files that a *different installed package* owns. Pacman
  aborts before changing anything ("no packages were upgraded"). Omarchy's
  automatic retry only clears files no package owns, so you have to fix this
  one yourself. See which package owns the files
  (`... exists in filesystem (owned by X)`), check that X is no longer needed
  with `pacman -Qi X`, remove it with `sudo pacman -R X`, and run
  `omarchy update` again.
  - Happened on lucy, 2026-12-06 (4.5.0-3 -> 4.6.0-1). `google-cloud-cli`
    moved from the AUR into Arch `[extra]`. The new package includes `bq`, so
    it clashed with the old AUR split package `google-cloud-cli-bq`. Fix:
    `sudo pacman -R google-cloud-cli-bq`. The AUR split packages
    (`-bq`, `-gsutil`) no longer exist. The `[extra]` package has no `gsutil`
    (use `gcloud storage` instead).
- **It says the boot files failed verification:** don't reboot. Fix it and
  rerun `omarchy update` until it finishes.
- **The system is broken after the reboot:** roll back with a snapshot.
  1. Reboot and pick the pre-update snapshot in the Limine boot menu.
  2. Once that boots, accept the restore prompt, or run `omarchy snapshot restore`.
  3. The restore covers system packages and `/etc`, not `~` or `~/.config`.
     If a migration already rewrote a config, you may need to fix it by hand.
  4. Manual: [System snapshots](https://learn.omacom.io/2/the-omarchy-manual/101/system-snapshots).
- **Help:** <https://omarchy.org/discord>

## Related commands

| Command | What it does |
| --- | --- |
| `omarchy update -y` | Update without the start prompt (still asks for sudo) |
| `omarchy update available` | Show whether an update is available |
| `omarchy version channel` | Show the channel (`stable`) |
| `omarchy channel set <stable\|rc\|edge\|dev>` | Switch channel, e.g. `rc` to try a release early |
| `omarchy update firmware` | Firmware updates through fwupd (not part of `omarchy update`) |
| `omarchy update orphan pkgs` | Review orphaned packages yourself |
| `omarchy update restart` | Ask about restarting services and rebooting again |

## Updating both machines

Update one machine first, use it for a bit, then update the other.

You can update over SSH, but it needs a login shell. A plain
`ssh lucy omarchy ...` fails with `OMARCHY_PATH: unbound variable`:

```bash
ssh -t lucy 'bash -lc "omarchy update"'
```

If the reboot breaks something, though, you have to fix it at that machine's
keyboard, so updating locally is safer.
