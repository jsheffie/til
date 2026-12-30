# How to make the active tab easier to see in Chrome

In dark mode the selected tab is dark gray on near-black. With a dozen tabs open
I could not tell which one I was on. Chrome has no "highlight the active tab"
setting, but a theme can do it, and a theme is just a folder with a
`manifest.json` in it.

![muted gold active tab on a near-black tab strip](high-contrast-active-tab.png)

## The theme

```json
{
  "manifest_version": 3,
  "name": "High Contrast Active Tab",
  "description": "Muted gold active tab on a near-black tab strip, so the selected tab is obvious.",
  "version": "1.1",
  "theme": {
    "images": {
      "theme_toolbar": "images/toolbar.png"
    },
    "colors": {
      "frame": [20, 20, 20],
      "frame_inactive": [35, 35, 35],
      "toolbar": [53, 54, 58],
      "tab_text": [0, 0, 0],
      "tab_background_text": [170, 170, 170],
      "bookmark_text": [225, 225, 225],
      "toolbar_button_icon": [210, 210, 210]
    }
  }
}
```

## Coloring the tab but not the toolbar

The `toolbar` color paints the active tab, the toolbar and the bookmarks bar, so a
bright color there is blinding. The way around it is the `theme_toolbar` image:
Chrome paints one image down through all three. Mine is 32x1000, muted gold for the
top 56px ( all that shows in the tab ) and the toolbar gray below that.

56 is exact on Chrome 151 for macOS: 55 leaves a gap under the tab and 57 leaks a
gold line across the toolbar.

It all lives in `jds_config/chrome/high-contrast-theme`, including the
`make-toolbar-image` script that writes the image.

## Loading it

1. Open `chrome://extensions`
2. Turn on **Developer mode** ( top right )
3. Click **Load unpacked** and select the folder

Themes are per profile, so repeat this in each profile that should have it. A
different tab color per profile also makes the profiles easy to tell apart.

To undo it: `chrome://settings/appearance` -> Theme -> Reset to default.

## Gotchas

- Chrome loads the theme from that path, so don't move or delete the folder.
- Chrome writes a `Cached Theme.pak` into the folder. Add it to `.gitignore`.
- Check an unfocused window too. There Chrome draws the new tab `+` button in
  `toolbar_button_icon`, so black icons disappear on a dark `frame_inactive`.

## Without a custom theme

- New tab -> **Customize Chrome** -> pick a saturated color, or Light mode.
- `Cmd+Shift+A` searches the open tabs by full title.
