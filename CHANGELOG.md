# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- About dialog: link "A star in the freiversum" to https://freiversum.de/, the umbrella site of
  the author's independent projects.
- Local Flatpak build (`build-aux/flatpak/build.sh`): GNOME 51 runtime, VTE and libghostty-vt built in, the
  shell runs on the host through `flatpak-spawn --host`. Not published anywhere.
- Experimental libghostty terminal engine, off by default: build with `cargo build --features ghostty`
  (needs libghostty-vt 1.0), choose it with the environment variable `PARKETT_BACKEND=ghostty` or the
  setting `terminal-backend` (row *Terminal engine* in the preferences, shown in builds with the feature): scrollbar, links, search, selection, OSC 7/133 shell marks through
  `vte.sh`, screen reader text (role terminal, `GtkAccessibleText`), cursor and text blinking, bold-is-bright, and starting the shell on the host from inside a Flatpak sandbox (`flatpak-spawn --host`). Not complete yet, see `docs/LIBGHOSTTY.md`.

### Changed
- libghostty engine: mouse selection works like VTE (GNOME Console). Single click and drag
  selects characters from the nearest gap between cells (a plain click selects nothing), double
  click selects a word (paths, e-mail addresses and URLs count as one word) and dragging adds whole
  words, triple click selects the whole line from the left to the right edge and dragging adds
  whole lines, Shift+click extends the selection, dragging above or below the text scrolls.
  Whole lines are drawn selected across the full width.
- The repository moved to the freiversum organization: https://github.com/freiversum/parkett. Old `github.com/linuxundich/parkett` links and clone URLs redirect.
- README restructured: feature grid, screenshots beside the text, facts at a glance.
- Internal: panes, tabs and the window no longer touch the VTE widget directly; they use new
  `Terminal` methods (focus, cursor, character size, selection), and every VTE call now lives in
  `app/src/backend.rs`. No visible change.

### Fixed
- A pane whose remembered folder no longer exists (session, bookmark, template, deleted article
  folder) starts in the nearest existing parent folder below home, or in home, instead of failing
  with "Failed to start command" (Flatpak: "Portal call failed").
- In the Flatpak the terminal view froze at the first scroll (for example the first long output
  such as the `yay` update menu): the shell kept running and took input, but nothing was redrawn
  until the window was resized, with the VTE and the libghostty engine alike. The scrollbar is now
  always present in the scrolled window (overlay bars still show only while scrolling) instead of
  appearing on demand.

### Added
- Experimental, not wired in: `ghostty-vt-sys` crate with raw bindings to libghostty-vt 1.0.0
  (groundwork for an optional second terminal backend; not a default workspace member), plus
  the safe wrapper crate `ghostty-vt` (text, title, working directory, cursor, resize) and
  `parkett_core::pty` (PTY and child process without VTE; not used by the app yet) and
  `ghostty_vt::render` (screen snapshot for drawing: cells, colors, styles, cursor), a key
  encoder and terminal replies, and the experimental `ghostty-view` crate with a GTK4 terminal
  widget (`GhosttyView`) and a demo window (`cargo run -p ghostty-view --example demo`).

## [0.5.0] - 2026-10-25

English interface with German translation, the remaining Tilix features (tab into a new window,
scrollbar, reset, file drop, save output, monitoring, copy on select, read only, paste special,
command and SSH bookmarks, custom links), context colors graded by risk for root, SSH, containers
and other users, and the preferences in a sidebar. Needs libadwaita 1.9. Source on GitHub; package
in the author's Arch repo `linuxundich`.

### Added
- Drag a tab out of the window to open it in a new window (its programs keep running).
- Scrollbar: a thin overlay bar at the right edge, can be turned off per profile
  (*Bildlaufleiste anzeigen*); the mouse wheel scrolls either way.
- Reset the terminal, or reset and clear its scrollback (context menu › *Terminal*, shortcuts
  configurable).
- Drop files from the file manager onto a terminal to insert their quoted paths.
- Save the output (scrollback and screen) to a text file.
- Monitor activity and silence per pane, like Tilix: a notification when a pane that is not in
  view gets new output, or none for 10 s.
- English interface; German is a translation now (`po/de.po`), chosen by the system language.
  The desktop file, the metainfo and the GSettings descriptions are translated too.
- Copy on select (setting, off by default).
- Read-only terminal (context menu › *Terminal*): keys and pasting no longer reach the
  program; a lock shows in the pane.
- Copy as HTML (context menu), keeping colors and bold.
- Paste special (Ctrl+Shift+Alt+V): edit the text before pasting, convert tabs to spaces and
  Windows line endings to LF.
- Bookmarks for commands and SSH hosts besides folders, typed into the shell of a new tab, a
  new pane or the active pane; added under *Einstellungen › Lesezeichen* (*+*).
- Command line: `--split-right` and `--split-down` split the active pane of the running
  instance.
- Custom links per profile: a regular expression makes text clickable, the target is an
  address or a command with `$0`…`$9`; groups are encoded or quoted, never inserted raw.
- Double-click on a divider equalizes all sizes.
- Text options per profile: bold is bright, line and letter spacing, scroll on output and on
  keystroke.
- Search for whole words only (*W* in the search bar).
- Template for the window title (*Einstellungen › Allgemein*, default `{title}`).
- Context colors, graded by risk: root on another host (`ssh root@host`, or the remote shell's
  title starts with `root@`, e.g. after `sudo -i` on the server), containers (toolbox, distrobox,
  `podman`/`docker exec -it`, `machinectl shell`) and other users (`sudo -u postgres`, `su - www`).
- A badge with the context (`root`, `ssh bender`, `root@bender`, the container or the user) at the
  top right of the pane; it moves to the bottom while the cursor is in the top line.
- Settings *Deckender Hintergrund bei Kontextfarbe* (on: panes with a context are opaque even with a
  translucent profile) and *Rote Kopfleiste für root* (on: the header bar turns red while a root
  pane has the focus).

### Changed
- Preferences: the pages (General, Profiles, Templates, Bookmarks, Shortcuts) are in a sidebar on
  the left (AdwViewSwitcherSidebar) instead of a switcher at the top; in narrow windows the sidebar
  opens with a button. The search (Ctrl+F) lists matching settings with their page and jumps to
  them. Requires libadwaita 1.9.
- Current components instead of hand-made ones: *Delete profile* / *Delete template* are
  AdwButtonRows, the help bar of the layout mode wraps with AdwWrapBox, the OSC 8 link tooltip
  uses VTE's bound `hyperlink-hover-uri` property, spawn and feature flags come from the VTE
  bindings.
- Context colors have a fixed meaning: root red, SSH blue, containers purple, other users amber. The
  shade comes from the scheme by hue, otherwise from GNOME's palette. Before, Parkett took fixed
  palette slots, which gave SSH orange and a green root line in Papercolor (9 of 28 scheme variants
  were off).
- root is marked by a frame, tint and badge; SSH by a line, badge and a lighter tint; containers by a
  dashed line. The tint weakens text contrast by at most 12 %.
- Inactive panes are dimmed by at most 25 % and text keeps 4.5:1 (was 38 %, which brought text in
  light schemes down to about 2:1).
- The focus line stays visible next to the context marking; shared input has a hatched line, so
  it is no longer confused with an orange context line.
- The context color for SSH and root follows faster: the foreground is checked about 40 ms
  after new output and at the shell's command start and prompt (at most every 200 ms, only in
  the visible pane) instead of only once a second.
- Code comments, script messages and file names in the repository are English now (the QA
  scripts are `build-aux/qa/throughput.sh` and `measure.sh`).

## [0.4.0] - 2026-10-23

Tilix features: input to all panes of a tab, moving panes by drag and drop (also into other
tabs), automatic profile by host or folder, bookmarks, title templates; file paths as links,
template layout editor, windows down to 360 px. Source on GitHub; package in the author's Arch
repo `linuxundich`.

### Added
- Input to all panes of a tab (Ctrl+Alt+I, like Tilix's "synchronize input"): typed and pasted
  text goes to every pane of the tab; single panes can be left out. Receiving panes get an
  orange line, the tab an icon that turns the mode off when clicked.
- Move panes by drag and drop: drag a pane title onto another pane of the same tab – near an
  edge it is placed on that side, in the middle both swap.
- Automatic profile by host or folder: profiles list SSH hosts and local folders (wildcards);
  while one matches, a pane shows that profile's colors, font and opacity, then returns.
- Bookmarks for folders in the command palette (prefix `~`; Enter new tab, Ctrl+Enter new pane,
  Alt+Enter `cd` here) and the main menu, stored in `~/.config/parkett/bookmarks.toml`.
- Title templates for the short tab labels (`{n} {program} · {dir}` by default; `{path}`,
  `{host}`, `{title}`, `{profile}`), set under *Einstellungen › Allgemein*; a profile can have
  its own template.
- Drop a pane title on a tab in the tab bar to move the pane there (also between windows).
- *Einstellungen › Lesezeichen*: rename, sort, delete bookmarks and add folders.
- File paths in the output are links: Ctrl+click opens a folder in the file manager or shows a
  file selected in its folder (also `file.rs:42:7`, `~/…`, `./…`).
- Template editor: split panes, remove them and equalize the dividers.
- Windows can be as narrow as 360 px: below 600 px the split and search buttons leave the
  header bar (QA-13); the menu of the new-tab button now also offers splitting.
- Command palette: Ctrl+Enter on *Neuer Reiter mit Profil …* opens the profile in a new pane
  of the current tab instead of a new tab.
- Main menu: *Befehlspalette* (command palette), *Layout-Modus* (layout mode) and a *Vorlagen*
  (templates) submenu, so they can be found without knowing the shortcut.

### Changed
- Signal handlers of the preferences are also released when their page is destroyed, not only
  when the dialog closes; drawing functions of a pane hold the terminal weakly (L1/L2).
- The foreground process is read once per poll for context color, tab label and notification
  (D2).

### Fixed
- The template name was selected when the template editor opened, so a key press replaced it
  (as QA-16 for profiles).

## [0.3.0] - 2026-10-23

Fixes from the QA audit, tested in a Fedora VM and on Arch with GNOME 51: environment of a
second call, start commands after the prompt, `parkett -- command` on first start, high contrast,
selection in the accent color, match count, short tab labels, less CPU in the background.
Source on GitHub; package in the author's Arch repo `linuxundich`.

### Added
- A call that reaches a running Parkett (`FOO=1 parkett --tab`, `xdg-terminal-exec`, the
  Nautilus menu) passes its environment to the new shell: a Python venv, `SSH_AUTH_SOCK` or an
  own `PATH` arrive, like in GNOME Terminal and Ptyxis (QA-08). Variables of the caller's own
  terminal and launch (`TERM`, `WINDOWID`, `GIO_LAUNCHED_*`, `INVOCATION_ID` …) are left out;
  display and session (`WAYLAND_DISPLAY`, `DBUS_SESSION_BUS_ADDRESS` …) always come from
  Parkett, whose window the shell runs in.
- The search bar shows the number of matches in the whole scrollback (QA-19).
- While GNOME's high contrast is on, all panes use the color scheme *Hoher Kontrast*; can be
  turned off under *Einstellungen › Allgemein* (*Hohen Kontrast des Systems übernehmen*).
- Selected text gets a background in the GNOME accent color instead of VTE's swapped colors,
  which showed as a bright block in dark mode; it follows a change of the accent color at once.
- Short tab labels: number, running program and folder (`1 zsh · parkett`, `3 ssh bender`)
  instead of the shell title, which looked the same in every tab; the full title stays in the
  window title and the tooltip. Can be turned off (*Einstellungen › Allgemein › Kurze
  Reiter-Namen*).

### Changed
- Blinking text (SGR 5) only blinks in the focused pane, like GNOME Terminal; idle CPU in the VM
  was 7.8 % with blinking text in several panes.
- Panes in background tabs and inactive windows check their foreground process every 5 s instead
  of every second (context color, tab label), and immediately when they come into view.
- Tooltips show the current shortcut, also after changing it and in panes that are already open;
  screen readers get the name without the shortcut, the tab overview button says how many tabs
  are open.
- Opening an existing profile no longer selects its name, so a key press does not overwrite it.
- New profiles close the pane when its process ends with exit code 0 (`exit`, Ctrl+D), like GNOME
  Console, Ptyxis and Tilix. The bar „Prozess beendet“ only uses the warning icon and red tint for
  errors. Existing profiles keep their setting (*Wenn der Prozess endet*).
- Published on GitHub: README as a product page with screenshots, documentation translated to
  English (`docs/USAGE.md`, `ARCHITECTURE.md`, `PACKAGING.md`, `LICENSES.md`, design and QA
  documents), build instructions in `docs/BUILDING.md`.
- Profiles, templates and the session are written with mode 0600, regardless of the umask
  (environment variables in profiles may hold tokens).
- `build-aux/ci.sh` runs `cargo audit` when it is installed; unit tests keep the default shortcuts
  away from keys that programs in the terminal need (QA-01).
- The session is saved after dragging a divider, and no longer waits until a program stops
  changing its title.

### Fixed
- Start commands of a template are typed when the shell is ready: at the first prompt with
  shell integration, otherwise once the output is quiet – and never while the terminal waits
  for a password. Before, they were typed at once and could end up in the password prompt of
  an ssh profile (R-09).
- A link whose default application fails to start (Ctrl+click) shows a notice; before, nothing
  happened.
- Screen readers no longer read „Weitere Möglichkeiten“ (More options) as the description of the
  *Neuer Reiter* (New tab) button.
- The match count in the search reads the scrollback from the bottom and stops at 999 matches,
  so a common search term in a long scrollback no longer slows down typing.
- `parkett -- htop` (a command after `--` with no argument starting with „-“) failed with
  „Unbekannte Option“ when Parkett was not running yet: GLib's option parser removed the `--`.
  This also affected calls from `xdg-terminal-exec`. A running instance was not affected.
- *Hoher Kontrast* (High Contrast): the ANSI colors reach at least 7:1 (normal on light, bright
  on dark) or 4.5:1 against the background; on white, five colors were below 3:1 (QA-10).
- The notice about unreadable files stays until it is closed; the details show each path on its
  own line and the error in a monospace font, so the `^` of a TOML error points at the right
  place, with a *Kopieren* (Copy) button (QA-15). A palette without `[Light]`/`[Dark]` now says
  so instead of „Color0 in [Palette] fehlt“.
- Imported color schemes appear in alphabetical order right after the import, not only after a
  restart.
- `file:` links are not opened while a remote connection runs in the pane, even without a host
  name (`file:///…`); before, an OSC 8 link from an SSH session opened a local file with the same
  path.
- `GIO_LAUNCHED_DESKTOP_FILE` and `GIO_LAUNCHED_DESKTOP_FILE_PID` no longer reach the shells.
- A template with `ratio = nan` (or `inf`) gets an even split instead of breaking the saved
  session.
- Undo after a pane closed itself on exit (profile *Bereich schließen*) brings it back with the
  exit bar (*Neu starten*, *Schließen*) instead of a dead terminal without a hint.
- `parkett -e "htop -d 5"`: a single argument after `-e` is split like a shell would (as in GNOME
  Terminal); flags given a value (`--tab=x`) are refused instead of silently accepted.
- Context chip for grouped ssh options: `ssh -vp 22 host` shows „host“ instead of „22“.

## [0.2.0] - 2026-10-19

Everyday features: session, command line, Nautilus, transparency, font/cursor/bell,
notifications; fixes from the QA audit on Ubuntu 26.04. First public release, source only;
see `docs/BUILDING.md`.

### Added
- Session: windows, tabs, split layout, profiles, directories and custom titles come
  back on startup (without programs); saved continuously, closing the last tab
  ends the session; can be turned off.
- Command line: `-d/--working-directory`, `-e/-x/--` (command instead of shell), `-p/--profile`,
  `-t/--title`, `--tab`, `--help`, `--version`; key for `xdg-terminal-exec` in the
  `.desktop` file. Unknown profiles are re-read from disk first.
- Nautilus: *In Parkett öffnen* (Open in Parkett; selected folders, several = tabs) and
  *Parkett hier öffnen* (Open Parkett here) via a nautilus-python extension
  (`share/nautilus-python/extensions`).
- Command line: `-d` given several times = one tab per directory.
- Profile: font, cursor shape, blinking, bell (sound and mark tab, mark only, off).
- Transparent background: opacity per profile (30–100 %), header bar and divider stay
  opaque (the divider was semi-transparent and showed the window behind it as a bright line).
- Sixel graphics (setting, on by default); only takes effect with a VTE built with Sixel
  support – Arch and Fedora 44 currently are not, in which case the switch is greyed out.
- Notification when a command (running 10 s or longer) finishes in a pane that is not visible;
  the tab is marked, clicking shows the pane. Requires `vte.sh`.

### Changed
- Pane title (design V2 from the QA audit): still floats at the top right, but is now
  hidden and no longer covers a line. It appears while the pointer is at the top of the
  pane, and for 1.5 s after a focus change, unless the cursor is in the top line.
  While hidden it does not accept clicks.
- Maximize button in the pane title: its own, smaller icon the size of the close button
  (`view-fullscreen` filled the whole 16 px grid and looked twice as large).
- *Reiter umbenennen* (Rename tab) no longer has a default shortcut (was F2); F10 no longer
  opens the main menu. Both keys belong to the programs in the terminal again (htop, mc, nano).
- Smoke test: also runs in the Ubuntu 26.04 VM (`VM_DOM`, `VM_PORT`), checks F10 in `htop`
  and profiles with *Neu starten* (Restart), and reliably detects GLib messages in the journal.

### Fixed (QA audit 2026-10-19, `qa/2026-10-19/QA-REPORT.md`)
- A closed tab with the profile setting *Neu starten* restarted its program invisibly after
  the undo period expired (for example an ssh connection); the expired toast kept the tab
  and its scrollback in memory.
- Paste warning: a single line with a trailing line break was pasted without asking
  and executed immediately in shells without bracketed paste.
- New terminals did not pick up directories containing spaces or umlauts (the session
  stored `%20`); a directory reported by an SSH session via OSC 7 was taken as the local
  starting directory. Now decoded and only accepted from the local machine, otherwise the
  shell's directory is used.
- Startup commands containing `&&`, `<` or `>` were missing in the *Vorlage öffnen*
  (Open template) dialog; names, paths and error messages in toasts, tooltips and lists are
  no longer parsed as markup.
- After the main menu, the new menu or the tab overview, focus no longer stays in the
  header bar; typed text goes to the terminal again.
- Color scheme "One" dark: the foreground was the comment color (contrast 2.7:1), now
  `#ABB2BF`; a test checks the contrast of all schemes.
- Environment variables in the profile: values with spaces or quotes are shown quoted
  and are no longer split up when editing.
- A tab that was closed or dragged into another window queried its old window page
  (`TabView::page` without a page).

## [0.1.0] - 2026-10-19

First version: MVP (phase 4), quality assurance (phase 5) and stabilization (phase 6).
Local only; package in the own Arch repository `linuxundich` on bender.

### Phase 6
- Documentation: usage (`docs/USAGE.md`, the example profiles and templates are loaded
  by `cargo test`), architecture, packaging options, licenses; README revised.
- `build-aux/ci.sh`: formatting, Clippy, tests, Meson build and Meson tests in one run.
- `build-aux/vm/smoke.sh`: smoke test in the VM over D-Bus (splitting, tabs, closing,
  undo period expiry, no orphaned shells, log without errors).
- Development plan for 0.2–0.4 in the BACKLOG.

### Fixed (phase 6, code review)
- After *Rückgängig* (Undo) at a new position, focus and close hit the wrong pane.
- Closing a pane that was already closed closed the whole tab or the window.
- Crash on startup when there were only broken profile files or non-ASCII color values in palettes;
  unreadable files are now reported in a toast with details.
- The paste warning also detects line breaks with `\r`.
- `file:` links to other machines (OSC 8 from SSH sessions) are no longer opened.
- Subdirectories in templates must now be relative and must not contain "..".
- Layout mode: no longer stays on the old tab and no longer swallows keys
  in dialogs and the command palette.
- Automatic restart and background tabs no longer grab focus.
- Double-clicking the header bar no longer also opens the command palette.
- Alt+1…9 / Ctrl+Alt+1…9 are reported as taken when recording custom shortcuts.
- Half-typed environment variables no longer delete the saved ones.
- Changes to templates no longer recolor the terminals.

### Added
- *Rechts teilen* (Split right) and *Unten teilen* (Split down) buttons in the header bar
  (as in Tilix), with their own icons.
- Manual light/dark: style choice *System*/*Hell*/*Dunkel* (System/Light/Dark) in the main menu
  and in the preferences.
- Setting *Bereichstitel bei geteilten Reitern: Als Zeile* (Pane title in split tabs: as a row;
  a title row above each pane).
- Warning when pasting multi-line text, with preview (can be turned off).

### Fixed (phase 5, QA)
- Undo toasts queued up and kept closed processes alive for up to a minute;
  a new toast now replaces the previous one.
- The floating pane title covered the prompt in narrow panes; there it now shows only buttons.
- Screen reader names: the new button was called *Weitere Möglichkeiten* (More options),
  the search button read out its shortcut too.

### Added (steps 1–7)
- Context color per pane: panes with an SSH connection or root privileges are tinted and
  marked with a line and a chip (host name or "root"); colors come from the color scheme,
  can be turned off.
- Undo: closed panes and tabs can be brought back for 8 s; their programs keep running
  during that time.
- Command palette (Ctrl+Shift+P or click on the window title) for tabs, panes,
  actions, templates and profiles; prefixes >, @, #.
- Layout mode (Ctrl+Shift+L): numbered panes, single keys to split, swap,
  maximize, equalize and close.
- Templates: save the current tab with its split layout, profiles and running commands,
  open it in a chosen directory (startup commands can be turned off), edit in the
  preferences.
- Configurable keyboard shortcuts (*Einstellungen › Tastenkürzel*, Preferences › Keyboard
  Shortcuts), with conflict check and *Alle zurücksetzen* (Reset all); windows, terminals and
  the overview apply changes immediately.
- Search in the terminal per pane (Ctrl+Shift+F; match case, regular expression; matches
  above/below), search button in the header bar.
- Links: Ctrl+click opens addresses and OSC 8 links (only http, https, ftp, mailto, file),
  context menu *Link öffnen/kopieren* (Open/copy link), tooltip with the real target of an OSC 8 link.
- Profiles (TOML under ~/.config/parkett/profiles): color scheme, command instead of shell,
  login shell, starting directory, environment variables, behavior when the process exits.
- 14 color schemes with light and dark variants (from Ptyxis), switching live with the system style.
- Import of Ptyxis palettes and Tilix color schemes.
- Preferences dialog (Ctrl+,) with the pages *Allgemein* (General) and *Profile* (Profiles), color
  schemes as tiles with live preview; *Neuer Reiter mit Profil* (New tab with profile) in the menu
  on the new button.
- Meson build with .desktop file, metainfo, icons and GSettings schema; license text GPL-3.0.
- Settings via GSettings: remember window size, confirm on close, dimming,
  hide the tab bar, starting directory of new terminals, scrollback length.
- Arch package in the own repository `linuxundich`.

### Changed
- The interface says *Reiter* instead of *Tab* (as libadwaita does).

### Added (tabs and panes)
- Tabs with AdwTabView: tab bar (hidden when there is only one tab), tab overview with search,
  rename tab (F2), warning icon when the process exits with an error.
- Split panes: split right/down/automatically, focus and size via keyboard,
  equalize, maximize with a hint, minimum size 20×5 cells, floating title,
  focus line and dimming of inactive panes.
- Confirmation when closing a pane, tab or window while a program is still running.
- Keyboard shortcuts overview (Ctrl+?).
- 0.1.0 prototype (phase 3): window with libadwaita and VTE, asynchronous shell start,
  *Prozess beendet* (Process exited) bar with exit code, *Neu starten* and *Schließen* (Close).
- Title and working directory in the header bar from VTE termprops (`xterm.title`, `vte.cwd`).
- Terminal colors light/dark following the system, font following the system monospace font.
- Copy, paste, select all, zoom via shortcut and context menu; new window.
- `parkett-core`: split layout as an immutable tree with tests.
- .desktop file and icons under the app ID `de.linuxundich.Parkett`.
