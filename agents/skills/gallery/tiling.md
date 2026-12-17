# Tiling

## Settings and rules: `~/.config/yabai/yabairc.local`

Plain `sh`, sourced by `yabairc` after the shipped settings, so a value set
here wins. The installer never creates it; start from the template if the
user has none (the checkout's `tiler/yabairc.local.example` lists every
shipped setting with its value: `layout`, `window_placement`, `split_ratio`,
`auto_balance`, `window_gap` and the four paddings (all 8), the mouse
settings).

```sh
yabai -m config window_gap 12
yabai -m config top_padding 12
yabai -m rule --add label=never-tile-spotify app="^Spotify$" manage=off
```

Every rule needs a `label`, so running the file again replaces it instead of
adding a duplicate.

## Applying without a restart

Never restart yabai to apply a change without the user's go-ahead: it loses
the layout of every Desktop. Run the same lines live, and keep them in the
file so they survive the next start:

```sh
yabai -m config window_gap 12     # takes effect at once
sh ~/.config/yabai/yabairc.local  # or re-run the whole file
yabai -m rule --apply my-label    # apply ONE rule to windows already open
```

Always name the rule (its `label=`). A bare `yabai -m rule --apply` re-runs
every rule, and the rule that floats dialogs then catches each minimized
window (it reports itself as a dialog while it is in the Dock): brought back,
it floats and the next window on its Desktop covers it. If that has happened,
focus the window and press super + t to tile it again.

## Which Desktop an app lives on: `gallery home`

`~/.config/yabai/rules.local` holds one `space=N` rule per app. It is written
by `gallery home save` from the current layout, so the user arranges the
windows and then saves; do not hand-edit it (the next save overwrites it).

```sh
gallery home show                # window -> Space map, and the saved rules
gallery home save --dry-run      # preview
gallery home save                # write rules.local and apply it
gallery home apply               # move every window back home now
gallery home reopen              # status of the Gallery starting the apps after login
```

- Only apps with a window open when saving get a home; an app that is not
  running loses its old rule (unless `--keep-absent`). Say so before saving.
- Terminals and Finder roam (`--roam A,B` adds to the list). `--keep-absent` keeps
  the old plain rule of an app with no window open now, marked
  `# absent since <date>`, for up to 14 days without any window
  (`GALLERY_HOME_CARRY_DAYS`); then it is dropped.
- Homes are for the login: rules.local loads only until the after-login
  pass is done (`gallery home _settled`, or 20 min after login), then the
  rules and signals are taken out of yabai, so mid-session every window opens
  where the user is. `gallery home apply` is a one-off move back home. App keys bound to
  `~/.config/skhd/app-focus` take the user to the app's window wherever it is. An app on
  several Desktops is pinned per window by title, which breaks when the title
  changes.
- `home save` also records every window's Desktop and each Desktop's tile
  shape in `~/.config/yabai/home-layout.json`. After a login the Gallery
  applies the rules once more at the first quiet moment, puts every window
  (terminals too) back on its saved Desktop, then rebuilds the shapes of the
  Desktops in view that hold the same apps (logged in
  `~/.config/gallery/gallery-home.log`).
- `gallery home reopen on|off|now|status` (per Mac, `state/home-reopen`): the login
  pass starts the last save's apps itself, one at a time after unlock, before placing
  them; needs "Close windows when quitting an application" off. Skip list:
  `~/.config/gallery/home-reopen-skip`. Bundles: `~/.config/yabai/home-apps.json`.
  Terminals (iTerm2): `~/.config/yabai/home-terminals.json` notes per window a Claude Code
  session (from `~/.claude/sessions/<pid>.json`) or a shell's folder; reopened as
  `claude --resume <id>` (idle) or a shell there, on the saved Desktop, only while iTerm2
  was not running.
- The Gallery saves by itself (`gallery home _autosave`): every half hour
  and before sleep, shutdown, restart or logout, skipping an unchanged,
  scattered or half-closed desktop. Rollback: the daily copies in
  `~/.config/yabai/home-history/<date>/`, then `gallery home apply`.
- A Desktop showing a different wallpaper from the rest: `gallery bg apply`
  syncs them all (the after-login pass does it too).
- Several displays: the snapshot and `home-terminals.json` note each Desktop's monitor
  uuid and place on it (`display_uuid`, `display_space`); `yabai-layout place` and
  `restore --remap` translate to today's numbers, so adding/removing a Desktop or a new
  main display is followed. rules.local (plain `space=N`) loads only while
  `gallery home _same-desktops` says the numbers still hold.
- Keep other rules in `yabairc.local`, not `rules.local`.

## Floating

super + t floats or tiles the focused window. System dialogs and utilities
float by design. To keep an app out of tiling for good, a `manage=off` rule
in `yabairc.local` (give it a `label=`), then `yabai -m rule --apply <label>`.

## The focus outline

```sh
gallery borders status
gallery borders width 8          # 1-12, default 5
gallery borders bright on        # mix the colour toward bright_foreground
```

The colour comes from the theme (`hyprland_active_border`, else `accent`).

## Repairs

super + shift + b balances the tiles; ctrl + super + r rebuilds the current
Space's tree. `gallery ghosts` lists windows yabai cannot see (born while the
screen was locked) and windows macOS does not draw although yabai tiles them
(an empty tile showing only wallpaper); `gallery ghosts fix` relaunches
their app.
