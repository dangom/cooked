# Changelog

All notable changes to this fork of [cooked](https://github.com/vodik/cooked) are
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The fork left upstream at `dd8e9fc` (2026-09-06), which is upstream's 1.0.0. Fork
versions are numbered from there as `1.0.0+fork.N`: upstream's version, and the count
of the fork's own. They are not tagged or published; each one names the commits it
covers, newest first.

## [Unreleased]

### Added

- `tests/torture.rs`: generated hostile and nonsensical terminal output, by the
  thousand. It checks that nothing a program prints panics the emulator, at any
  size down to 1x1 with resizes and drains in between, and that where a read from
  the pty happens to end does not change the screen. Each case is a seed that can
  be replayed and shrunk.
- `cooked-checksum-reports`, off by default: answer DECRQCRA, the checksum of a
  rectangle of the screen. Conformance suites read the screen back with it.
- `make conformance ESCTEST=/path/to/esctest2` runs the esctest suite, each
  test as the child of a real session of its own, and compares the result with
  `tests/conformance/esctest-expected-failures.txt`.
- Following a file name (`C-c RET`, with `cooked-file-link` loaded) reads more of
  the ways one is written: a line range (`foo.el:10-20`), a forge's anchor
  (`foo.el#L12`), a diff's `a/` and `b/`, a name broken over two rows, and a bare
  name (`foo.el`) that is somewhere else in the project, asking which when there
  are several. `cooked-file-link-search-project` turns the last one off.
- DECRQSS (`DCS $ q`), the query for a setting: the rendition, the cursor style
  and the scrolling region are reported as the sequence that would set them,
  and a setting cooked does not have is answered as unknown instead of not at
  all.
- DECALN (`ESC # 8`), the screen alignment pattern; DECXCPR (`CSI ? 6 n`), the
  cursor report with the private marker; and DECID (`ESC Z`), answered as
  device attributes are.

### Fixed

- The input no longer sits lower while it is docked and jumps back up when the
  window is scrolled down to it again. A dock was exactly as tall as its rows,
  where the window it came from had a part of a row left over under them; it now
  leaves the same pixels under its own.
- A docked window an exact number of rows tall no longer counts one row fewer for
  as long as it is docked: the divider between the two was not counted.
- A character was lost when the one before it arrived in two reads. A two-byte
  character cut by the end of a read, followed by one ASCII character and then
  another multi-byte one, as in `é à`, took the ASCII character with it. The
  parser inherited this from `vte`.
- A C1 control (`U+0080` to `U+009F`) cut in half by a read was printed as an
  invisible character on the cell to its left instead of being read as a control.
- Origin mode was only half there. The cursor report (`CSI 6 n`) gave the
  screen row where a program expects the row counted from the top margin, VPA
  ignored the mode, setting it homed to the top of the screen instead of the
  top margin, and an addressed row could leave the scrolling region.
- Restoring a cursor that was never saved (`ESC 8`, `CSI u`) did nothing. It
  goes home with the default rendition, as after a soft reset, which empties
  the save.
- Two tests that failed for reasons of their own. `shutdown_returns_promptly`
  allowed 150 ms, which is the grace shutdown gives a child before killing it,
  and failed whenever that grace was used. The evil test for output clearing a
  selection still expected any output to clear it, and passes again now that
  its child overwrites the selected text; it had gone unseen because the evil
  tests skip when evil is not on the load path.

## [1.0.0+fork.4] - 2026-11-24

Commits `6b96d77` to `e4dc3b2`.

Public names for what other packages build on.

### Added

- Public names for what other packages build on: `cooked-host-executable`,
  `cooked-host-sessions-directory`, `cooked-host-session`,
  `cooked-runs-directory` and `cooked-popup-frame`. The private names they
  replace (`cooked-host--program`, `cooked-host--directory`,
  `cooked-host--session`, `cooked-run--directory`) remain as obsolete aliases.

### Fixed

- A saved session is restored from a buffer whose directory is gone.  The host
  program was run in the current buffer's directory, and where that had been
  removed or renamed no process started: `cooked-host-restore` and the
  `persp-mode` and `desktop` handlers then brought nothing back, and said
  nothing.  It is now run where a directory surely is; it is told every
  directory it needs.

## [1.0.0+fork.3] - 2026-11-22

Commits `be5e7da` to `6d886bb`.

Emacs edits the line a program reads (`cooked-program-line-editor`), and the fixes
that followed from using it.

### Added

- `cooked-program-line-editor`: set to `emacs` to edit a navigable program's
  input line with Emacs commands (motion, the mark and region, kill and yank,
  `M-p` history, `S-RET` for a newline). The first character typed into an
  empty line goes to the program; if the program echoes it, Emacs takes the
  line, and `RET` hands it back as one bracketed paste followed by Enter. A
  menu does not echo, so its keys stay the program's. Characters in
  `cooked-program-line-delegate-characters` (`/`, `@`, `!`) leave the line with
  the program, and `cooked-program-line-pass-keys` (Escape, Shift-Tab) reach it
  while Emacs keeps the line. The keys in `cooked-program-line-hand-over-keys`
  (`C-v`, an agent's paste of a picture) pressed in the line hand the program
  what was typed and then the key, and the line is the program's until sent;
  with point off the line they keep their Emacs meaning. What the program
  draws after its cursor (its own cursor, a suggestion) is hidden while Emacs
  owns the line, every line command stops at the line's edges, and the
  program's rows below it are read-only.
  Shells and remote logins such as `ssh` are never taken, marked or not
  (`cooked-program-line-shells`); a shell's line is `cooked-shell-line-editor`'s. Off by default.
- `cooked-drain-functions`, run once each drain is applied, for packages that
  wait on the child's answer to something they sent.
- A failed redisplay names the functions the error came out of, and
  `cooked-show-last-failure` shows its backtrace (Emacs 30 and later).

### Changed

- The pixel measurement that decides docking is made only after a command that
  scrolled a terminal's window, rather than after every command in every buffer
  for every visible terminal.
- A soft-wrapped line no longer has a continuation arrow in the fringe. A
  truncated row keeps its truncation arrow.
- `C-e` and `C-k` at a prompt stop at the end of the line being typed when the
  row goes on past it (a right-hand prompt, or what a program drew after its
  cursor). A second `C-e` goes on to the end of the row, as a second `C-a`
  goes to column 0. `C-k` at the end of the line no longer joins the screen
  row below it.

### Fixed

- A long line typed to a program with `cooked-program-line-editor` at `emacs`
  pushed the rows under it, the rest of the program's input box and its status
  line, out of the bottom of the window as it wrapped, until the program next
  drew something. The line now grows upwards: the last row stays on the
  window's last line and the output above moves up, as it already did in a
  dock.
- Point jumping to the row under a program's line, and staying there, after a
  command that kills a word and then tidies the spaces around point. The
  second edit reached the blank the program draws after the line and was
  refused, and point was put back where it had been before the first, which
  in the shortened line was a place further down the screen. A refused command
  now has point put back only if it changed nothing; otherwise point stays in
  the line and nothing is reported.
- `M-\`, `M-SPC`, `M-u`, `M-l`, `M-c`, `C-t`, `C-x C-o`, `C-M-k` and other
  commands that do not ask about fields were refused at the end of the line
  being typed, for the program's text after it. Those in
  `cooked-confined-commands` now run with the buffer narrowed to the line, as
  `C-k` already did; a command of your own can be added by name. `C-d` at the
  end of a line that is not empty says "End of buffer".
- Escape did not reach a program while its output was being read, with point
  off its input: it was Emacs' Meta prefix there. A program showing something
  with no line to type into, such as a login screen or a picker, could not be
  backed out of. Escape is now sent from wherever point is, and point stays.
  Under evil it remains evil's outside emacs state.
- "Text is read-only" when typing or killing words quickly in a program's line
  that Emacs edits. The character after a line just taken still carried the
  stickiness of the program's text, and refused whatever was typed before it
  until the program redrew. Everything on the live screen but the pending input
  is now read-only at all times, kept so by `cooked--protect` wherever the input
  region is made or cleared, rather than for the length of a command.
- "Text is read-only" from `C-k` in a program's line that Emacs edits, after
  `C-n` off the line and `C-p` back. In a window the motion came to rest at the
  end of the row, past what the program draws after its cursor, which is hidden
  and so drawn where the end of the line is. After every command point is now
  in the line or off its rows, never beside it on one of them: not in that
  hidden text, and not in the prompt.
- A question an agent put up while a line was half typed could not be answered:
  the line was drawn inside the question and every key stayed Emacs'. The line
  now steps aside, off the screen and kept, until the program is back at its
  prompt (`cooked-program-line-away-delay`).
- `C-p` and `C-n` in a program's menu moved point instead of the menu, and left
  the buffer reading its output so that the arrows and `RET` no longer reached
  the program either. They go to a program that is asking
  (`cooked-navigation-yield-keys`).
- A selection in a running program's buffer only flashed. A region drawn in the
  line being typed was dropped the next time the program drew anything, and one
  drawn in rows the program redraws -- an agent's last reply, redrawn with each
  frame of its status -- was dropped even when the text had not changed. The
  mark is now carried across a redraw as point is, in the input and on the
  screen, and a selection is dropped only when its text was rewritten.
- `C-SPC` at a running program's empty line was sent to the program, which did
  nothing with it, and the line was then left the program's to edit. It sets
  the mark, as `C-p` there moves up (`cooked-navigation-keys`), and with a
  region active `C-p` and `C-n` extend it even where the program is taken to be
  asking -- which a program whose prompt has nothing before the cursor is,
  until a line has been typed to it.
- A question a program opened with, before any line had been typed to it, did
  not get `C-p` and `C-n`: an agent asking whether to trust the folder it was
  started in. Where the program reads was not yet known, the keys moved point,
  and after that the arrows and `RET` did not reach it either. Until a line has
  been taken, a cursor with no prompt before it on its row now says the program
  is asking.
- Switching to a terminal's window, or clicking into it from another, could put
  it in the reading state on its own when the screen had changed since a command
  was last run there, so `RET` and the arrows did not reach the program.
- A kill or deletion refused in the program's output moved point: `C-k` went to
  the end of the line before being told the text was read-only. Point stays.
- A character typed after recalling or pasting into a program's own line was
  taken as a new Emacs line of one character. A line the program filled in
  stays the program's until it is sent or cleared.
- A terminal's window scrolled up with the wheel while another window was
  selected was pulled back to the bottom by the next output, unless it had been
  docked: under a program printing steadily, a window too short to dock could
  not be scrolled up at all. Whether a window follows is now recorded per window
  when a command scrolls it, not inferred from where its point is.
- Scrolling such a window down past the bottom jittered for as long as the wheel
  turned, each notch undone by the next redraw. The overshoot is undone after the
  command, as it already was for the selected window.
- A window being read moved by the height of the minibuffer or a pop-up when it
  was made shorter, and did not move back. It keeps the text it starts with.
- Selecting a window that had been scrolled up while it was not selected took it
  back to the bottom at the next output. It is taken up as reading.
- Killing words back past the start of a shell prompt Emacs edits signalled
  "Text is read-only". The line's edges stop every command at any prompt Emacs
  owns, not only at a program's line.
- `make compile` failed on two free-variable warnings.
- With `cooked-program-line-editor` set to `emacs`, keys typed straight after `RET`,
  before the program had taken the line, were sent ahead of its Enter and
  submitted as the end of the message. They are held, and start the next line.
- Output arriving while a line was edited mid-way moved point to the end of the
  line; it stays where it was.
- A drain failing with "Invalid search bound" while fitting wide glyphs to their
  cells, when point was left on a row above the one just written.
- A screenful of output kept twice in the scrollback when a row of block
  glyphs, such as a program's logo, arrived while another buffer's window was
  selected.

## [1.0.0+fork.2] - 2026-11-15

Commits `0ed4895` to `6c3e78b`.

Cheap output floods, and runs and pop-ups for what a hosted program does out of sight.

### Added

- A hosted program is told its session's name in `COOKED_HOST_SESSION` and
  where the host program is in `COOKED_HOST`, and `cooked-host-attach-hook`
  runs in a buffer attached to a session.
- Runs: `cooked-host run -- COMMAND` runs a command of a program in a hosted
  session unchanged and also keeps what it prints, as it comes, under the
  session's name. `cooked-run` follows one from Emacs in a buffer that grows
  with it (`cooked-run-latest`, `cooked-run-select`, `cooked-runs`,
  `cooked-run-buffer`).
- `cooked-popup`: a look at a buffer or a file in a child frame over the current
  one, without touching the windows underneath. `cooked-popup-file` shows a file
  read-only in its own major mode, without running mode hooks or reading local
  variables; `cooked-popup-open-file` does so for file names in a terminal's
  output, as a `cooked-file-open-function`. `cooked-popup-buffer` shows a
  package's own buffer, with `cooked-popup-mode` for its keys (`q` close, `l`
  back, `v` open in a window). The frame is one size whatever it shows, so
  stepping between buffers neither moves nor resizes it (`cooked-popup-top`,
  `cooked-popup-bottom`).

### Changed

- Output floods are several times faster. Scrollback that `cooked-scrollback-lines`
  would trim the moment it arrived is dropped in the native core instead of being sent
  to Emacs, and the child is no longer held back for scrollback while a cap is set.
  The styling of a long batch of scrollback is applied when it is displayed rather
  than when it arrives. 100,000 coloured lines took 1.8 s of Emacs time; they now
  take under 0.2 s.
- Rust 1.100 or later is required.
- A first build of the native core in a fresh install deletes cargo's build tree
  once the library is installed; a checkout that already has one keeps it.

### Fixed

- The checkout not being found, and so the native module, terminfo and shell
  integration not being found, when cooked is installed by straight or elpaca and
  loaded compiled.
- A hosted session started from a buffer with an environment of its own, as
  envrc gives one in a direnv project, getting Emacs's global environment
  instead: without the project's variables or the terminal's own settings.
- The keymap not being refreshed, and an error logged, when a cooked buffer was
  selected in another frame: the selection hook took the window it is handed
  for a frame.

## [1.0.0+fork.1] - 2026-11-15

Commits `a5f4702` to `077d8c4`.

The port from upstream: hardening against hostile output, programs other than a shell
as the terminal's child, sessions that outlive Emacs, reading a running program's
output as Emacs text, docks and annotations.

### Added

- `cooked-exec` runs a program other than a shell, such as tmux, as the
  terminal's child. `cooked-keymap-exceptions` keeps keys such as `C-x`, `M-x`
  and `M-:` with Emacs. Graphical control chords, Shift-Tab and yank are
  forwarded, and the tty character is sent for job control.
- `cooked-host`: sessions that outlive Emacs. Each session can run under a small
  host program of its own, which keeps the recent output and replays it on
  attach, so scrollback, prompt marks, links and images come back. Commands
  `cooked-host-shell`, `cooked-host-exec`, `cooked-host-attach`,
  `cooked-host-detach`, `cooked-host-kill` and `cooked-host-restore`; hosted
  buffers are restored by `desktop-save-mode` and `persp-mode`. The binary also
  works from scripts (`new`, `list`, `capture`, `send`, `kill`) and is built by
  `make host`.
- Navigation of a running program's output as Emacs text (`cooked-navigate`).
  A program that reads every key but prints onto the main screen, such as an
  agent's chat or a REPL, can be read with motion, isearch, the region and
  `M-w` while it keeps running. It applies from terminal state alone and turns
  off when the program takes the alternate screen or the mouse. See
  `cooked-navigation-keys` and `cooked-navigable-programs`.
- Shell-prompt keys at a navigable program's input: `C-p`/`C-n` move, `M-p`/`M-n`
  recall the program's history, `C-s`/`C-r` start isearch over the output, and
  `C-y` pastes the kill ring. The program's own bindings stay reachable with
  `C-c C-q`.
- A dock for a program's input (`cooked-dock`). Scrolling a navigable
  program's window away from the bottom splits its live rows into a window
  underneath, so a reply can be typed while the history is read. Scrolling back
  down, moving onto the live rows or submitting with `RET` joins them again.
  See `cooked-dock`, `cooked-dock-context-rows` and `cooked-dock-max-fraction`.
- `cooked-close` (`C-c C-k`) hangs up on the program, ends the session and
  closes the buffer; `cooked-close-grace` sets how long it waits.
- `cooked-annotate`: packages can attach clickable notes to stretches of
  output, marked in the fringe. `cooked-annotation-next` and
  `cooked-annotation-previous` step between them.
- Seams for other packages: `cooked-prompt-positions-functions` adds stops for
  `C-c C-p`/`C-c C-n`, `cooked-paste-string` pastes text at the program's
  input, and the buffer-local `cooked-file-open-function` decides how files
  named in the output are opened.
- Dropping files onto a cooked buffer types their shell-quoted paths at the
  input, as a terminal does (`cooked-dnd-insert-file-names`).
- `cooked-shell-line-editor`: set to `shell` to leave every command line with
  the shell's own line editor, so zsh plugins such as autosuggestions, syntax
  highlighting and fzf widgets work.
- `cooked-copy-unwrap`: copied text has a program's own hard wrapping and
  continuation indents removed, leaving tables, box drawing and code alone.
- Program variables in the mode line: a program can name things about itself,
  such as the model an agent is running, with iTerm2's `SetUserVar` escape
  (`OSC 1337`). The names in `cooked-mode-line-user-vars` are shown while the
  program that set them is in the foreground.
- `cooked-defer-resize-on-main-screen` (on by default): while a program owns
  the keyboard on the main screen, a shrink in height is held back so an inline
  renderer does not leave copies of its frame in the scrollback.
- `cooked-resize-settle-delay` (0.5 s): a new width is passed to the program
  only once it has held, so a split made and undone never reaches it.
- `cooked-mode-line-strip-title-symbols` and `cooked-mode-line-states` keep
  the mode line quiet.

### Changed

- `cooked-kill-buffer-on-exit` defaults to `on-success`: a clean exit closes the
  buffer, while a failure keeps its output on screen.
- The mode line shows the keyboard-state word only for `alt` and `secret`;
  set `cooked-mode-line-states` to `t` for all of them. Symbols a program puts
  in front of its title, such as a spinner, are no longer shown.
- Program names come from `argv[0]` rather than the kernel's process name.
- Writes to the child never block Emacs.
- Box-drawing runs are drawn as one image per run rather than one per cell,
  and fallback-font glyphs are fitted to their cell so rows keep their height.
- Opening the minibuffer no longer resizes the terminal.
- The shipped terminfo database advertises extended keys, bracketed paste,
  focus events and hyperlinks, is readable by macOS's system ncurses, and is
  rebuilt locally when it is not usable.
- A no-break space is drawn as a plain space rather than with Emacs'
  `nobreak-space` underline.

### Fixed

- Truecolor sequences swallowing the parameter after them.
- DECSC/DECRC not saving and restoring the pen.
- RIS leaving the alternate screen up.
- Mouse tracking modes not being mutually exclusive, and the mouse column on
  the blank tail of a row.
- Cursor placement after wide characters.
- Reverse video on default colours being invisible.
- OSC 7 clobbering match data.
- SIGPIPE killing batch Emacs on macOS.
- Shell integration on bash older than 4.4.
- zsh coming up without its history under macOS's system zshrc, and global
  aliases breaking the integration scripts.
- `M->` and `C-l` at a multi-row prompt.
- A history widget such as fzf's `C-r` leaving the recalled command on screen
  as read-only prompt text.
- The window jumping to recentre the prompt when another package changed
  `scroll-margin` or `scroll-conservatively` in cooked buffers.
- Rows at the bottom of the window being cut off under `line-spacing`, and
  jitter when scrolling past the bottom while following output.
- Docks and following windows losing their bottom row after a window popped
  up beside them and went away again.
- Clicks and drags doing nothing while a program owns the keyboard, and a
  selection vanishing whenever a program redrew an unrelated row.
- The user's own header line being blanked when sticky scroll is off.
- Emacs aborting on macOS when a file was dragged over a cooked buffer.
- Scrolling other buffers hitching beside a terminal window scrolled up into a
  long history.

### Security

- Control characters are stripped from pasted text.
- OSC 8 links are restricted to `http`, `https`, `mailto` and local files.
- OSC 52 clipboard writes are off by default.
- Completion announcements require a numeric nonce, and completed file names
  are quoted.
- Image placements, sixel painting and combining marks are bounded, so a few
  kilobytes of output cannot exhaust memory.
- Text a program sends for display, in notifications and in the mode line, has
  control and bidirectional-override characters removed.
- Only an `OSC 1337` inline image may exceed the OSC payload limit.

[Unreleased]: https://github.com/dangom/cooked/compare/e4dc3b2...HEAD
[1.0.0+fork.4]: https://github.com/dangom/cooked/compare/6d886bb...e4dc3b2
[1.0.0+fork.3]: https://github.com/dangom/cooked/compare/6c3e78b...6d886bb
[1.0.0+fork.2]: https://github.com/dangom/cooked/compare/077d8c4...6c3e78b
[1.0.0+fork.1]: https://github.com/dangom/cooked/compare/dd8e9fc...077d8c4
