# Hundreds of saved tab groups can crash Chrome ( and how to bulk delete them )

Chrome kept dying about 8 seconds after I opened a window in my work profile.
Every other profile was fine. The cause turned out to be 481 saved tab groups,
480 of them pinned to the bookmarks bar.

## Where they came from

Every tab group in Chrome is now a "saved tab group". It syncs, and by default
it is pinned to the bookmarks bar. If you close the tabs of a group ( instead of
ungrouping them first ) the group stays behind as a closed, saved, pinned group.

The Claude in Chrome extension opens a tab group per session and titles it
`⌛Claude` while working and `✅Claude` when done. Run a lot of sessions and they
pile up: 453 in one month for me. Only about 10 fit in the bar, the rest hide
behind the "Tab groups" overflow button, so I never noticed.

## Why that crashes

- Changing one pinned group ( create, delete, pin ) makes Chrome rewrite the
  position of every other pinned group. I saw 432 and 474 group records updated
  in the same instant.
- When sync hands Chrome a batch of those updates, the bookmarks bar re-sorts
  every group button once per update, on the UI thread.
- With ~480 groups that loop spins for several seconds and Chrome aborts.

The crash report is not much help on its own. It is an `EXC_BREAKPOINT (SIGTRAP)`
on `CrBrowserMain` with nothing but `ChromeMain + <offset>` frames, because the
official build has no symbols.

## How I found it

1. Crash reports live in `~/Library/Logs/DiagnosticReports/Google Chrome-*.ips`.
   All of them had the same stack, so it was one bug and not random.
2. Reproduce with logging from a terminal:

       "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
         --enable-logging=stderr --v=0 --profile-directory="Profile 1" --new-window

3. No symbols, but `lldb` can still disassemble the framework binary around
   each frame offset, and it prints the string literals the code refers to.
   Those include source file names:

       lldb -b -o 'target create --arch arm64 ".../Google Chrome Framework"' \
               -o 'disassemble --start-address 0x8a08c10 --end-address 0x8a08d00'

   That named `saved_tab_group_bar.cc`, `tab_group_sync_service_impl.cc` and
   `ui/views/view.cc`.
4. Launching with `--disable-sync` did not crash, which pointed at sync as the
   trigger.
5. The groups are stored in `<profile>/Sync Data/LevelDB` under keys starting
   with `saved_tab_group-dt-`. Counting those gave the 481.

Things that looked like the cause and were not: the `extension-function-caller`
crash key ( it only means an extension call was in flight ), and the Claude
desktop native messaging host.

## Bulk deleting them

Chrome has no bulk delete. There is no extension API for closed saved groups,
and `chrome://tab-group-home` is disabled in Chrome 158. By hand it is right
click, "Delete group", one at a time.

So I scripted the right click with System Events:
`chrome-delete-saved-tab-groups` in `jds_config/bin`.

    chrome-delete-saved-tab-groups --window huvrdata.com          # dry run
    chrome-delete-saved-tab-groups --window huvrdata.com --yes    # delete closed "Claude" groups

Gotchas:

- The terminal needs Privacy & Security -> Accessibility, and Automation ->
  System Events.
- macOS only shows System Events the windows on the visible space. If you
  switch spaces mid run the script cannot see the Chrome window any more.
- The bookmarks bar has to be showing ( it does on a New Tab page ).
- It uses Chrome's own delete, so the deletions sync to other machines.

## Keeping it from coming back

- `chrome://settings/appearance` has a setting to stop auto pinning new tab
  groups to the bookmarks bar.
- Ungroup the tabs before closing them. Closing a grouped tab keeps the group.
