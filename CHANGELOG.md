# Changelog

What changed in each release of The Gallery. Versions follow
[Semantic Versioning](https://semver.org); while the version starts with 0,
a minor release (0.2, 0.3) may change how things work, and its notes say how
to carry your setup across. `gallery version` prints the version you have.

## 0.10.8 (2026-12-17)

- Fix: a new window no longer comes up small and untiled on a Desktop
  holding a window left behind by a restart. Such a leftover (Calendar, after
  a reboot) is still counted as a tile by yabai, but Accessibility can no
  longer reach it, and it can break its Desktop's tiling tree: the windows
  there drop out of the tree, and a window opened there (the agent key)
  lands outside it. The Ghost Windows check now treats such a leftover as
  harmful when windows that have dropped out of the tree sit beside it on a
  Desktop in view. It relaunches the leftover's app first, then puts those
  windows back in the tree. A leftover with no such windows beside it is
  still left alone.

## 0.10.7 (2026-12-17)

- Fix: the homes of apps you no longer use no longer pile up on one Desktop.
  The automatic save kept the home of every app that had ever had one, so
  after a restart, when macOS reopened several such apps, all of them were
  placed on that Desktop and tiled into slivers. A home carried from an
  earlier save is now marked `# absent since <date>` in `rules.local` and
  dropped once its app has had no window for 14 days
  (`GALLERY_HOME_CARRY_DAYS`). An app with any window, minimized included,
  keeps its home. Homes carried from before this release start counting
  from your first save after updating.
- Fix: the tile shapes are saved reliably. yabai now and then returns a
  window list that is not valid JSON, and every other half-hourly save of
  the tile shapes failed on it. The Gallery now asks yabai again, up to
  three times.

## 0.10.6 (2026-11-14)

- Fix: a window brought back from the Dock no longer ends up floating, with
  the next window opened on its Desktop taking the whole display and covering
  it. A minimized window reports itself as a dialog while it sits in the
  Dock, and the half-hourly desktop autosave (and `gallery home save`,
  `home apply`, a yabai start) re-applied every yabai rule to the open
  windows, so the rule that floats dialogs marked it as never-tiled for good.
  The Gallery now applies only its own home rules, and yabairc leaves the
  dialog rule to act when a window is created. A window already caught is
  tiled again with `super + t`. Apply a rule of your own by its label
  (`yabai -m rule --apply <label>`), never with a bare `rule --apply`.

## 0.10.5 (2026-11-13)

- Fix: an empty tile that shows only wallpaper is now found and repaired. A
  window macOS restores at login can end up on its Desktop, tiled by yabai
  and known to Accessibility, yet never drawn; the tiles around it then leave
  a gap. The Ghost Windows check lists such a window as `undrawn` and
  relaunches its app like any other ghost (same grace period, `NO_RELAUNCH`
  list and one-attempt limit). It acts only when the window is missing from
  the on-screen list in two samples and another tile is confirmed on screen.

## 0.10.4 (2026-11-12)

- Fix: starting an app whose window was closed on another Desktop no longer
  throws you to that Desktop. Some apps (Screen Sharing) only hide a closed
  window, still tied to the Desktop it was closed on; started again from
  elsewhere, the window came back over there and macOS switched to it. The new
  `~/.config/yabai/window-here` brings a window that returns on a Desktop out
  of view to the Desktop you are on. The view may flick to the old Desktop and
  back, since macOS starts its switch first. A window that is open on another
  Desktop stays there, and the app keys still take you to it.

## 0.10.3 (2026-11-10)

- Fix: focus now follows a Desktop switch. super+N changed what the display
  showed but left focus behind, on the Desktop just left or on the other
  display, so the next new window (the agent key, super+return) opened there.
  Each switch is now followed by the new `~/.config/skhd/space-focus <index>`,
  which focuses the front window of the Desktop in view, or its display when
  the Desktop is empty. Desktop keys of your own in `local.skhd` (for a second
  display, say) can call it the same way after they switch.

## 0.10.2 (2026-11-04)

- `ctrl-x` in the theme picker now offloads the highlighted theme at once,
  with no confirmation; the outcome replaces the header's first line. The
  refusals stay (the current theme, a theme with no copy elsewhere), and
  `gallery theme restore <name>` undoes an offload. Esc simply closes the
  picker again.

## 0.10.1 (2026-11-04)

- Fix: after the second `ctrl-x` in the theme picker, the outcome line
  ("<theme> offloaded, ... freed") did not appear when the list was left
  empty, as it is when the search matched only the theme just offloaded:
  fzf skips a header refresh whose `{1}` is empty. The outcome (and a
  refusal's reason) now goes up without it.

## 0.10.0 (2026-11-04)

- Offload a theme: `gallery theme offload <name>`, or `ctrl-x` twice in the
  theme picker, removes a theme from this Mac when a copy is kept elsewhere,
  and `gallery theme restore <name>` brings it back (`gallery theme
  offloaded` lists them). The first `ctrl-x` shows what it frees and where
  the copy is; Esc or moving to another theme cancels. The current theme
  and a theme nothing keeps are refused. Vendored Omarchy themes are kept by
  the installer (now listed in `state/vendored-themes`; an offloaded one is
  not reinstalled); other themes by a hook in
  `~/.config/gallery/hooks/theme-offload.d/` (see docs/THEMES.md).
- The theme picker opens and moves faster. It lists the themes once instead
  of three times, reads the console, widget and border prefs in one go, and
  draws the palette without a hundred subprocesses per key; the preview
  shows a downscaled copy of each wallpaper (cached in
  `~/.config/gallery/cache/theme-previews`, filled in the background when
  the picker opens) instead of decoding the 5K original on every move.
  `gallery theme list` is about six times quicker.

## 0.9.0 (2026-11-02)

- The wallpaper picker previews a left/right pair as the whole panorama:
  both halves side by side with a black strip for the bezels, instead of the
  left half alone. The stitched preview is drawn once (AppKit, no extra
  install) and cached in `~/.config/gallery/cache/pair-previews`; a changed
  half draws a new one. The preview label reads `<stem>  pair, 2 x WxH`.
- Enter in the wallpaper picker now applies the wallpaper and keeps the
  picker open, so several can be tried in a row; the "(current)" mark moves
  and the cursor stays put. Esc closes it, or returns to the theme picker.

## 0.8.2 (2026-11-01)

- Fix: the wallpaper picker showed no preview for a left/right pair and
  Enter did nothing. `gallery bg list` labelled a pair "(+ right)" even
  when piped, and the picker used that label as the file name. The label
  now appears only in a terminal; piped output is bare file names again.

## 0.8.1 (2026-11-01)

- Fix: the Space sync for a left/right pair found nothing on a real Mac and
  was skipped, so other Spaces kept the old wallpaper. macOS writes a
  per-screen picture into each display's visible Space, not the primary
  one; the sync now looks there, and a Space's default picture follows the
  display it belongs to.

## 0.8.0 (2026-11-01)

- New: left/right wallpaper pairs. Two images in a theme's `backgrounds/`
  named `<stem>.left.<ext>` and `<stem>.right.<ext>` are one entry for
  `gallery bg list|set|next|prev` and the wallpaper hook; choosing either half
  puts the left picture on the leftmost display and the right one on the next
  (further displays get the right one, a single display the left one). Every
  Space follows, per display. A lone `.left`/`.right` file stays an ordinary
  image, and single images are applied exactly as before. The login pass no
  longer re-applies the wallpaper just because the two displays differ.

## 0.7.1 (2026-11-01)

- `gallery present --reload <url>` reloads the page if it is already open in
  the presenter (a dev server restarted after an edit) instead of adding a
  tab. A page counts as already open whatever its `#...` part, so a slide
  deck that keeps its current slide in the address is found, and keeps that
  slide when reloaded. urban-hyperframes' `uhf present` uses it: restarting
  the presenter after every edit no longer leaves a new Safari window each
  time.

## 0.7.0 (2026-11-01)

- New: the presenter. A page an agent opens for you -- a Claude artifact such
  as a UI mockup -- no longer lands among the tiles as one more Safari
  window. It floats centred above them, like the theme picker, in one Safari
  window per Desktop; every further page becomes a tab in that window, so
  several artifacts published at once never stack windows, and one close
  dismisses them all. The presenter is always a normal window, so a page no
  longer opens signed out because a Private Browsing window was in front.
  The page opens on the Desktop of the agent that published it, next to its
  conversation, not on the one you are looking at, and your focus is left
  alone when you are working elsewhere; two agent hooks announce the pages
  (`gallery present hint`, see docs/CUSTOMIZING.md for Claude Code's).
  Tile the window (super+t) to keep it. `gallery present <url|file>` sends a
  page there yourself; `gallery present on|off|status`. Which pages: Claude
  artifact links by default, your own patterns in `state/presenter.json`.
  Safari only.
- Installing this release changes `yabairc` (a new signal), so the installer
  restarts yabai once, saving and restoring the layout around it.

## 0.6.3 (2026-10-31)

- Fixed: after a restart the windows were not put back on their Desktops.
  The login pass knew each login by loginwindow's process id, but macOS
  gives loginwindow the same id at every boot, so the pass took the new
  login for one it had already handled and did nothing. A login is now
  known by loginwindow's id and start time.
- Fixed: rebuilding a Desktop's saved tile shape after a restart could move
  its windows to another Desktop. When a Desktop could not be rebuilt, the
  windows set aside for the rebuild were dropped onto the Desktop in view
  (Signal and Telegram from Desktop 10 landed on Desktop 7); they now go
  back where they were, and only the Desktops in view are rebuilt: yabai
  does not lay out a Desktop that is not, and a rebuild there left a broken
  tiling behind. The others keep yabai's own split until you visit them.

## 0.6.2 (2026-10-30)

- The tree guard no longer gives up on a Desktop because a rebuild ran
  while the screen locked (nothing can be resized then); it tries again at
  the next change.

## 0.6.1 (2026-10-30)

- Fixed: removing a Desktop in Mission Control could leave the Desktop you
  were on with a broken tiling: a window shrunk into a corner and others
  overlapping it. The tree guard, which rebuilds such a Desktop, saw the
  gap but took the windows still moving for a recovery and left it. It now
  measures again until the Desktop has settled, then rebuilds it.

## 0.6.0 (2026-10-30)

- Desktops are now remembered by monitor. Each save notes every Desktop's
  monitor by its permanent id and its place on that monitor, and after a
  login windows, terminals and tile shapes go back there whatever the
  Desktop's number is now. Before, adding or removing a Desktop on the main
  display, or making another display the main one, sent windows to the
  wrong Desktops. The home rules in `rules.local` load only while the
  numbers are unchanged; run `gallery home save` once (or let the automatic
  save do it) so the saved files carry the monitors.

## 0.5.2 (2026-10-30)

- Fixed: a web app added to the Dock from Safari was often saved as "Web
  App", the name yabai gives the generic process it runs in, so it could not
  be put back or started again. The Gallery now uses the name macOS gives
  the app (Outlook), when saving, reopening and placing windows.

## 0.5.1 (2026-10-30)

- Fixed: a web app added to the Dock from Safari (Outlook, say) came back
  after login without a window. The save recorded Safari's generic Web
  App.app for it; it now records the app's own bundle in ~/Applications.
- The look at iTerm2's windows during a save gives up after 10 seconds, so
  macOS's one-time question whether Hammerspoon may control iTerm2 cannot
  hold up a save before sleep.

## 0.5.0 (2026-10-30)

- Terminals come back with what ran in them. `home save` notes for each
  iTerm2 window whether a Claude Code agent runs in it (and which session)
  or a shell (and its folder), in `~/.config/yabai/home-terminals.json`.
  With `gallery home reopen on`, the login opens one window per saved
  terminal on its saved Desktop instead of iTerm2's empty restored windows:
  agents resumed with `claude --resume` (idle, the conversation intact),
  shells in their folder. `gallery home reopen` lists them. The automatic
  save now also saves when an agent starts or ends.

## 0.4.1 (2026-10-30)

- Fixed: `gallery home reopen` could not start an app whose name differs
  from its file (iTerm2 is iTerm.app) before a save had recorded where it
  is. It now asks Launch Services for the app.

## 0.4.0 (2026-10-30)

- The Gallery can reopen your apps after a login instead of macOS:
  `gallery home reopen on` (per Mac, off by default). macOS starts every app
  at once while yabai is still starting, which is how windows ended up on
  Desktop 1; the Gallery waits for yabai and an unlocked screen, then starts
  the apps of the last save one at a time and puts each window on its
  Desktop. It needs "Close windows when quitting an application" off in
  System Settings > Desktop & Dock so the apps restore their windows;
  `gallery home reopen` shows both macOS settings and the apps it would
  start. `home save` now also writes `~/.config/yabai/home-apps.json`.

## 0.3.2 (2026-10-30)

- Homes now exist only while the Mac logs in. Once the after-login pass has
  put your windows back, the home rules and signals are taken out of yabai
  and `rules.local` loads nothing until the next login, so no window is ever
  moved to another Desktop during the day: not a dialog or floating window
  of a pinned app, and not a Safari window whose title changed to one with
  a home (both still could in 0.3.1). Run `gallery home save` once to
  rewrite `rules.local` in the new form (the automatic save does it too).
- `gallery home apply` moves every window back to its saved Desktop as a
  one-off, then unloads the homes again.

## 0.3.1 (2026-10-30)

- Fixed: starting an app (Outlook from the Dock, say) threw you to its home
  Desktop. Homes now only place windows while the Mac logs in; once the
  after-login pass has put your windows back, every new window opens on the
  Desktop you are on, an app's first window too.

## 0.3.0 (2026-10-30)

- Your desktop is saved automatically, on every Mac: every half hour and
  just before the Mac sleeps, shuts down, restarts or logs out, so the next
  login finds the windows where you left them. Before, a Desktop layout was
  only as fresh as your last `gallery home save`. Guards keep a scattered,
  half-closed or unchanged desktop from being saved; each day's last save
  is kept for 14 days in `~/.config/yabai/home-history/`. If you set up a
  scheduled `gallery home save` of your own, remove it.
- After a login every window goes back to the Desktop it was on, terminals
  and Finder included (they have no home rule, so they all opened on the
  first Desktop). Windows of one app are matched by title, else in opening
  order.
- Finder roams like the terminals and gets no home rule: a folder opened on
  one Desktop no longer throws you to Finder's home Desktop.
- `gallery home save` now says when it could not save the tile shapes,
  instead of failing silently.

## 0.2.0 (2026-10-28)

- Two new themes from Omarchy: starship and jade-horse, with their
  wallpapers. Every existing theme stays, osaka-jade too (upstream replaced
  it with jade-horse). Run `./install.sh` to get them; it fetches the new
  wallpapers.
- Fixed: an update stopped halfway when a folder the Gallery keeps in step
  with its own copy (the agent skill, a plugin, the Spoon) held a link to a
  folder: making the backup copy followed the link and failed. Such a link
  is now backed up as a link, like any other stray file, and the update
  runs to the end. A plain `ln -s` of the skill onto its existing link
  leaves exactly such a link inside the skill folder.
- super + shift + f opens Finder at the home folder: Omarchy's file-manager
  key. The super + o keys (home, Downloads, Desktop) stay.
- Fixed: an app key pressed on an empty Desktop did nothing when the app was
  already open on another one. The app keys now go through
  `~/.config/skhd/app-focus`, which takes you to the app's window (on any
  Desktop or display, minimized or hidden), or starts the app and follows
  its first window. To carry it across, change your own `open -a X` keys in
  `local.skhd` to `"$HOME/.config/skhd/app-focus" X`.
- Fixed: a new browser window (super + b, Cmd-N) on an empty Desktop was
  thrown onto the browser's home Desktop. A home rule now settles only an
  app's first window; a later one stays where you opened it. Run
  `gallery home save` once to install the signal that does this.
- `gallery home save --keep-absent` keeps the home of an app that has no
  window open right now; only plain rules are kept, never title rules.
- The docs said the browser roams by default; only terminals do.
- The agent skill now covers questions as well as changes: it tells the
  agent to answer "which key does what" from the live key list
  (`~/.config/skhd/Tiler-Keys.md`), and the README says so.
- Fixed: the windows on a second display could be re-tiled in a new order
  when windows opened or closed elsewhere. The tiler's gap repair had
  remembered that display as larger than it is, after a window once hung
  over its edge; the remembered area is now kept within the display.

## 0.1.0 (2026-10-04)

The first public release.

- **Tiling.** New windows tile themselves (yabai), with left Option as super
  and Omarchy's key bindings (skhd). The focused window wears an outline in
  the theme's accent colour (JankyBorders, or Hammerspoon before macOS 14).
  super + space opens Learn, a set of cheat sheets that includes one built
  from the live key bindings.
- **Themes.** 22 of Omarchy's themes, applied at once to the terminal
  (iTerm2, Ghostty, kitty or WezTerm), the focus outline, the wallpaper,
  btop, superfile and the font. Each terminal's own settings are backed up
  and come back on `gallery console native`, `gallery off` or uninstall.
- **Coding agents.** shift + ctrl + super + a opens your agent (Claude Code,
  Codex, Gemini CLI, Copilot CLI, opencode, crush or any other CLI) in a new
  tile, started in `~/Work` or a folder you choose with `gallery agent dir`.
  An agent skill, linked into `~/.agents/skills` and `~/.claude/skills`,
  tells the agent how to change the Gallery safely.
- **Desktop homes.** `gallery home save` records which Desktop each app
  lives on and each Desktop's tile shape. After a login the Gallery puts
  both back at the first quiet moment and re-syncs the wallpaper on every
  Desktop.
- **Plugins.** A plugin host modelled on Omarchy 4's runs floating terminal
  tools, background services and unmodified Omarchy QML plugins (such as
  Radio Atlas). `gallery add` installs a plugin from git.
- **Try it and leave.** `gallery off` puts the windows back where they were
  and stops the tiling until `gallery on`. `./install.sh --uninstall`
  restores every file the installer replaced or edited.
