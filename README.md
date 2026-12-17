# The Gallery

**An Omarchy-style tiled desktop for macOS, and a fine place to run your coding agents.**
A simple way for Mac users to get a taste of the Omarchy experience on top of
macOS, without the hassle of running Linux in a virtual machine.

[Omarchy](https://omarchy.org) is David Heinemeier Hansson's take on what a
desktop should be: Arch Linux and Hyprland, set up so that windows tile
themselves, the keyboard does the work, and everything looks good together
from the first boot. The Gallery brings that way of working to the Mac, in
the same spirit: good defaults, and the freedom to change every one of them
(see [Making it yours](docs/CUSTOMIZING.md)). It is not a port, and it does
not replace macOS. It borrows Omarchy's key bindings, themes, wallpapers and
plugin model, and even runs Omarchy's own QML plugins unmodified, on top of
the Mac you already have.

- **Tiling, the Omarchy way.** New windows tile themselves (yabai). Left
  Option is "super", the keys are Omarchy's (skhd), and the focused window
  wears an outline in the theme's accent colour (JankyBorders on macOS 14
  and later, Hammerspoon before that). Can't remember a key? super + space opens the Learn menu, a set of cheat sheets
  that includes one generated from the live key bindings.
- **One theme, everywhere.** Pick one of Omarchy's themes and it is applied
  to everything at once: your terminal (iTerm2, Ghostty, kitty or WezTerm),
  the focus outline, the wallpaper, btop, superfile and the font.
- **Made for coding agents.** One key (shift + ctrl + super + a) opens your
  agent of choice (Claude Code, Codex, Gemini, opencode, or any other CLI) in a
  new tile, started in the folder you keep your projects in. Run three side
  by side, each on its own task, and move between them with the keyboard.
- **An agent that knows the Gallery.** The Gallery installs a skill that
  shows your agent every key, setting and `gallery` command. New to it? Ask
  "how do I move this window to Desktop 3?" or "what can I change about the
  outline?". Know your way around? Ask for the tweak itself: "make the gaps
  smaller", "put Spotify on super + p".
- **Omarchy plugins on a Mac.** A small plugin host, modelled on Omarchy 4's
  plugin system, runs floating terminal tools, background services and
  unmodified Omarchy QML plugins such as Radio Atlas.

**Try it without committing.** Getting in, trying it and getting out again
are each one command. You need [Homebrew](https://brew.sh) and Hammerspoon
first. The Gallery's windows open in iTerm2 (recommended), Ghostty, kitty or
WezTerm, not Apple's Terminal; if you have none of them, the installer adds
iTerm2 (see [Prerequisites](#prerequisites)):

```sh
git clone https://github.com/locupleto/the-gallery && cd the-gallery
./install.sh               # install; macOS then asks for a few permissions
gallery doctor             # check that everything is in place
```

Your coding agent starts in `~/Work` (made on first use, as on Omarchy). To
start it in the folder that holds your repositories instead:
`gallery agent dir ~/Code` ([how, and why](docs/FAQ.md#which-folder-does-my-coding-agent-start-in-and-how-do-i-change-it)).

(The installer puts `gallery` in `~/bin`. If that is not on your PATH yet,
it prints the one line to add; until you have added it and opened a new
terminal, type `~/bin/gallery` instead.)

Your terminals follow the theme from the start: every installed iTerm2,
Ghostty, kitty and WezTerm (for a WezTerm config of your own, the installer
prints the two lines to add). Their settings are backed up first and come
back with `gallery off`, with `gallery console native`, or when you
uninstall. See [Terminals](docs/CUSTOMIZING.md#terminals).

Then press **super + space** (super is left Option) for the Learn menu, or
**super + shift + space** for every key on one sheet, open a few windows
with **super + return**, and browse the themes with **shift + ctrl + super +
space**. Wondering how something works? Press **shift + ctrl + super + a**
and ask your agent. To take a break from it:

```sh
gallery off                # plain macOS: windows back where they were, keys normal
gallery on                 # and back (or press shift + ctrl + super + escape)
```

And if you miss the old way for good, `./install.sh --uninstall` removes it
and puts back every file it changed. The full walk-through is in
[Getting started](docs/GETTING-STARTED.md).

Credit where it is due: the ideas, the key bindings, the themes, the
wallpapers and the plugin model are Omarchy's. The theme colours and QML
components are used under Omarchy's MIT licence (see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). The Gallery is an
independent project and is not affiliated with the Omarchy project.

![A tiled desktop in the osaka-jade theme: nvim, superfile, btop and fastfetch, with the accent outline on the focused window](assets/screenshots/tiling.jpg)

## A look around

**One theme, everywhere at once.** `gallery theme set` recolours the
terminals, the focus outline, the wallpaper, btop and superfile together.
Here is the same desktop in osaka-jade, tokyo-night, catppuccin-latte and
gruvbox:

![The same tiled desktop in four themes](assets/screenshots/themes.jpg)

**Omarchy's wallpapers come along.** Every theme brings its own
backgrounds. They are not in this repository: the installer downloads them
from Omarchy itself (about 50 MB; `--no-wallpapers` skips that). The tokyo-night theme on its
quattro wallpaper:

![tokyo-night: two tiles beside Omarchy's quattro wallpaper](assets/screenshots/wallpapers.jpg)

And kanagawa, retro-82, catppuccin and lupine, each on its own background:

![Four themes on their own Omarchy wallpapers](assets/screenshots/wallpapers-more.jpg)

**Your agents, tiled.** Claude Code building a web page, Gemini running the
tests for an API and a second Claude tidying some notes, each in its own
tile and its own project folder (see
[Set up your coding agent](docs/GETTING-STARTED.md#set-up-your-coding-agent)):

![Claude Code, Gemini and Claude Code working side by side in tokyo-night](assets/screenshots/agents.jpg)

**Floating TUIs, Omarchy style.** Pickers and glance-and-dismiss tools open
as floating, centred terminals over the tiles, under the same glass. The
theme picker previews each theme's palette and wallpapers; the Learn menu
pages through cheat sheets, including one generated from the live key
bindings:

![The theme picker floating over the tiles](assets/screenshots/theme-picker.jpg)

![The Learn menu showing the generated key-binding sheet](assets/screenshots/learn.jpg)

**Omarchy plugins on macOS.** Radio Atlas is an unmodified Omarchy QML
plugin, running through the Gallery's Quickshell shim; the weather panel is
a floating TUI:

![Radio Atlas and the weather panel](assets/screenshots/plugins.jpg)

**Your terminal.** iTerm2, Ghostty, kitty and WezTerm all take the theme,
the glass and the font, and follow a theme change live (see
[Terminals](#terminals)):

![iTerm2, Ghostty, kitty and WezTerm tiled side by side in one theme](assets/screenshots/terminals.jpg)

## The whole thing on one page

Nothing here is a daemon of its own. The Gallery is three borrowed tools
(skhd, yabai, Hammerspoon) wired together by shell scripts, a Lua Spoon,
one Python renderer and a directory of small JSON manifests. Read the map
top to bottom: keys go in at the top, pixels come out at the bottom.

```
                            ┌─────────────────────────────┐
                            │ you   (left Option = super) │
                            └──────────────┬──────────────┘
                                           │  every hotkey on the Mac goes through here
                                           ▼
            ┌───────────────────────────── skhd ──────────────────────────────┐
            │    skhdrc ──.load──▶  local.skhd · tiler.skhd · gallery.skhd    │
            └───┬──────────────────────────┬──────────────────────────────┬───┘
          super+h/j/k/l               super+space              shift+ctrl+lalt+space,
      super+1..9, f, t ...                                        lalt+shift+0, ...
                │                          │                              │
                ▼                          ▼                              ▼
 ┌────────────────────────────┐  ┌──────────────────┐  ┌────────────────────────────────────┐
 │ ① TILING          tiler/   │  │ Learn            │  │ ③ PLUGINS      bin/gallery (CLI)   │
 │                            │  │                  │  │                                    │
 │ yabai       bsp tiles,     │  │ cheat sheets:    │  │ a plugin is a directory with a     │
 │             gaps, rules    │  │ markdown notes   │  │ manifest.json naming its kinds:    │
 │ JankyBorders focus outline │  │ rendered by glow │  │                                    │
 │ focus-dir   Hyprland-style │  │ in a floating,   │  │ tui, menu   floating terminal +    │
 │             neighbour pick │  │ centred terminal │  │             fzf/glow/btop, put     │
 │ rules.local app → Space    │  │ window           │  │             there by a yabai rule  │
 │             ("home")       │  └──────────────────┘  │ panel,      Hammerspoon webview    │
 │ ghosts      relaunch what  │                        │ overlay     (Gallery.spoon)        │
 │             yabai can't see│                        │ qml         PySide6 host running   │
 │ tree-guard  close a hole in│                        │             Omarchy QML unchanged  │
 │             the tree       │                        │ service,    background timers      │
 └────────────────────────────┘                        │ bar-widget  inside the Spoon       │
                                                       └────────────────────────────────────┘
                                                                          │
                                           ┌──────────────────────────────┘
                                           ▼
 ┌───────────────────────────────────────────────────────────────────────────────────────────┐
 │ ② THEMES   one theme, rendered onto everything at once  (the flow below)                  │
 │   terminal windows · focus outline · wallpaper · panel CSS · btop · superfile · widgets   │
 └───────────────────────────────────────────────────────────────────────────────────────────┘
```

Two rules keep the picture this simple:

- **skhd is the only hotkey grabber.** The Gallery never registers keys of
  its own; its bindings are one file, `skhd/gallery.skhd`, that the tiler's
  `skhdrc` loads after the tiler's own `tiler.skhd` and your `local.skhd`.
  Every key on the map above is a line in one of those files.
- **Hammerspoon is optional for most of it.** `tui` and `menu` plugins are
  pure shell + a terminal + yabai (`bin/gallery-tui`, `bin/gallery-menu`), so
  the Themes picker, System Monitor and Learn all work with the Spoon
  stopped. Only `panel`, `overlay`, `service` and `bar-widget` kinds live
  inside Hammerspoon.

### What happens when you change theme

`gallery theme set <name>` (or `theme next`, or picking one in the Themes
plugin) is the one command that touches everything. It fans out like this:

```
 gallery theme set <name>
          │
          ▼
 ~/.config/gallery/themes/current ─▶ <name>/colors.toml        Omarchy's own theme files, vendored
          │
          ▼
 render-theme.py     reads colors.toml + your prefs in state/{font,console,widgets,borders}.json
          │
          ├─▶ state/theme.css ─────────────────▶ any consumer that wants a stylesheet
          ├─▶ state/theme.json ────────────────▶ Gallery.spoon (panel / overlay variables)
          ├─▶ state/theme.sh ──────────────────▶ gallery-borders, tui plugins, your scripts
          ├─▶ iTerm2 …/gallery-theme.json ─────▶ every floating Gallery window
          ├─▶ iTerm2 …/gallery-console.json ───▶ your everyday terminal         (opt-in: gallery console)
          ├─▶ state/terminals/* ───────────────▶ the same for Ghostty, kitty, WezTerm (gallery terminal)
          ├─▶ btop theme ──────────────────────▶ System Monitor plugin
          └─▶ superfile theme (transparent) ───▶ the `spf` file manager
          │
          ▼
 hooks/theme-set.d/*      every executable, in name order, theme name as $1
     10-log-theme.sh       append a log line
     20-borders.sh         recolour the JankyBorders focus outline
     30-wallpaper.sh       put the theme's wallpaper on every Space
          │
          ▼
 Gallery.spoon reloads over IPC — open panels pick up the new colours
```

`theme render` re-runs the renderer only (no hooks, no Spoon). `console`,
`font`, `widgets` and `borders` record a preference in `state/*.json` and
trigger that same render (`borders` also re-applies the outline); `bg` records
the wallpaper choice and calls the wallpaper hook directly. See
[docs/THEMES.md](docs/THEMES.md#what-re-themes-when).

`theme offload <name>` (`ctrl-x` in the theme picker) frees a theme's
disk on this Mac when a copy is kept elsewhere, and `theme restore` brings it
back; see [docs/THEMES.md](docs/THEMES.md#offloading-a-theme).

### Where it all lives

`install.sh` copies the repo onto the boot volume (launchd-started tools
cannot read an external disk; see the comment in the script), so the
running system is always a copy:

| In the repo | Installed to | Job |
|---|---|---|
| `tiler/yabairc`, `tiler/skhdrc`, `tiler/tiler.skhd`, `tiler/learn`, `tiler/focus-dir`, `tiler/yabai-layout` | `~/.config/yabai/`, `~/.config/skhd/` | tiling, hotkeys, Learn |
| `skhd/gallery.skhd` | `~/.config/skhd/gallery.skhd` | the Gallery's own key bindings |
| `Gallery.spoon/` (`init.lua` + `lib/*.lua`) | `~/.hammerspoon/Spoons/Gallery.spoon` | plugin host: manifests, panel/overlay/service/bar-widget kinds, IPC |
| `plugins/*/manifest.json` | `~/.config/gallery/plugins/` | bundled plugins; `gallery add <git-url>` puts third-party ones beside them |
| `themes/*/colors.toml` | `~/.config/gallery/themes/` | vendored Omarchy themes (+ any you drop in by hand) |
| `tools/render-theme.py` | `~/.config/gallery/bin/render-theme.py` | the one renderer in the flow above |
| `tools/hooks/*.sh` | `~/.config/gallery/hooks/theme-set.d/` | theme-set hooks; add your own beside them |
| `qml/` (`host.py`, `shim/`, `vendor/`) | `~/.config/gallery/qml/` | PySide6 host + a Quickshell shim so Omarchy QML plugins run unmodified |
| `patches/<plugin-id>/` | `~/.config/gallery/patches/` | macOS overrides laid over imported Linux plugins on every install/update |
| `bin/gallery`, `gallery-tui`, `gallery-menu`, `gallery-qml`, `gallery-borders`, `gallery-agent`, `gallery-hs` | `~/bin/` | the CLI and the helpers it shells out to |
| — | `~/.config/gallery/state/` | generated: rendered theme files + your `*.json` preferences |
| — | `~/.config/gallery/gallery.json` | which plugins are enabled |
| — | `~/.config/gallery/feed/<id>.json` | `bar-widget` output, for Übersicht or anything else to read |

Everything in the left column is re-created by `./install.sh`, so `git
pull && ./install.sh` is the whole upgrade path. What is *yours* — the
`state/` prefs, `gallery.json`, `ghosts.conf`, the `themes/current` link,
themes you dropped in by hand, and plugins added with `gallery add` — is
left alone by the installer.

## What it is

- `tiler/` — yabai + skhd tiling and hotkeys (left Option as "super"),
  JankyBorders, and the Learn cheat-sheet menu. See `tiler/README.md`.
- `themes/` — vendored Omarchy colour themes (see `themes/UPSTREAM.md`) plus
  `tools/render-theme.py`, which renders the active theme into CSS, JSON, an
  iTerm2 profile (plus theme files for Ghostty, kitty and WezTerm), and a
  shell fragment.
- `Gallery.spoon` — the Hammerspoon Spoon that loads plugin manifests and
  manages plugin windows.
- `plugins/` — bundled plugins, each a self-contained directory.
- `bin/gallery` — a CLI for controlling Gallery from the shell.

## Install

### Prerequisites

Have these in place on a new Mac before running the installer. The Gallery
runs on macOS 12 Monterey and later, on Apple silicon and Intel alike:

| macOS | What is different |
|---|---|
| 14 Sonoma and later | nothing: everything below works |
| 13 Ventura | the focus outline is drawn by Hammerspoon, because JankyBorders needs macOS 14 (the installer skips it); it trails a window you drag by a moment. Not tested here: if Homebrew has no prebuilt packages for it, use `--minimal` as on Monterey |
| 12 Monterey | the Hammerspoon focus outline, as on Ventura; Hammerspoon 1.0.0 and iTerm2 3.6.x installed by hand, kitty instead of Ghostty, and `--minimal` to skip hours of compiling (see [Older Macs](docs/INSTALL.md#prerequisites)) |


| Prerequisite | How | Why |
|---|---|---|
| **Homebrew** | [brew.sh](https://brew.sh) | the installer brews everything else; it stops up front if `brew` is missing |
| A terminal: iTerm2, Ghostty, kitty or WezTerm | `brew install --cask iterm2` (or `ghostty`, `kitty`, `wezterm`) | every floating TUI window, Learn, `super+return` and the agent window open in it; iTerm2 is the most tested and the default whenever it is installed. Apple's Terminal is not supported; with none of the four installed, the installer brews iTerm2. See Terminals |
| Hammerspoon | `brew install --cask hammerspoon` | the plugin host (the installer refuses to run without Hammerspoon.app) |
| *Optional:* a folder of markdown sheets | — | the Learn menu reads them; Obsidian is not required (see Learn) |
| *Optional:* a coding agent | `brew install --cask claude-code` (or Codex, Gemini, opencode, ...) | the agent key, shift + ctrl + super + a; see `gallery agent list` |
| *Optional:* chafa, uv | `brew install chafa uv` | picker previews; the venv for the `qml` kind |

The stock `/bin/bash` 3.2 is enough.

### Running it

```sh
./install.sh
```

This copies the Spoon and bundled plugins onto the boot volume (see the
rationale comment in `install.sh` for why they are copied rather than
symlinked) and wires `~/.hammerspoon/init.lua` to load Gallery. It also
installs yabai, skhd, JankyBorders (macOS 14 and later), fzf and glow, plus the companion apps
btop (the System Monitor plugin) and superfile (a themed `spf` file manager)
unless run with `--minimal`, renders the current theme, and starts
Hammerspoon. macOS then asks for Accessibility (Hammerspoon, yabai, skhd)
and a few Automation grants by hand; `gallery doctor` lists what is still
missing. Updating later is `git pull` followed by the same `./install.sh`.

The installer does not overwrite anything of yours without keeping it: a file
it replaces is moved to `<name>.gallery-bak` first, a file it edits in place
(such as `init.lua`) is copied there once before the first edit, and
everything it writes is listed in `~/.config/gallery/state/install-manifest.tsv`.
`./install.sh --dry-run` says what it would back up. To remove the Gallery and
put the Mac back as it was:

```sh
./install.sh --uninstall          # restores backups, removes what it installed
./install.sh --uninstall --purge  # ... and deletes ~/.config/gallery too
```

`--keep-wallpaper` skips the wallpaper restore (`gallery bg restore` does it
on its own). The Homebrew formulae stay. Details are in
[docs/INSTALL.md](docs/INSTALL.md#uninstalling).

[docs/INSTALL.md](docs/INSTALL.md) is the full walkthrough: flags, the order
of the permission grants, verification and troubleshooting.

### Make it yours

New to tiling? Start with [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md); common
problems are in [docs/FAQ.md](docs/FAQ.md).

Your own keys go in `~/.config/skhd/local.skhd`, your own yabai settings in
`~/.config/yabai/yabairc.local`, and your own themes, plugins, hooks and
Learn sheets under `~/.config/gallery/`; updates never overwrite those.
[docs/CUSTOMIZING.md](docs/CUSTOMIZING.md) says what is yours and what an
update replaces, and has recipes for keys, tiling, themes, wallpapers, fonts,
plugins, the coding agent and sheets.

Or ask your coding agent, to explain ("what does super + t do?", "where do
my own keys go?") or to make the change ("make the gaps between windows
smaller", "put Spotify on super + p"). Like Omarchy, the Gallery ships an
agent skill that tells the agent how the Gallery works, where each setting
lives and how to apply a change safely; the
installer links it into `~/.agents/skills`, which Codex, Gemini CLI, Copilot
CLI, opencode and crush read, and into Claude Code's `~/.claude/skills`
([more](docs/CUSTOMIZING.md#let-your-agent-do-it)).

## Tiling and hotkeys

`install.sh` installs the tiler first (yabai, skhd, JankyBorders, Learn) via
`tiler/install.sh`, then copies the Gallery's own key bindings into place.
skhd is the only hotkey grabber on the system: Gallery bindings live in
`skhd/gallery.skhd`, loaded by `tiler/skhdrc` (after your `local.skhd` and the
tiler's `tiler.skhd`),
so the Gallery never registers its own hotkeys. Pass `--skip-tiler` to
`install.sh` to skip the tiler step (e.g. on a machine that should run only
the plugin host and theming). See `tiler/README.md` for the full key table,
Learn, and the once-per-machine manual steps (Accessibility, Mission Control
shortcuts, Secure Keyboard Entry).

## Terminals

Every terminal window the Gallery opens (floating TUIs, Learn, `super+return`,
the coding agent) is opened by one script, `bin/gallery-term`, in whichever of
iTerm2, Ghostty, kitty or WezTerm is configured. With nothing configured it
uses iTerm2 if installed, else the first installed of Ghostty, kitty, WezTerm.

```sh
gallery terminal            # which one, and whether it is installed
gallery terminal list       # supported terminals: installed? current?
gallery terminal set kitty  # record it (state/terminal.json) and re-render the theme
```

Floating Gallery windows always get the Gallery theme; tiled windows
(`super+return`, the agent) use your own config. How each terminal does it:

| | floating window theme | title (for yabai) | theme change in running windows | `gallery console theme` |
|---|---|---|---|---|
| iTerm2 | the "Gallery" dynamic profile | set by the command | dynamic profiles reload themselves | the "Console" profile: tiles open with it, and it is made iTerm2's default (your own default is noted and given back) |
| Ghostty | palette set by escape sequences in that window (opacity and blur are yours) | set by a wrapper | `reload_config` over AppleScript, if running | one `config-file = ?...` line in `~/.config/ghostty/config` |
| kitty | `--config` with the rendered `kitty.conf` | `--title` | kitty re-reads the changed include itself; `kitty @ set-colors` too, if remote control is on | one `include ...` line in `~/.config/kitty/kitty.conf` |
| WezTerm | `--config` glass plus escape-sequence palette | set by a wrapper | automatic (the module is on wezterm's reload watch list) | two Lua lines in your `wezterm.lua` |

The renderer writes `ghostty.conf`, `kitty.conf` and `wezterm.lua` into
`~/.config/gallery/state/terminals/` on every render, whatever terminal is
configured. `console theme` (the state a fresh install starts in) adds exactly
one marked include line to the config of every installed Ghostty and kitty (creating the file if missing, with a `.gallery-bak` copy
before the first edit of an existing one); `console native` removes it. For
WezTerm it never edits your Lua: it prints the two lines to add, and writes
`~/.wezterm.lua` with them only when you have no wezterm config at all. Running
kitty windows pick a theme change up by re-reading the changed include; with
remote control enabled in `kitty.conf` (`allow_remote_control socket-only` and
`listen_on unix:/tmp/kitty`) the renderer also pushes the colours at once.

iTerm2 and Ghostty are driven over AppleScript, so the first window raises the
Automation prompt for the caller. Alacritty is not supported yet: `gallery-term`
has one small adapter per terminal, and Alacritty's can be added the same way.

## Usage

```sh
gallery off | on |
gallery status | list [--json] | open <id> | close <id> | toggle <id> |
gallery enable <id> | disable <id> | validate <dir> |
gallery add <git-url> [--enable] [--yes] | update [id] | remove <id> [--yes] |
gallery clone <id> <new-id> |
gallery theme list | current | set <name> | render | next |
gallery bg list | current | set <file> | next | prev | apply | restore |
gallery console status | theme | native | toggle |
gallery terminal [status] | list | set <iterm2|ghostty|kitty|wezterm> |
gallery font status | set <family> [size] [weight] | native | list |
gallery widgets status | available | theme | native | toggle |
gallery borders status | width <n> | bright on|off|toggle |
gallery glass [status] | set <transparency 0-0.9> [<blur 0-64>] | default |
gallery home show | save [--roam A,B] [--dry-run] | apply |
gallery ghosts [list] | fix [OWNER|ID] | forget |
gallery present [--reload] <url|file> | on | off | status |
gallery agent [open [<name>]] | inline [<name>] | status | list | set <name> [--command "<line>"] |
              add <name> --command "<line>" | remove <name> | dir [<path>|--clear] |
gallery reload | log | doctor | install
```

`add`, `update`, `remove`, and `clone` mirror Omarchy's `plugin` verbs:
`add` clones a plugin from git into `~/.config/gallery/plugins`, `update`
fast-forwards git-managed plugins, `remove` disables and deletes (or
archives) one, and `clone` duplicates an installed plugin under a new id.

`theme set <name>` atomically points `~/.config/gallery/themes/current` at
the named theme, re-renders it (CSS/JSON/terminal themes/shell fragment via
`tools/render-theme.py`), runs every executable in
`~/.config/gallery/hooks/theme-set.d/` with the theme name as its argument,
and asks the running Spoon to reload over IPC. `theme next` does the same
for the alphabetically next installed theme, wrapping around. `theme
render` just re-runs the renderers for the current theme, without touching
hooks or the Spoon. Themes come from `themes/` (vendored via
`tools/vendor-omarchy-themes.sh`) plus anything a user drops into
`~/.config/gallery/themes/` by hand.

`bg ...` records a per-theme wallpaper choice in
`~/.config/gallery/state/backgrounds.json` and applies it through the
`30-wallpaper.sh` hook; `bg next`/`prev` cycle the current theme's
`backgrounds/` directory. System Events only reaches the display default and
the primary Space; a Space that was ever given its own picture keeps an
override in `~/Library/Application Support/com.apple.wallpaper/Store/Index.plist`
that shadows it, so the hook then copies the new picture into every Space
entry there and restarts WallpaperAgent. `GALLERY_WALLPAPER_ALL_SPACES=0`
keeps it to the plain System Events apply. Two files named `<stem>.left.<ext>`
and `<stem>.right.<ext>` form a pair for two displays (leftmost display gets
left, the next right; see `docs/THEMES.md`); a pair is one entry for `bg
list|set|next|prev`.

`console ...` decides whether your everyday terminal follows the theme (see
Terminals for Ghostty, kitty and WezTerm; this paragraph is iTerm2). The
renderer writes a second dynamic profile,
`~/Library/Application Support/iTerm2/DynamicProfiles/gallery-console.json`
("Console"), declared as a child of your own "Default" profile, so it
inherits font, keys and every other setting. In `native` mode the file
carries no colour keys and Console is identical to Default; in `theme` mode
it carries the active theme's colours, and iTerm pushes the change into
already-open windows. The mode is stored in
`~/.config/gallery/state/console.json` and re-applied on every `theme
set`/`next`/`render`. Inside the theme picker, `ctrl-t` toggles it.

While the console follows the theme, the Gallery also makes Console iTerm2's
default profile, so iTerm2's own Cmd-N windows follow it, and sets iTerm2's
window style to Minimal, so the title bar and tabs take the theme's
background too. Your own values are noted first and come back with
`native`, `gallery off` and uninstalling. A running iTerm2 puts its own
settings back over any outside change, so while it runs the change waits
until you quit it. `gallery console status` prints
`default profile: Console (ok)` once it has taken.

`font ...` records a single Gallery-wide monospace font preference in
`~/.config/gallery/state/font.json` (`{"family", "size", "weight"}`;
missing means "native" -- no font opinion, everything inherits its host's
own default font exactly as before this feature existed). `font set
<family> [size] [weight]` validates the family against `fc-list` (size
defaults 13, weight Regular), records it, and re-renders; `font native`
clears it. The renderer resolves the family/weight to the PostScript name
iTerm2's "Normal Font" profile key wants (via `fc-list`) and adds it to
both the floating Gallery profile and the Console profile (theme mode
only), alongside `"Use Non-ASCII Font": false` so Nerd Font glyphs come
from the same face; if resolution fails it warns to stderr and renders
without a font opinion rather than crashing. `font list` shows installed
Nerd Fonts. The QML plugin host (`qml/host.py`) reads the same file and,
when a family is set and installed, puts it first in the "monospace" alias
fallback list it already resolves Omarchy's icon font from.

`widgets ...` themes an Übersicht widget set through
`~/.config/gallery/state/crystal.css`; without such a set it does nothing.
See [docs/THEMES.md](docs/THEMES.md).

`borders ...` controls the focused-window frame JankyBorders draws
(`bin/gallery-borders`). The active colour follows Omarchy's own rule: a
theme's `hyprland_active_border` in `colors.toml` if it defines one, else
`accent`, with gradients (and their angle) honoured via JankyBorders' own
`gradient(top_left=...,bottom_right=...)` syntax. Width is 1-12 (default
5); "bright" mixes every active-border colour toward the theme's
`bright_foreground` (falling back to `light_foreground`, then
`foreground`) at a fixed ratio. Both prefs live in
`~/.config/gallery/state/borders.json` and are re-applied on every theme
render. Inside the theme picker, `ctrl-w` cycles width through the presets
3/5/8/12 and `ctrl-b` toggles bright.

`agent ...` launches a coding agent in a terminal window, modelled on
Omarchy 4's `omarchy-agent`. `shift+ctrl+super+a` — Omarchy's own keys — opens
the default agent in `$HOME`, or in the directory recorded with `gallery
agent dir <path>` (per machine; `GALLERY_AGENT_DIR` overrides it, and if it
is unreachable the agent starts in `$HOME` rather than not at all). Omarchy
starts in `$HOME/Work` because an agent will not remember a trust decision
for `$HOME`: pointing it at one directory holding every repo means one
approval instead of one per session. Like Omarchy, each agent is started with
its own spelling of
"do not stop to ask" — `claude --permission-mode bypassPermissions`, `gemini
--yolo`, `opencode --auto`, and so on — because a keypress-launched agent that
waits for an approval it cannot show is useless. That is a deliberate posture:
the agent has full file and shell access, unattended, in that directory.
`gallery agent set <name>` records the default in
`state/agent.json` (`gallery agent list` shows which are installed), and
`inline` runs it in the current terminal instead of a new window. Any other
agent CLI works with `gallery agent set <name> --command "<command line>"`
(for example `--command "aider --yes"`): the line is stored in `agent.json` and
run, from the start directory, as typed, so put the program first and its own
"do not ask" flag after it. It may not contain double quotes, backslashes or
newlines (use single quotes inside it); `gallery agent set claude` goes back to
a built-in. Only one agent is the default, but any other starts by name, once,
with `gallery agent open <name>`; `gallery agent add <name> --command "<line>"`
registers a custom one without making it the default (see
[More than one agent](docs/CUSTOMIZING.md#more-than-one-agent)).

The window is an **ordinary terminal window, tiled like any other** — not a
floating Gallery surface. Omarchy's launcher ends in `omarchy-launch-tui
--app-id=org.omarchy.agent`, and that script is only `xdg-terminal-exec -e
<command>`: the app-id exists so rules and themes *can* single the agent out,
but nothing floats it, so Hyprland tiles it. Floating and centred is right for
btop and the Learn sheets, which are glanced at and dismissed, and wrong for a
window that is worked in for an hour beside an editor. As in Omarchy, every
press opens another agent rather than focusing the first: one per repo, one
per task. (It shipped for one day as a floating `tui` plugin; that was the
house convention applied past the point where it fitted.) The window runs a
login shell, because the terminal inherits launchd's `PATH`, which has neither
Homebrew nor the node prefixes — and therefore no `claude` — on it.

`ghosts ...` deals with windows the tiler cannot see. A window created while
the screen is locked -- usually an app's own updater quitting and relaunching
it overnight -- gets no accessibility reference: yabai never sees it, cannot
tile it, and macOS parks it at window layer -1 under every tile, where it
shows only as ghost text through the terminal glass. Nothing gives such a
window AX afterwards; the cure is a fresh one, i.e. relaunching the app. The
`gallery.ghosts` service plugin compares the window server's on-screen list
(via JXA, no extra grants) with yabai's every 30 s -- never while the screen
is locked, since acting behind the lock is what makes ghosts -- and fixes
what it finds without a word: the owning app is quit gracefully (its own
unsaved-changes sheet still protects you; an app that declines is left
alone) and reopened. Apps in `NO_RELAUNCH` (terminals, VM hosts, calls) are
never restarted unasked, because the restart is the damage; those, and an
app that refused to quit, get one silent notification banner -- the only
two cases that need a human (`ANNOUNCE` 0 never, 1 banner, 2 banner and a
spoken line through an optional `~/bin/tts-say`). The opposite failure is caught too: an "orphan" is a window
yabai sees but that has lost its node in the Space's tree (it reports
`split-type` none while its neighbours report a split) and sits unmanaged on
top of another tile; the watcher re-inserts it by toggling float twice.
When orphans appear on a Desktop in view beside an AX-less window yabai still
counts as a tile (a stub left by a reboot), that stub is what broke the tree:
its app is relaunched first, then the orphans are re-tiled. Without orphans
beside it such a stub is left alone, since it costs nothing.
The inverse of a ghost is caught as well: an "undrawn" window is one yabai
holds as an ordinary visible tile while the window server does not draw it,
so its tile shows only wallpaper (seen with a window macOS restored at
login). It is relaunched like a ghost, once it has been missing from the
on-screen list in two samples and for the grace period, and only while
another tile is confirmed on screen.
`gallery ghosts` lists them, `fix` relaunches or retiles on request.
Overrides live in `~/.config/gallery/ghosts.conf`; the log is
`~/Library/Logs/gallery-ghosts.log`.

`present ...` is the presenter: a page an agent opens for you (a Claude
artifact, by default) floats centred above the tiles in one Safari window per
Desktop, and every further page becomes a tab in it, so several at once never
pile up. It opens on the agent's Desktop, not the one you are looking at, and
leaves your focus alone when you are working elsewhere (two agent hooks
announce the pages; `present hint`). Tile the window (super+t) to keep it. `gallery present <url|file>` sends a page there yourself. See
[docs/CUSTOMIZING.md](docs/CUSTOMIZING.md#pages-an-agent-opens-the-presenter).

Run `gallery` with no arguments, or see `bin/gallery`, for the full verb
list.

## Documentation

- [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md): the first half hour: the
  help keys, a guided walk, the commands you use most, setting up a coding
  agent.
- [docs/FAQ.md](docs/FAQ.md): keys that do nothing, Spaces, characters,
  windows that will not tile, updating and uninstalling.
- [docs/INSTALL.md](docs/INSTALL.md): step-by-step setup on a new Mac,
  installer flags, permissions in order, verification, updating and
  uninstalling, troubleshooting.
- [docs/CUSTOMIZING.md](docs/CUSTOMIZING.md): making it yours: what an update
  overwrites and what it keeps, your own keys, tiling settings, themes,
  wallpapers, fonts, plugins, the coding agent and Learn sheets.
- [docs/PLUGINS.md](docs/PLUGINS.md): writing a plugin: manifest fields, the
  kinds, the `window.gallery` bridge, enabled state, Spoon IPC, importing
  Omarchy plugins.
- [docs/THEMES.md](docs/THEMES.md): writing a theme, derived tokens, every file
  the renderer writes, theme-set hooks, wallpapers, what re-themes when.
- [tiler/README.md](tiler/README.md): the tiling layer, key table and Learn.
- [qml/README.md](qml/README.md): the QML host and its Quickshell shim.
- [patches/README.md](patches/README.md): macOS overrides for imported plugins.
- [CHANGELOG.md](CHANGELOG.md): what changed in each release.

## Contributing

The Gallery is a personal project, built for one person's Macs and shared in
case it is useful to others. You are welcome to use it, fork it and make it
your own.

- **Bugs and questions:** open an issue. Say which macOS version and Mac you
  are on, and include the output of `gallery version` and `gallery doctor`. Replies come when time
  allows, not on any schedule.
- **Pull requests** are welcome, but there is no promise that one will be
  merged. Small, focused fixes stand the best chance; for anything larger,
  open an issue first so we can agree on it before you spend the time. Run
  `tests/run.sh` (on a Mac with the Gallery installed and the screen
  unlocked) before sending one. [AGENTS.md](AGENTS.md) describes the code's
  layout and house rules, for you and for a coding agent.
- **Security problems:** report them privately, not in an issue; see
  [SECURITY.md](SECURITY.md).

## Licence

MIT; see `LICENSE`. The Omarchy theme colours and QML components, the Radio
Atlas helper scripts under `patches/` and the Meteocons weather icons are MIT
licensed by their authors; their notices are in `THIRD_PARTY_NOTICES.md`,
which also covers the Omarchy wallpapers seen in the screenshots (not
included in this repository).
