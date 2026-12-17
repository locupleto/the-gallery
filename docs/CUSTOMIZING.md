# Making it yours

The one page for changing the Gallery to suit you: keys, tiling, themes,
wallpapers, fonts, terminals, plugins, the coding agent and the Learn sheets.
It says where your changes go so that an update or an uninstall does not lose
them, and gives short recipes. It links to the reference pages instead of
repeating them: the [README](../README.md) for what each part is,
[INSTALL.md](INSTALL.md) for the installer, [THEMES.md](THEMES.md),
[PLUGINS.md](PLUGINS.md) and [tiler/README.md](../tiler/README.md).
New to tiling? Start with [GETTING-STARTED.md](GETTING-STARTED.md); common
problems are answered in [FAQ.md](FAQ.md).

Contents: [What is yours](#what-is-yours-and-what-an-update-overwrites) -
[Keys](#keys) - [Tiling](#tiling) - [Themes](#themes) -
[Wallpapers](#wallpapers) - [Fonts and glass](#fonts-and-glass) -
[Terminals](#terminals) - [Plugins](#plugins) -
[AI agents](#ai-agents) - [Learn sheets](#learn-sheets) -
[Where to look next](#where-to-look-next)

## What is yours, and what an update overwrites

`./install.sh` copies files into place; running it again (an update) copies
them again. The rule is simple: files named after the Gallery are the
Gallery's and are overwritten, and every place meant for you is never
touched. Put lasting changes in the places marked "you".

| Path | Owner | Survives an update | Survives `--uninstall` |
|---|---|---|---|
| `~/.config/skhd/local.skhd` | you | yes, never overwritten | yes if you edited it; removed only while it is still the untouched seed copy |
| `~/.config/skhd/skhdrc`, `tiler.skhd`, `gallery.skhd` | Gallery | no, overwritten (an edited copy is saved first, see below) | removed; your original `skhdrc` comes back from `.gallery-bak` |
| `~/.config/skhd/learn`, `focus-dir`, `browser-window`, `app-focus`, `space-focus`, `learn.style.json`; `~/.config/yabai/yabai-layout`, `tree-guard`, `window-here` | Gallery | no, overwritten | removed |
| `~/.config/yabai/yabairc` | Gallery | no, overwritten | removed; your original comes back from `.gallery-bak` |
| `~/.config/yabai/yabairc.local` | you | yes, the installer never creates or touches it | yes |
| `~/.config/yabai/rules.local`, `home-layout.json` | you (written by `gallery home save`) | yes | yes |
| `~/.config/gallery/state/*.json` (font, glass, borders, console, terminal, agent, backgrounds, weather, widgets) | you, written by the `gallery` verbs | yes | yes; deleted by `--purge` |
| `~/.config/gallery/state/theme.*`, `terminals/`, `crystal.css` | Gallery, generated | rewritten on every render | kept; deleted by `--purge` |
| `~/.config/gallery/themes/<theme>` for a theme the Gallery ships | Gallery | `colors.toml` is overwritten; files you added (such as `backgrounds/`) stay | kept; deleted by `--purge` |
| `~/.config/gallery/themes/<your-theme>`, `themes/current` | you | yes | kept; deleted by `--purge` |
| `~/.config/gallery/plugins/gallery.*` (the bundled ones) | Gallery | no: each is synced to match the checkout; a file you added inside is moved to `backup/<timestamp>/` and an edit is overwritten | kept; deleted by `--purge` |
| `~/.config/gallery/plugins/<other>` (from `gallery add`, `gallery clone` or made by hand) | you | yes | kept; deleted by `--purge` |
| `~/.config/gallery/gallery.json` (enabled and disabled plugins) | you | yes | kept; deleted by `--purge` |
| `~/.config/gallery/hooks/theme-set.d/10-`, `20-`, `30-` (shipped hooks) | Gallery | no, overwritten | removed |
| `~/.config/gallery/hooks/theme-set.d/<your hooks>` | you | yes | kept; deleted by `--purge` |
| `~/.config/gallery/hooks/theme-offload.d/<your hooks>` (keepers for `gallery theme offload`) | you | yes | kept; deleted by `--purge` |
| `~/.config/gallery/state/offloaded/<name>/` (themes offloaded from this Mac) | Gallery, for you | yes; an offloaded theme stays offloaded | kept; deleted by `--purge` |
| `~/.config/gallery/sheets/` | you, except `Tiler-Keys.md`, which is generated | yes | kept; deleted by `--purge` |
| `~/.config/gallery/patches/`, `qml/`, `bin/render-theme.py` | Gallery | no, synced from the checkout (extra files go to `backup/<timestamp>/`) | kept; deleted by `--purge` |
| `~/bin/gallery`, `gallery-hs`, `gallery-tui`, `gallery-term`, `gallery-menu`, `gallery-borders`, `gallery-agent`, `gallery-qml` | Gallery | no, overwritten | removed; a file of yours they replaced comes back |
| `~/.config/gallery/agents/skills/gallery/` and the `gallery` links to it in the agents' skills folders | Gallery | no, synced from the checkout | links removed; the copy is deleted by `--purge` |
| `~/.hammerspoon/init.lua` | you; the Gallery owns only the block between `-- gallery:begin` and `-- gallery:end` | yes; only that block is rewritten, and only if it is out of date | the block is removed, and the file is restored if nothing else changed |

### Backups

- **`<name>.gallery-bak`**: your original of a file the installer replaced
  (`yabairc`, `skhdrc`, a `~/bin/gallery`...). Also made once, before the
  first edit, of files the Gallery edits in place (`init.lua`, btop and
  superfile settings, Ghostty and kitty configs). `--uninstall` puts it back.
  A second backup of the same name gets a timestamp suffix.
- **`<name>.gallery-edited.<timestamp>`**: you edited a file the Gallery
  owns, and an update (or an uninstall) is about to replace or remove it.
  Your version is kept beside it. If you find one, move the change into
  `local.skhd`, `yabairc.local` or a hook so it stops needing a copy.
- **`~/.config/gallery/backup/<timestamp>/`**: files an update would have
  deleted from a directory the Gallery owns (a file you dropped into a
  bundled plugin, a patch you put straight into `~/.config/gallery/patches/`).
  They keep their path below the timestamp, for example
  `backup/<timestamp>/.config/gallery/patches/<id>/...`. Nothing prunes this;
  delete old ones yourself.
- **`~/.config/gallery/state/install-manifest.tsv`**: every file the
  installer wrote, with its checksum and where its backup is. It is how an
  uninstall tells "unchanged, remove it" from "you edited it, keep it". Do not
  delete it.

### Uninstalling

```sh
./install.sh --uninstall --dry-run    # list what would be removed or restored
./install.sh --uninstall              # keeps ~/.config/gallery
./install.sh --uninstall --purge      # also deletes ~/.config/gallery
./install.sh --uninstall --keep-wallpaper
```

`--purge` deletes the whole of `~/.config/gallery/`, after everything else has
been restored. That includes what you added there: your themes and their
backgrounds, plugins from `gallery add` and `gallery clone`, hooks, sheets,
saved preferences, backups and the manifest. It lists what it found and asks
you to type "yes" first (`--yes` skips the question). Copy out what
you want to keep first. `--keep-wallpaper` skips putting the saved wallpaper
settings back. The full list of what is undone is under
[Uninstalling](INSTALL.md#uninstalling) in INSTALL.md.

## Keys

### Your own keys: `local.skhd`

`~/.config/skhd/skhdrc` binds nothing; it loads three files in this order:

1. `~/.config/skhd/local.skhd`: yours.
2. `~/.config/skhd/tiler.skhd`: the tiler's keys.
3. `~/.config/skhd/gallery.skhd`: the Gallery's keys.

skhd does not warn about a hotkey defined twice: the first definition wins and
the later one is dropped silently. Because `local.skhd` is loaded first, a key
you bind there replaces the same key in the other two, and a new key is simply
added. skhd has no "unbind", so to switch a shipped key off bind it to a
no-op:

```sh
lalt + ctrl - 0 : true
```

The installer creates `local.skhd` once, from `tiler/local.skhd.example` with
everything commented out, and never overwrites it. skhd reloads a key file
when it changes, but only a file that existed when skhd started; if you
create the file by hand run `skhd --reload` once. Key syntax is skhd's own:
see [its documentation](https://github.com/asmvik/skhd). In it, `lalt` is left
Option, which is "super". Right Option is deliberately unbound, so it still
types `@ | [ ] { }` on a Swedish layout.

A line starting with `## ` above a binding describes it, and the description
puts it on the generated key sheet (`super + shift + space`) under "Your
keys". A binding without one is not listed. Add a header such as
`# --- apps ---` to file the keys under another section; the example file
uses it to put the app slots under "Apps". Regenerate the sheet with:

```sh
~/.config/skhd/learn install
```

#### Omarchy's app slots

Omarchy puts an app on each letter. Left unbound here because they are
personal. `local.skhd.example` has them ready to uncomment; this is the shape:

```sh
## AI assistant
lalt - a : "$HOME/.config/skhd/app-focus" "/Applications/Claude.app"
## Email web app
lalt - e : "$HOME/.config/skhd/app-focus" "$HOME/Applications/Gmail.app"
## messaging
lalt - g : "$HOME/.config/skhd/app-focus" Telegram
```

Before choosing a key, see what is taken (`lalt` plus a letter is mostly in
use for the tiler: `b c f h j k l m o r s t w`, `return`, `tab`, `space`, the
arrows and `1` to `9`):

```sh
grep -hE '^[a-z].* : ' ~/.config/skhd/tiler.skhd ~/.config/skhd/gallery.skhd
```

Calendar (`super + c`) and the Finder keys (`super + shift + f`, `super + o`) are in
`tiler.skhd` too, and you can override them the same way. Web apps saved from
Safari live in `~/Applications`. `app-focus` takes you to the app's window
on whichever Desktop it is, and starts the app when it is not running; plain
`open -a` only activates a running app, which on another Desktop can look
like nothing happened.

### Keyboard layouts

skhd builds its key map from your current keyboard layout and rebuilds it
(and reloads the config) whenever you switch input source. A letter in a
binding therefore means "the key that types that letter on your layout".
`lalt - h` follows the letter H, not a physical position:

- On QWERTZ, `y` and `z` swap places; on AZERTY, `a`/`q` and `z`/`w` swap.
  The bindings follow the letters, so the keys move with them.
- On Dvorak or Colemak, `h j k l` are no longer a row, so focus and swap are
  no longer under your right hand.
- Named keys (`space`, `return`, `tab`, the arrows) do not depend on the
  layout.

#### Layouts whose digit row types symbols (AZERTY)

skhd can only look up a character the layout produces without modifiers. If
it cannot, it silently falls back to keycode 0, the US "A" position. On
French and Belgian AZERTY the unshifted digit row types `& é " ' ( § è ! ç à`,
so every `lalt - 1` to `lalt - 9` binding in `tiler.skhd` breaks, and so do the
`skhd -k "ctrl - N"` strings they send to Mission Control. The `0` in the
Gallery's plugin keys (`gallery.skhd`) breaks the same way.

The fix is hexadecimal keycodes. They are physical positions, so they do not
depend on the layout, and skhd accepts them both in bindings and in
`skhd -k`. The digit row (US positions):

| Digit | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|
| Keycode | `0x12` | `0x13` | `0x14` | `0x15` | `0x17` | `0x16` | `0x1A` | `0x1C` | `0x19` | `0x1D` |

Put this in `~/.config/skhd/local.skhd`. It mirrors the Space lines of
`tiler.skhd` and the plugin lines of `gallery.skhd`, with hex in both the
hotkey and the `skhd -k` string:

```sh
# Switch to Space N (via the Mission Control Ctrl+N shortcut)
lalt - 0x12 : skhd -k "ctrl - 0x12"
lalt - 0x13 : skhd -k "ctrl - 0x13"
lalt - 0x14 : skhd -k "ctrl - 0x14"
lalt - 0x15 : skhd -k "ctrl - 0x15"
lalt - 0x17 : skhd -k "ctrl - 0x17"
lalt - 0x16 : skhd -k "ctrl - 0x16"
lalt - 0x1A : skhd -k "ctrl - 0x1A"
lalt - 0x1C : skhd -k "ctrl - 0x1C"
lalt - 0x19 : skhd -k "ctrl - 0x19"

# Send the window to Space N and follow it
shift + lalt - 0x12 : yabai -m window --space 1 && skhd -k "ctrl - 0x12"
shift + lalt - 0x13 : yabai -m window --space 2 && skhd -k "ctrl - 0x13"
shift + lalt - 0x14 : yabai -m window --space 3 && skhd -k "ctrl - 0x14"
shift + lalt - 0x15 : yabai -m window --space 4 && skhd -k "ctrl - 0x15"
shift + lalt - 0x17 : yabai -m window --space 5 && skhd -k "ctrl - 0x17"
shift + lalt - 0x16 : yabai -m window --space 6 && skhd -k "ctrl - 0x16"
shift + lalt - 0x1A : yabai -m window --space 7 && skhd -k "ctrl - 0x1A"
shift + lalt - 0x1C : yabai -m window --space 8 && skhd -k "ctrl - 0x1C"
shift + lalt - 0x19 : yabai -m window --space 9 && skhd -k "ctrl - 0x19"

# The Gallery's plugin keys on the 0 key
lalt + shift - 0x1D : "$HOME/bin/gallery" toggle gallery.sysmon
lalt + ctrl - 0x1D : "$HOME/bin/gallery" toggle gallery.spaces
lalt + cmd - 0x1D : "$HOME/bin/gallery" toggle akshar.radio-atlas
```

`local.skhd` is loaded first, so these win. Leave off the `## ` description
lines: the key sheet keeps listing the shipped `super + 1 ... 9` rows, which
read better than hex.

The shipped lines stay in `tiler.skhd` and are not harmful, but on AZERTY
they all resolve to keycode 0, so the key at the US "A" position (it types
`q`) now also acts as `super + 1` (and `super + shift + 1`, and the plugin
keys). If that bothers you, switch those keys off after your own lines in
`local.skhd`. Nothing the Gallery ships binds a letter key at that position
on AZERTY, so this takes nothing else away; just do not bind `lalt - q`
yourself afterwards, because skhd resolves it to keycode 0 as well. Do this
only on AZERTY: on a QWERTY layout keycode 0 is the real `a` key.

```sh
lalt - 0x00 : true
shift + lalt - 0x00 : true
ctrl + lalt - 0x00 : true
cmd + lalt - 0x00 : true
```

#### Vim keys by position (Dvorak, Colemak)

If you want `h j k l` to stay a row under your right hand, bind by keycode.
The US positions are h `0x04`, j `0x26`, k `0x28`, l `0x25`. Mirror the focus
and swap lines of `tiler.skhd` (the `focus-dir` helper is installed in
`~/.config/skhd/`):

```sh
lalt - 0x04 : "$HOME/.config/skhd/focus-dir" focus west  || yabai -m display --focus west
lalt - 0x26 : "$HOME/.config/skhd/focus-dir" focus south || yabai -m display --focus south
lalt - 0x28 : "$HOME/.config/skhd/focus-dir" focus north || yabai -m display --focus north
lalt - 0x25 : "$HOME/.config/skhd/focus-dir" focus east  || yabai -m display --focus east

shift + lalt - 0x04 : "$HOME/.config/skhd/focus-dir" swap west  || (yabai -m window --display west && yabai -m display --focus west)
shift + lalt - 0x26 : "$HOME/.config/skhd/focus-dir" swap south || (yabai -m window --display south && yabai -m display --focus south)
shift + lalt - 0x28 : "$HOME/.config/skhd/focus-dir" swap north || (yabai -m window --display north && yabai -m display --focus north)
shift + lalt - 0x25 : "$HOME/.config/skhd/focus-dir" swap east  || (yabai -m window --display east && yabai -m display --focus east)
```

The shipped letter lines keep working on wherever those letters now are. If
you would rather keep the letters, rebind the same commands to whatever keys
suit your layout.

#### Typing characters on Option

Many layouts type characters with Option: `@` is Option+L on a German
layout, `{ } [ ] | ~` sit on Option on several others, and Polish and Czech
use it for diacritics. A left-Option chord the Gallery binds no longer types
its character; chords it does not bind still do. Either Option key types the
same characters on macOS, so type characters with the **right** Option: the
Gallery never binds it. There is no way to free a single left-Option chord,
because skhd has no unbind and binding it to `: true` swallows it as well.
tiler/README.md has the [Swedish layout
note](../tiler/README.md#swedish-keyboard-note) as one example.

#### Finding a keycode

`skhd --observe` (or `skhd -o`) prints the keycode and modifiers of every
key you press. Run it in a terminal, press the key, and use the printed
value after the `-` in a binding. Stop it with ctrl-c. Do not run it inside
a terminal that has Secure Keyboard Entry on.

After editing `local.skhd`, skhd reloads it by itself if the file existed
when skhd started; otherwise run `skhd --reload` once. Regenerate the key
sheet with `~/.config/skhd/learn install` (the installer does the same).

### The Gallery's keys

From `skhd/gallery.skhd` (installed as `~/.config/skhd/gallery.skhd`). "super"
is left Option.

| Keys | Action |
|---|---|
| super + shift + 0 | System Monitor (`gallery.sysmon`, btop) |
| super + ctrl + 0 | spaces and windows picker (`gallery.spaces`) |
| super + cmd + 0 | Radio Atlas (`akshar.radio-atlas`); not bundled; the key does nothing until you `gallery add` that plugin |
| super + shift + ctrl + space | theme picker (`gallery.themes`) |
| super + shift + ctrl + b | background picker (`gallery.backgrounds`) |
| super + ctrl + space | next background of the current theme (`gallery bg next`) |
| super + ctrl + w | weather panel (`gallery.weather`) |
| super + shift + ctrl + a | open the coding agent in a new window (`gallery agent`) |

The tiler's keys (focus, swap, Spaces, zoom, float, close, terminal, Learn) are
in the [key table in tiler/README.md](../tiler/README.md#keys-left-option--super);
`super + space` opens Learn and `super + shift + space` the key sheet.

### Binding a plugin to a key

`gallery open`, `close` and `toggle` take a plugin id (and, for a plugin with
more than one interactive kind, an optional kind). Bind them in `local.skhd`
with the full path, as the shipped keys do, since skhd's `PATH` is minimal:

```sh
## my disk-usage plugin
lalt - n : "$HOME/bin/gallery" toggle me.diskfree
```

Pick a free key. `lalt - k` is "focus north" in `tiler.skhd`; binding it in
`local.skhd` would replace it. `gallery list` shows plugin ids.

### Changing "super"

There is no single setting for the modifier. `local.skhd` can rebind
individual keys, but "super" is the literal `lalt` written on every line of
`tiler.skhd` and `gallery.skhd`, so changing it wholesale means editing those
two files. Do it in your own fork of the repository, so an update does not
overwrite it (an edit made only to the installed copies is saved as
`.gallery-edited.<timestamp>` and then replaced), then run `./install.sh`:

```sh
sed -i '' 's/lalt/cmd/g' tiler/tiler.skhd skhd/gallery.skhd
```

Read the caveats before you do:

- Left Option was chosen because almost nothing in macOS uses it. `cmd`
  collides with the shortcuts of every app: `cmd - c` (Calendar here) would
  stop copying, `cmd - w` closes a tab, `cmd - m` and `cmd - tab` and
  `cmd - space` belong to macOS. Expect to rebind many keys by hand.
- Switching Spaces works by sending the Mission Control shortcut `ctrl - N`
  (`lalt - 1` runs `skhd -k "ctrl - 1"`, then `space-focus 1` so focus, and
  every new window, follows to that Desktop). Make `ctrl` your super and the
  binding becomes the key it sends, which defeats Mission Control itself, and
  the Gallery's `ctrl + lalt` and `shift + ctrl + lalt` chords turn into
  duplicates. Do not use `ctrl`.
- Use a left-hand modifier name (`lalt`, `lcmd`, ...) rather than `alt` if you
  stay on Option, or the right Option stops typing `@ | [ ] { }`.
- The mouse modifier is separate: Option-drag moves and Option-right-drag
  resizes because of `mouse_modifier alt` in the yabai config. Set the same
  modifier in `yabairc.local` (see below).
- `tiler.skhd` stands skhd down while UTM is focused (`.blacklist`), because an
  Omarchy guest uses left Option too. Keep that in mind if you pick a
  different modifier for a VM host.
- The Learn key sheet prints `lalt` as "super"; with another modifier it shows
  the modifier you chose, so the sheet stays truthful but reads oddly.

## Tiling

### Settings: `yabairc.local`

`~/.config/yabai/yabairc.local` is plain `sh`, sourced by `yabairc` after its
own `yabai -m config` lines and rules (and before the shipped signals and the
focus border), so a value set there replaces the shipped one, since yabai keeps
the last value set. It can also add rules. The installer never creates it:
copy the template and uncomment what you want.

```sh
cp tiler/yabairc.local.example ~/.config/yabai/yabairc.local
```

The template lists every setting the shipped `yabairc` sets, with its value:
`layout` (`bsp`, `stack`, `float`), `window_placement`, `split_ratio`,
`auto_balance`, the gaps (`window_gap` and the four `*_padding` values, all
8), the mouse (`mouse_modifier alt`, `mouse_action1 move`, `mouse_action2
resize`, `mouse_drop_action swap`, `focus_follows_mouse autofocus`) and
`manage=off` rules for apps you never want tiled:

```sh
yabai -m config window_gap 12
yabai -m rule --add label=never-tile-spotify app="^Spotify$" manage=off
```

Give every rule a `label`: yabai replaces a rule added again under the same
label, so the file can be run more than once without piling up duplicates.
Everything else yabai offers is in `man yabai`.

**Apply a change without restarting yabai.** Restarting rebuilds every window
tree from scratch and loses your hand-tuned split ratios on every display.
`super + shift + r` restarts it, so avoid it for this. Instead run the same
lines by hand, then keep them in `yabairc.local` so they survive the next
start:

```sh
yabai -m config window_gap 12     # takes effect at once
sh ~/.config/yabai/yabairc.local  # or re-run the whole file (labelled rules only)
yabai -m rule --apply my-label    # apply ONE rule to the windows already open
```

Name the rule you mean (its `label=`). A bare `yabai -m rule --apply` re-runs
every rule, and the one that floats dialogs then catches each minimized
window, which reports itself as a dialog while it sits in the Dock: brought
back, it floats, and the next window on its Desktop covers it. `super + t`
on such a window tiles it again.

### Where apps live: `rules.local` and `gallery home`

yabai does not remember which Space a window was on across a login. A rule
with `space=N` puts an app back every time, and that is what
`~/.config/yabai/rules.local` holds, one labelled rule per app. `yabairc`
sources it when present. Arrange your apps across your Spaces, then:

```sh
gallery home show      # the window -> Space map, and the live home-* rules
gallery home save      # write rules.local from the current layout and apply it
gallery home apply     # move every window back to its saved Desktop now
gallery home reopen    # whether the Gallery, not macOS, starts the apps at login
```

`home save` also records each Desktop's tile shape (which window is full
height, how the rest are split, the ratios) in
`~/.config/yabai/home-layout.json`.

`home save` leaves terminals and Finder out (they roam; add apps with `--roam A,B`),
previews with `--dry-run`, and keeps the previous file as `rules.local.prev`.
With `--keep-absent` an app that has no window open right now keeps the
plain home rule the previous file gave it (the automatic save uses this).
Such a carried rule is marked `# absent since <date>` and is dropped once
the app has had no window at all for 14 days (`GALLERY_HOME_CARRY_DAYS`
changes the limit), so the homes of apps you stopped using do not pile up
on one Desktop and fill it when macOS reopens them after a restart.

**Saved automatically.** The Gallery saves by itself every half hour, and
just before the Mac sleeps, shuts down, restarts or logs out, so the next
login finds the desktop as you left it, on a laptop too. It skips a save
when nothing moved, before the after-login pass below has put your windows
back (a save then would record the scatter; after two hours it saves
anyway), when fewer than three windows are open or most have no title, and
at a shutdown when apps have already closed half the windows. Each day's
last save is kept in `~/.config/yabai/home-history/<date>/` for 14 days;
to go back to one, copy its two files into `~/.config/yabai/` and run
`gallery home apply`. Every save and skip is logged in
`~/.config/gallery/gallery-home.log`.

Homes are for the login. `rules.local` loads its rules only while the Mac
logs in; once the after-login pass below has put your windows back (or 20
minutes after the login), they are taken out of yabai again and the file
loads nothing until the next login. So during the day no rule moves a window
to another Desktop: an app you start, a dialog, a Safari tab whose title
changes, all open where you are. `gallery home apply` loads them for a
one-off move of every window back to its home and takes them out again.
Because `save` rewrites
the file, keep your own non-home rules in `yabairc.local`, not in
`rules.local`. The template is `tiler/rules.local.example`.

**Several displays.** yabai numbers the Desktops of all displays in one
sequence (1-9 on the main display, 10-18 on the next), and the numbers shift
when you add or remove a Desktop in Mission Control or another display
becomes the main one. So each save also notes every Desktop's monitor, by
its permanent id, and its place on that monitor ("the third Desktop on the
LG"), and after a login every window, terminal and tile shape goes back to
that monitor and place, whatever its number is now. The rules in
`rules.local` use plain numbers, so they load only while the numbers are
what they were at the save; otherwise the after-login pass does all the
placing. A Desktop you removed, or one on a monitor that is not connected,
keeps its windows wherever macOS puts them. To give a Desktop a new home,
arrange the windows and save again (the automatic save does it within half
an hour).

After a login, macOS reopens your apps while yabai is still starting, and a
window that opens before yabai can see it misses its rule (rules act when a
window is created). So once per login the Gallery applies the rules again by
itself, at the first quiet moment: no window opened, closed or moved for 15
seconds and no keyboard or mouse use for 5. It waits up to 10 minutes and
otherwise leaves the windows alone; each run is logged in
`~/.config/gallery/gallery-home.log`. A `gallery reload` does not repeat it.

**Reopening the apps yourself.** Starting every app at once during the
login is what makes windows land in the wrong place. Switch on

```sh
gallery home reopen on      # this Mac only; `off` gives it back to macOS
gallery home reopen         # status: the macOS settings, the apps it would start
gallery home reopen now     # start the saved apps that are not open, then home apply
```

and the pass starts the apps of the last save itself, before anything else:
once yabai answers and the screen is unlocked, one app at a time, in the
background, waiting for each app's windows (up to 20 seconds) before the
next. The app restores its own windows, which macOS allows only with "Close
windows when quitting an application" off (System Settings > Desktop &
Dock); `gallery home reopen` says whether it is. You can then leave "Reopen
windows when logging back in" unticked at shutdown; an app macOS reopens
anyway, or a login item, is left alone. Finder, Hammerspoon, System
Settings and installers are never started; add your own, one app per line,
to `~/.config/gallery/home-reopen-skip`. `home save` records which app
bundle each app is in `~/.config/yabai/home-apps.json`.

Terminals come back with what ran in them. With iTerm2 as the terminal,
`home save` also notes for each iTerm2 window (its current tab) whether a
Claude Code agent runs in it, and which session, or else the folder its shell
is in (`~/.config/yabai/home-terminals.json`; floating Gallery windows are
left out). After login, while iTerm2 is not running yet, the Gallery starts
it without its own window restore and opens one window per saved terminal on
its saved Desktop: an agent as `claude --resume <session>` in its folder,
with the permission mode and model it was started with, a shell in its
folder. A resumed agent has its whole conversation but is idle: whatever it
was doing when the Mac shut down has to be asked for again. Other programs
in a shell (a server, `btop`) are not restarted. If iTerm2 is running
already (macOS reopened it after all), its own windows stay and none are
added. The automatic save also saves when an agent starts or ends.

The same pass then puts every window back on the Desktop it was on at the
last save, terminals and Finder included, which have no rule. Windows are
matched app by app, by title where that is unique and otherwise in the order
they were opened, so of five terminals the right number lands on each
Desktop but two may swap. A window whose Desktop is on a display that is not
connected now stays where it is (see "Several displays" above).

The pass then rebuilds the saved tile shapes. Windows are matched to
their saved places by app, and by title where that is unique; a Desktop is
rebuilt only when it is in view on its display and its tiled windows are the
same apps as when you saved, and left as it is otherwise (or when it is
already in shape). yabai does not lay out a Desktop that is not in view, so
those keep yabai's own split until you visit them. Of several windows
of one app, which lands in which place is not guaranteed; the shape is.
Finally, if a Desktop shows a different wallpaper from the main one (macOS
keeps one per Desktop, and a Desktop added after the last theme change keeps
an old picture), it re-applies the current wallpaper to all of them.

### The focus outline

JankyBorders draws the outline on the focused window. Before macOS 14, where
JankyBorders cannot run, Hammerspoon draws it instead, from the same settings.
The colour comes from the
theme: its `hyprland_active_border` key if it has one, else `accent`
([THEMES.md](THEMES.md#authoring-a-theme)). You set the shape:

```sh
gallery borders status
gallery borders width 8          # 1 to 12, default 5
gallery borders bright on        # on | off | toggle: mix toward the bright foreground
```

Both are kept in `state/borders.json` and re-applied on every theme change.
In the theme picker, `ctrl-w` cycles the width (3, 5, 8, 12) and `ctrl-b`
toggles bright. To change the outline for one theme only, give that theme a
`hyprland_active_border` (a gradient is allowed) in its `colors.toml`.

`gallery borders status` says which of the two draws the outline. The
Hammerspoon one follows window events, so it trails a window being dragged by
a moment and is drawn above other windows; `gallery off` removes it along with
the tiling.

## Themes

### Switching

```sh
gallery theme list      # installed themes; marks the current and light ones
gallery theme set <name>
gallery theme next      # alphabetically next, wrapping around
gallery theme render    # re-run the renderer only (no hooks)
```

`super + shift + ctrl + space` opens the picker, with the palette and the
theme's wallpapers previewed; Enter applies. A theme change recolours the
terminals, the focus outline, the wallpaper, btop and superfile together; the
table in [THEMES.md](THEMES.md#what-re-themes-when) says what each command
touches.

### Adding a theme from Omarchy or elsewhere

A theme is a directory with a `colors.toml`. Every directory under
`~/.config/gallery/themes/` is a theme; there is no registry:

```sh
git clone <theme-repo-url> ~/.config/gallery/themes/<name>
gallery theme list
gallery theme set <name>
```

Or copy the directory in by hand. Only `colors.toml` is read; a theme's other
files (editor, terminal and icon configs for Linux apps) are ignored, and a
`backgrounds/` directory next to it supplies wallpapers (below). A theme that
has no `colors.toml` cannot be set (`gallery theme set` says so). The name may
contain letters, digits, `.`, `_` and `-`. Light themes declare
`mode = "light"` or carry a `light.mode` file.

Do not edit a theme the Gallery ships in place. An update copies the shipped
`colors.toml` over it. Copy it to a new name and change that:

```sh
cp -R ~/.config/gallery/themes/tokyo-night ~/.config/gallery/themes/my-night
$EDITOR ~/.config/gallery/themes/my-night/colors.toml
gallery theme set my-night
```

### Writing your own

`colors.toml` is flat TOML. `background`, `foreground` and `accent` are the
three worth always setting; the rest fall back to derived values. The key
table, the derived tokens, and everything the renderer writes are in
[THEMES.md](THEMES.md#authoring-a-theme). `tools/render-theme.py --print`
(from a checkout, or `~/.config/gallery/bin/render-theme.py --print`) prints
the resolved tokens without writing anything.

### Theming another app: a theme-set hook

After `gallery theme set` and `gallery theme next`, the Gallery runs every
executable file in `~/.config/gallery/hooks/theme-set.d/`, in name order, each
as `hook <theme-name>`. `theme render` does not run hooks. The renderer has
already finished by then, so a hook can read the current colours from
`~/.config/gallery/state/theme.sh`, a shell file of exports:

| Variable | Value |
|---|---|
| `GALLERY_THEME_NAME` | the theme name |
| `GALLERY_BG`, `GALLERY_FG`, `GALLERY_ACCENT`, `GALLERY_MUTED` | background (the deepest tone), foreground, accent, muted |
| `GALLERY_COLOR0` to `GALLERY_COLOR15` | the 16 ANSI colours |
| `GALLERY_BORDER_ACTIVE`, `GALLERY_BORDER_ACTIVE_HEX`, `GALLERY_BORDER_INACTIVE`, `GALLERY_BORDER_WIDTH`, `GALLERY_BORDER_BRIGHT` | the focus outline |

All values are `#rrggbb` strings (the border colours have their own format,
see [THEMES.md](THEMES.md#statethemesh)). A hook that fails prints a message
and the rest still run. Keep hooks quick: they run one after another before
the command returns.

A worked example: colour tmux's status line and active pane border to follow
the theme. Save as `~/.config/gallery/hooks/theme-set.d/40-tmux.sh` and make
it executable:

```bash
#!/usr/bin/env bash
# 40-tmux.sh -- write ~/.config/tmux/gallery.conf from the current theme.
set -euo pipefail

. "${HOME}/.config/gallery/state/theme.sh"

out="${HOME}/.config/tmux/gallery.conf"
mkdir -p "$(dirname "${out}")"
cat > "${out}" <<EOF
# generated by 40-tmux.sh for theme ${GALLERY_THEME_NAME}
set -g status-style "bg=${GALLERY_BG},fg=${GALLERY_FG}"
set -g pane-border-style "fg=${GALLERY_MUTED}"
set -g pane-active-border-style "fg=${GALLERY_ACCENT}"
EOF

# Apply to a running tmux server; harmless if there is none.
tmux source-file "${out}" 2>/dev/null || true
```

```sh
chmod +x ~/.config/gallery/hooks/theme-set.d/40-tmux.sh
echo 'source-file -q ~/.config/tmux/gallery.conf' >> ~/.tmux.conf
gallery theme set <name>     # runs the hook; look for "running hook: 40-tmux.sh"
```

Use a number of your own. The shipped hooks are `10-log-theme.sh`,
`20-borders.sh` (recolours the focus outline) and `30-wallpaper.sh`; editing
one of those means an update overwrites it, so add a file instead. Files you add
are never removed by an update.

## Wallpapers

Wallpapers are per theme: images in
`~/.config/gallery/themes/<theme>/backgrounds/` (`jpg`, `jpeg`, `png`, `heic`,
`webp`). They are not in the repository; the installer downloads the Omarchy
ones (re-fetch one theme from a checkout as below), and you add your own by
copying files in:

```sh
tools/fetch-omarchy-backgrounds.sh tokyo-night      # or --all
cp ~/Pictures/dusk.jpg ~/.config/gallery/themes/tokyo-night/backgrounds/
```

```sh
gallery bg list [theme]        # the theme's images, the active one marked
gallery bg set <file> [theme]  # choose one and apply it (the filename inside backgrounds/)
gallery bg next [theme]        # cycle forward; prev cycles back
gallery bg apply [theme]       # re-apply the recorded choice
gallery bg current [theme]     # print the active filename
gallery bg restore             # put back the wallpaper settings from before the first Gallery background
```

The choice is remembered per theme in `state/backgrounds.json` and used again
whenever you switch to that theme. With nothing chosen the hook uses
`default.<ext>` if there is one, else the first image by name. A theme with no
`backgrounds/` leaves the desktop picture alone.

`super + ctrl + space` is `gallery bg next`; `super + shift + ctrl + b` opens
the background picker. Its preview shows a left/right pair as the whole
panorama, both halves side by side with a black strip for the bezels (drawn
once and kept in `~/.config/gallery/cache/pair-previews`). Enter applies the
highlighted wallpaper and leaves the picker open, so you can try several in
a row; Esc closes it, or goes back to the theme picker if you came from
there. `bg restore` brings back the wallpaper store that was
saved the first time a background was applied, and the uninstaller does the
same unless you pass `--keep-wallpaper`. How the picture reaches every Space,
and the `GALLERY_WALLPAPER_ALL_SPACES` switch, are in
[THEMES.md](THEMES.md#wallpapers).

## Fonts and glass

```sh
gallery font list                       # installed Nerd Fonts
gallery font set "MesloLGS NFM" 14      # family [size] [weight]
gallery font set "JetBrainsMono Nerd Font" 13 Bold
gallery font native                     # no preference: every app keeps its own font
gallery font                            # status
```

The default size is 13 and the weight `Regular`. The family is checked
against `fc-list`, so it needs fontconfig (`brew install fontconfig`) and must
be installed. A font set this way goes into the Gallery's terminal profiles
and files (iTerm2's "Gallery" profile, and "Console" while the console follows
the theme; the Ghostty, kitty and WezTerm theme files, where the weight is not
mapped), into the QML plugin host's `monospace` font, and into
`--gallery-font-family` for web panels. Use a Nerd Font if you want the
prompt and TUI icons to draw.

```sh
gallery glass                           # status
gallery glass set 0.2 12                # transparency 0 to 0.9, optional blur 0 to 64
gallery glass set 0                     # solid, keep the current blur
gallery glass default                   # shipped glass: 0.12, blur 9
```

Glass is the terminal windows' transparency and background blur. It is one
setting shared by the floating Gallery windows and the console, so tiled and
floating terminals look alike; iTerm2 gets it as a profile setting, the other
terminals as opacity and blur in their theme files. Both commands re-render the
theme, and the values live in `state/glass.json` and `state/font.json`. See
[THEMES.md](THEMES.md#iterm2-profiles) for exactly which profiles and files.

## Terminals

The Gallery opens its floating windows, Learn and the agent in one terminal:
iTerm2, Ghostty, kitty or WezTerm.

```sh
gallery terminal            # which one is in use
gallery terminal list       # the supported ones, and which are installed
gallery terminal set ghostty
```

With nothing chosen it is iTerm2 if installed, otherwise the first installed of
the others. Floating windows always take the theme, and so do your everyday
terminals, every installed one, from the first install:

```sh
gallery console status
gallery console theme       # your terminals follow the theme (how an install starts)
gallery console native      # back to their own colours, for good
gallery console toggle
```

What following the theme changes, and how it is undone:

- **iTerm2**: windows the Gallery opens (super + return, the agent) use the
  "Console" profile, your own Default plus the theme's colours. The Gallery
  also makes Console iTerm2's default profile, so iTerm2's own Cmd-N windows
  follow too, and sets iTerm2's window style to Minimal, so the title bar and
  tabs take the theme's background instead of the system's light or dark
  look. Your own default and window style are noted first and come back with
  `native`, `gallery off` and uninstalling. A running iTerm2 puts its own
  settings back over any outside change, so while it runs the change waits and is made the
  moment you quit it (Hammerspoon watches for that). If you pick another default in iTerm2's
  settings later, it is yours and is left alone (`gallery doctor` mentions it).
- **Ghostty and kitty**: one include line at the end of your config, which is
  copied to `<file>.gallery-bak` before the first edit.
- **WezTerm**: your Lua is never edited. Without a wezterm config the Gallery
  writes `~/.wezterm.lua`; with one, it prints the two lines to add.

`gallery off` puts every terminal back to its own colours while the Gallery is
off, and `gallery on` themes them again. Details per terminal are in
[INSTALL.md](INSTALL.md#choosing-the-terminal) and the README's
[Terminals](../README.md#terminals) section. In the theme picker, `ctrl-t`
toggles the console.

### Which settings win

The Gallery never rewrites your terminal's own settings (only the one include
line above, and iTerm2's default profile and window style). It renders its own
file for each terminal (colours, the font from `gallery font`, the glass) and
places it next to yours:

| Window | What it reads |
|---|---|
| The Gallery's floating windows (pickers, Learn, plugins) | your config, then the Gallery's file on top |
| Your everyday windows, with `console theme` | your config, with one line at its end that includes the Gallery's file |
| Your everyday windows, with `console native` | your config only |

So while the console follows the theme, the Gallery's file overrides your own
setting for anything both set. To keep one of your own:

- **kitty** reads an `include` where it stands and a later line wins: put your
  setting after the include line.
- **Ghostty** loads a `config-file` only after the rest of your config, wherever
  the line is, so the Gallery's file always wins there. Leave the key to the
  Gallery (`gallery font`, `gallery glass`), or use `console native`.
- **WezTerm** merges the Gallery's table where you put the two lines; set your
  key after them.
- **iTerm2** has no config file: the Gallery's "Console" profile inherits from
  your Default profile and sets only what the Gallery manages.

The Gallery's files live in `~/.config/gallery/state/terminals/` and are
rewritten on every theme change; do not edit them.

### Closing windows without asking

iTerm2, Ghostty, kitty and WezTerm ask before closing a window that runs
something other than the shell (an agent, ssh, a build). Omarchy turns that off
in all its terminals, so super + w closes at once. The Gallery's own floating
windows never ask. For your everyday windows the default is to keep asking,
because a stray super + w on an agent window ends the session:

```sh
gallery console close           # ask or never
gallery console close never     # close without asking, as in Omarchy
gallery console close ask       # back to the terminal's own setting (the default)
```

`never` is written into the Gallery's file for each terminal (and the iTerm2
Console profile), so it works only while the console follows the theme.
`gallery console native` or uninstalling removes it with the rest. `ask` adds
nothing at all, and your terminal's own setting decides.

## Plugins

A plugin is a directory with a `manifest.json`; the full format is in
[PLUGINS.md](PLUGINS.md#manifest). Directories under `~/.config/gallery/plugins/`
are yours, as long as their id is not one the Gallery ships. Use your own prefix
for the id: the `gallery.` prefix is for bundled plugins and warns on
validation.

### A minimal `tui` plugin

A `tui` plugin is a command run in a floating, centred terminal window. The
manifest needs `schemaVersion` 1, a lowercase `id` (`^[a-z0-9][a-z0-9.-]*$`),
`name` (also the window title), `version`, `kinds`, and for a `tui`
`gallery.tui.command`. `entryPoints` stays `{}` for this kind; `gallery
validate` mentions that as a warning, which is fine.

`~/.config/gallery/plugins/me.diskfree/manifest.json`:

```json
{
  "schemaVersion": 1,
  "id": "me.diskfree",
  "name": "Disk Usage",
  "version": "0.1.0",
  "kinds": ["tui"],
  "entryPoints": {},
  "gallery": {
    "tui": {
      "command": "~/.config/gallery/plugins/me.diskfree/diskfree.sh",
      "args": [],
      "grid": "6:6:2:2:2:2"
    }
  }
}
```

`grid` is a yabai `--grid` spec, `rows:cols:x:y:w:h` (default `6:6:1:1:4:4`,
the middle of a 6 by 6 grid).

`~/.config/gallery/plugins/me.diskfree/diskfree.sh`:

```bash
#!/usr/bin/env bash
# Show free disk space in the theme's accent colour; any key closes.
THEME_SH="${HOME}/.config/gallery/state/theme.sh"
[ -f "${THEME_SH}" ] && . "${THEME_SH}"

# "#rrggbb" -> "r;g;b" for a truecolor escape.
rgb() { local h="${1#\#}"; printf '%d;%d;%d' "0x${h:0:2}" "0x${h:2:2}" "0x${h:4:2}"; }

printf '\033[1;38;2;%sm Disk usage\033[0m\n\n' "$(rgb "${GALLERY_ACCENT:-#7aa2f7}")"
df -h /
printf '\n press any key to close'
read -rsn1
```

```sh
chmod +x ~/.config/gallery/plugins/me.diskfree/diskfree.sh
gallery validate ~/.config/gallery/plugins/me.diskfree   # needs Hammerspoon running
gallery enable me.diskfree      # a plugin whose id has no "gallery." prefix starts disabled
gallery toggle me.diskfree      # opens the window; again to close it
```

`tui` plugins are opened by `gallery` itself, without Hammerspoon, from the
manifest on disk; a plugin is refused only if it is listed under `disabled` in
`gallery.json`. `gallery list`, `enable`, `disable` and `validate` go through
the Spoon, so it must be running for those. The command runs without your
shell startup files, so it has a short `PATH` and none of your `zshrc`
exports; give it absolute paths and read secrets from a file (the weather
plugin reads `~/.config/gallery/weather.key`). Add a key with the recipe under
[Binding a plugin to a key](#binding-a-plugin-to-a-key).

### Adding, cloning, removing

```sh
gallery add <git-url> --enable   # clone into ~/.config/gallery/plugins, apply patches, enable
gallery update [id]              # pull git-managed plugins, re-apply patches
gallery clone <id> <new-id>      # copy an installed plugin under a new id
gallery disable <id>             # stays installed, stops running
gallery remove <id>              # a git clone is deleted; anything else goes to ~/.config/gallery/removed/
```

`gallery add` prints a warning and asks first (`--yes` skips it): a plugin runs
as you, unsandboxed. Read it before enabling it ([Security](PLUGINS.md#security)).

To change a bundled plugin, clone it and edit the clone: an update overwrites
the bundled copy but never touches yours.

```sh
gallery clone gallery.sysmon me.sysmon
$EDITOR ~/.config/gallery/plugins/me.sysmon/manifest.json   # a different grid, say
```

`clone` copies the directory and rewrites only the `id`. A manifest whose
`command` points into the original's directory (the weather plugin's does)
still runs the original's script, so change that path as well.

### Porting an Omarchy plugin

Most Omarchy plugins run as they are: `gallery add <git-url> --enable`, then
`gallery open <id>`. The QML ones run through the Gallery's host (see
[qml](PLUGINS.md#qml) for what is supported). When one fails because a helper
script calls a Linux-only tool (`hyprctl`, `pactl`, `systemctl`, ...), replace
that file with a macOS version through the patch overlay:

1. Put the replacement in this repository, at
   `patches/<plugin-id>/<path relative to the plugin root>`, and `chmod +x`
   it if the original was executable. Note at the top of the file what it
   replaces and why. The worked example is `patches/akshar.radio-atlas/`;
   [patches/README.md](../patches/README.md) explains the layout.
2. Run `./install.sh`. It copies `patches/` to `~/.config/gallery/patches/`.
3. Run `gallery patch <plugin-id>` to lay the files over the installed plugin.
   From then on `gallery add` and `gallery update` re-apply them on their own.

It has to be in the repository, not in `~/.config/gallery/patches/`: the
installer syncs that directory from the checkout and deletes whatever is not in
it, so a patch you create there is moved to
`~/.config/gallery/backup/<timestamp>/` the next time you run `./install.sh`
(and silently stops applying). To try a change quickly, edit the file under
`~/.config/gallery/plugins/<id>/` directly; just know that `gallery update`
may overwrite it.

If the QML view itself cannot run (it needs a Quickshell module the shim lacks),
`tools/import-omarchy-plugin <git-url-or-dir>` scaffolds a web `panel` plugin
and a port report; see [Importing Omarchy
plugins](PLUGINS.md#importing-omarchy-plugins). There is no `gallery import`
command, the tool is run from a checkout.

## AI agents

`gallery agent` opens a coding agent in a new terminal window, in the manner
of Omarchy's `omarchy-agent`. `super + shift + ctrl + a` (in `gallery.skhd`)
runs it. The window is an ordinary tiled terminal, not a floating one, and
every press opens another.

```sh
gallery agent                       # open the default agent in a new window
gallery agent inline                # run it in this terminal instead
gallery agent status                # default agent, start directory, command
gallery agent list                  # every agent, whether each is on PATH, the default
gallery agent set codex             # choose a built-in as the default
gallery agent set aider --command "aider --yes"   # any other CLI, as the default
gallery agent dir ~/Work            # where the agent starts (default: $HOME)
gallery agent dir --clear           # back to $HOME
```

Install the agent itself first: `brew install --cask claude-code` for Claude
Code, or the install instructions of Codex, Gemini CLI, opencode and the
rest. `gallery agent list` shows which ones it can find on your `PATH`.

The built-in agents, and the command line each is started with (its own way of
saying "do not stop to ask"):

| Name | Command |
|---|---|
| `claude` (the default) | `claude --permission-mode bypassPermissions` |
| `gemini` | `gemini --yolo` |
| `opencode` | `opencode --auto` |
| `codex` | `codex --dangerously-bypass-approvals-and-sandbox` |
| `copilot` | `copilot --allow-all` |
| `crush` | `crush --yolo` |

`set <name> --command "<line>"` records any other agent. The line runs from
the start directory exactly as typed, so put the program first and its own
"do not ask" flag after it. It must not contain double quotes, backslashes or
newlines (use single quotes inside it), and the name may use only letters,
digits, `.`, `_` and `-`. `set <built-in>` without `--command` goes back to
the built-in's own command. Settings are in `state/agent.json`.

### Let your agent do it

The Gallery ships an agent skill, `gallery`, as Omarchy ships its `omarchy`
skill. It tells a coding agent where each setting lives, which files are
yours and survive updates, which `gallery` command applies a change, and the
rules that keep it safe: change only your own files, never restart yabai
without asking, run `gallery doctor` afterwards. So you can simply ask: "make
the gaps smaller", "add a key that opens Spotify", "make a darker copy of
this theme", "put Obsidian on my second display".

It is just as good for learning your way around. Ask it what a key does,
which keys move windows between Desktops, why a window does not tile, or
what you could change about the theme, and it answers from the same skill,
for the Gallery you have installed.

The installer copies the skill to `~/.config/gallery/agents/skills/gallery/`
and links it into two places: the shared `~/.agents/skills`, which Codex,
Gemini CLI, Copilot CLI, opencode and crush all read, and
`~/.claude/skills` for Claude Code, which reads only its own folder (made
only if Claude Code is set up; a Claude Code you set up later gets the link
at the next `./install.sh`). One link per agent on purpose: an agent that
finds the same skill in two of its folders may list it twice. It adds only a
link named `gallery`, never changes an agent's settings, and leaves a skill
of yours with that name alone. Uninstalling removes the links.

Treat it as you would any agent change: ask it to show its plan first, and
check what it did. `gallery doctor` and the file's backup (or `git` for your
own config) get you back.

For changing the Gallery's own code, `AGENTS.md` in the repository describes
the layout, the tests and the house rules.

### More than one agent

One agent is the **default**: the key and a bare `gallery agent` start it.
Any other agent is started **by name**, once, and the default stays as it
was:

```sh
gallery agent open gemini           # a built-in: needs no setup
gallery agent inline gemini         # the same, in this terminal

gallery agent add aider --command "aider --yes"   # register a custom agent
gallery agent open aider            # start it by name
gallery agent set aider             # or make it the default from now on
gallery agent remove aider          # forget it (not while it is the default)
```

`add` takes the same command line as `set --command`, with the same rules,
but leaves the default alone. A custom agent set as the default with
`set <name> --command` is registered at the same time, so it stays available
by name after you switch the default to another agent. `gallery agent list`
shows every agent, its command line if it has a custom one, and which is the
default. Registered agents live in `state/agents/`, one file each.

To give a second agent a key of its own, bind it in `local.skhd` (see
[Your own keys](#your-own-keys-localskhd)); the `## ` line puts it on the key
sheet:

```
## open Gemini, as a second coding agent
shift + ctrl + lalt - g : "$HOME/bin/gallery" agent open gemini
```

The start directory is `GALLERY_AGENT_DIR` if set (in the environment skhd
runs under), else the one recorded with `gallery agent dir`, else `~/Work`
(as on Omarchy; created on the first start if missing, used as it is if it
exists, and removed by the uninstall only if the agent created it and it is
still empty). A recorded folder that cannot be reached falls back to `~/Work`
with a warning. Never `$HOME`: agents do not remember a trust decision for
it and would ask on every start. Pointing it at one folder that holds your
repositories means an agent asks for trust once rather than per project.

**Security.** An agent started this way runs unattended, with the full file
and shell access of your account, in the start directory: it will not stop to
ask before it edits or deletes files or runs commands. That is on purpose,
because a window opened by a keypress could not show a prompt anyway. Choose
the start directory with that in mind, do not point it at your home folder, and do not set a custom command whose "do not ask" flag you do not
want.

### Pages an agent opens: the presenter

When an agent shows you a page -- a Claude artifact such as a UI mockup or a
report -- it arrives as a new Safari window. Instead of joining the tiles, it
goes to the Desktop's **presenter**: one floating Safari window, centred and
held above the tiles, like the theme picker. Every further page on that
Desktop becomes a tab in it, so several artifacts published at once (by one
session, two, or a background agent) never stack windows on top of each
other, and one close dismisses them all. Each Desktop has its own presenter.

**Which Desktop: the agent's.** The page opens on the Desktop of the agent
that published it, next to the conversation that asks about it, not on the
Desktop you happen to be looking at. If you are on that Desktop, the
presenter takes keyboard focus (a floating window stays on top only until a
tile is raised; point back at the terminal and focus follows the pointer
without raising, so the page stays in view). If you are working elsewhere,
on the other display, say, the page appears on the agent's Desktop and your
focus stays where it is. A Desktop not in view gets the page too; it is there
when you go back. A page nobody announced (a link you clicked) opens on the
Desktop in view.

The agent announces its pages through two hooks. For Claude Code, in
`~/.claude/settings.json`:

```json
"hooks": {
  "PreToolUse": [{ "matcher": "Artifact|mcp__claude-artifacts__.*", "hooks": [
    { "type": "command", "timeout": 10,
      "command": "[ -x \"$HOME/bin/gallery\" ] && \"$HOME/bin/gallery\" present hint --before; exit 0" }]}],
  "PostToolUse": [{ "matcher": "Artifact|mcp__claude-artifacts__.*", "hooks": [
    { "type": "command", "timeout": 10,
      "command": "[ -x \"$HOME/bin/gallery\" ] && \"$HOME/bin/gallery\" present hint; exit 0" }]}]
}
```

`present hint --before` says "a page from this agent is coming" (the hook
runs before the browser opens anything); `present hint` names the page's URL,
which tells two agents publishing at the same moment apart. Both find the
agent's window from `$ITERM_SESSION_ID`, so this works for agents running in
iTerm2; elsewhere pages go to the Desktop in view. Without the hooks the
presenter still works, on the Desktop in view.

The presenter is always a normal window, even when the Safari window in
front is a Private Browsing one (which would show the page signed out).

- **Keep a page**: tile its window (super+t). It is an ordinary window from
  then on, and the next page starts a new presenter.
- **Open a page there yourself** (from a script or a skill):
  `gallery present <url|file>`. Run from an agent's shell, it goes to that
  agent's Desktop. A page already open there is brought forward rather than
  opened twice; the match ignores the `#...` part and a trailing slash, so a
  deck that keeps its current slide in the address
  (`localhost:3004/#slide-5`) is still the same page.
- **A dev server restarted after an edit**: `gallery present --reload <url>`
  reloads the open tab (on its current `#slide`) instead of adding one.
  urban-hyperframes' `uhf present` does this.
- `gallery present status` shows the open presenters; `gallery present off`
  lets pages open as ordinary windows again, `on` turns it back on.
- **Which pages**: Claude artifact links (`https://claude.ai/artifact/...`) by
  default. Put your own list of regular expressions in
  `~/.config/gallery/state/presenter.json` as `"match": ["^https://...", ...]`.

Safari only: other browsers open a link from another app as a tab in an
existing window, which the tiler never sees created. The check is a yabai
signal on new Safari windows (`gallery-presenter` in `yabairc`); what it did
is logged in `~/Library/Logs/gallery-presenter.log`.

## Learn sheets

Learn (`super + space`) lists markdown files as a menu and renders the one you
pick; `q` or Esc closes it. The folder is `~/.config/gallery/sheets`: drop in
any `.md` file and it appears under its filename. Front matter is stripped.

A new install has **one sheet**, the generated key sheet. The rest are yours
to add: a sheet for the git commands you never remember, your editor, tmux,
the shortcuts of an app you use daily.

```sh
mkdir -p ~/.config/gallery/sheets
$EDITOR ~/.config/gallery/sheets/Git-Tricks.md
~/.config/skhd/learn list           # the sheet names
```

**Let your agent write them.** If you use a coding agent, it is the quickest
way to a good sheet. Ask it for the sheet and give it the full path, since the
agent works in its start directory, not in `~/.config`:

> Write a concise cheat sheet for tmux as
> `~/.config/gallery/sheets/Tmux.md`: short markdown tables grouped by task
> (sessions, windows, panes, copy mode), the default key bindings only.

Ask it to add to or tidy a sheet the same way. Learn picks up a new or changed
file the next time it opens; nothing needs reloading.

`Tiler-Keys.md` is the one generated sheet, rebuilt from the `## ` description
lines in `local.skhd`, `tiler.skhd` and `gallery.skhd` (`~/.config/skhd/learn
install`, which the installers also run). Do not edit it; edit the descriptions.
To read sheets from somewhere else, either replace the folder with a symlink
(`ln -s <folder> ~/.config/gallery/sheets`) or set `LEARN_SHEETS` in the
environment skhd runs under. An Obsidian user can instead set
`OBSIDIAN_VAULT` to the vault's folder; Learn then reads its `Cheat-Sheets`
subfolder (`LEARN_SHEETS` wins if both are set). Learn needs `fzf` and `glow`. More in
[tiler/README.md](../tiler/README.md#learn-cheat-sheets-on-a-key).

## Where to look next

- [README.md](../README.md): what the three parts are, how a theme change fans
  out, the command reference under "Usage".
- [INSTALL.md](INSTALL.md): installer flags, permissions, updating,
  uninstalling in full, troubleshooting.
- [THEMES.md](THEMES.md): the `colors.toml` keys, derived tokens, every file
  the renderer writes, hooks and wallpapers.
- [PLUGINS.md](PLUGINS.md): manifests and every plugin kind, the `window.gallery`
  bridge, QML plugins, importing Omarchy plugins.
- [tiler/README.md](../tiler/README.md): the full key table, tree repair,
  Learn, the yabai and skhd configuration.
- [patches/README.md](../patches/README.md): macOS overrides for imported
  plugins.
- `gallery doctor` checks the install; `gallery log` follows
  `~/Library/Logs/gallery.log`.
