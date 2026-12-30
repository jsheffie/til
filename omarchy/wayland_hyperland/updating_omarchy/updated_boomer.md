# Omarchy update log: boomer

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
| 2026-11-04 | 4.5.0-3 | 7.2.15-4-omarchy | 0.56.2-4 | stable | Baseline, recorded 2026-12-06. Package built and installed 2026-11-04 (22:48 CST). Last full system upgrade 2026-11-27 17:06. 4.6.0-1 available. |
