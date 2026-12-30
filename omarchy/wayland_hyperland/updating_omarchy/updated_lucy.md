# Omarchy update log: lucy

Add a row after every `omarchy update`. Procedure: [Updating-Omarchy-Guide.md](Updating-Omarchy-Guide.md).

Gather the values with:

```bash
omarchy version                          # Omarchy version
pacman -Qi omarchy | grep 'Install Date' # when that version was installed
omarchy version pkgs                     # last full system upgrade
uname -r; pacman -Q hyprland             # kernel, Hyprland
```

| Date | Omarchy | Kernel | Hyprland | Channel | Notes |
| --- | --- | --- | --- | --- | --- |
| 2026-11-28 | 4.5.0-3 | 7.2.15-4-omarchy | 0.56.2-4 | stable | Baseline, recorded 2026-12-06. Package built 2026-11-04, installed 2026-11-28 11:06 CST. Previous full upgrade 2026-11-04. 4.6.0-1 available. |
| 2026-12-06 | 4.6.0-1 | 7.3.6-11-omarchy | 0.57.2-12 | stable | `omarchy update` from 4.5.0-3. Package built 2026-12-04, installed 2026-12-06 16:59 CST, rebooted 17:02. First run failed with conflicting files (`bq`): `google-cloud-cli` moved from AUR to `[extra]` and clashed with AUR `google-cloud-cli-bq`. Fixed with `sudo pacman -R google-cloud-cli-bq`, reran. Now `google-cloud-cli` 594.0.1-2 (no `gsutil`). No pending migrations. |
