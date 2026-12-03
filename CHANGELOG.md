<a name="unreleased"></a>
## [Unreleased]


<a name="v1.4.5"></a>
## [v1.4.5] - 2026-12-03
### Bug Fixes
- **macos:** launch the kitty app binary wherever LaunchServices finds it


<a name="v1.4.4"></a>
## [v1.4.4] - 2026-11-20
### Bug Fixes
- **macos:** re-read windows whose app times out on AX reads


<a name="v1.4.3"></a>
## [v1.4.3] - 2026-11-19

<a name="v1.4.2"></a>
## [v1.4.2] - 2026-11-19
### Bug Fixes
- **macos:** place windows reported created after their focus
- **macos:** wait for the launched app to take the focus

### Features
- **windows:** kill every window matching the query with alt-K


<a name="v1.4.1"></a>
## [v1.4.1] - 2026-11-01
### Bug Fixes
- **macos:** recenter the windows switcher every time it is shown

### CI/CD
- move the macOS jobs to macos-15


<a name="v1.4.0"></a>
## [v1.4.0] - 2026-10-31
### Features
- **password:** default to gopass and list every mount


<a name="v1.3.6"></a>
## [v1.3.6] - 2026-10-30
### Bug Fixes
- **macos:** dismiss and click notifications listed before the last one


<a name="v1.3.5"></a>
## [v1.3.5] - 2026-10-29
### Bug Fixes
- **all:** focus-toggle jumps to the most recent matching window


<a name="v1.3.4"></a>
## [v1.3.4] - 2026-10-29
### Bug Fixes
- **macos:** search every kitty tab in scrollbacks, query the right kitty socket


<a name="v1.3.3"></a>
## [v1.3.3] - 2026-10-26
### Bug Fixes
- **macos:** let a new popup keep the focus right after closing one
- **macos:** open html mails with open and a real .html tempfile


<a name="v1.3.2"></a>
## [v1.3.2] - 2026-10-26
### Bug Fixes
- **macos:** give the focus back to the popup's origin, run popups in their own kitty


<a name="v1.3.1"></a>
## [v1.3.1] - 2026-10-26
### Bug Fixes
- **macos:** give the focus back when a popup closes without a pick

### Features
- **all:** ? toggles the keybinding cheatsheet in every fzf window
- **macos:** esc closes the dfzf popups, any key quits the clock


<a name="v1.3.0"></a>
## [v1.3.0] - 2026-10-26
### Bug Fixes
- **macos:** focus the previous window when esc hides the switcher
- **tools:** refresh tty-clock every 100ms so q quits instantly

### Features
- **notifs:** alt-K dismisses every notification matching the query


<a name="v1.2.1"></a>
## [v1.2.1] - 2026-10-25
### Features
- **all:** draw fzf with a border, overridable through DFZF_FZF_OPTS


<a name="v1.2.0"></a>
## [v1.2.0] - 2026-10-24
### Bug Fixes
- **macos:** drop NO_COLOR and TERM from the commands the spoon runs
- **macos:** replace sleep infinity with tail -f /dev/null

### Features
- **macos:** add a persistent windows switcher

### Performance Improvements
- **macos:** read the tree and focus in one request from dfzf-windows
- **macos:** run focus toggles natively in a single request
- **windows:** format the list in a single jq pass


<a name="v1.1.2"></a>
## [v1.1.2] - 2026-10-24
### Bug Fixes
- **exit,hub:** handle uppercase option keys on enter
- **git:** use the foreground process cwd of the kitty window

### Maintenance
- **mise:** pin python 3.12 for pre-commit hooks


<a name="v1.1.1"></a>
## [v1.1.1] - 2026-10-23
### Bug Fixes
- **focus-toggle:** go back to the last window when the origin is lost
- **focus-toggle:** remember the origin when creating the target
- **macos:** keep the focus where a closing popup sent it
- **macos:** detach the commands the spoon starts
- **macos:** maximize the windows an app opens at launch
- **macos:** keep a single popup without relying on focus

### Code Refactoring
- **macos:** cut the requests of a focus toggle
- **macos:** spawn fewer processes on the tree path

### Maintenance
- **pre-commit:** run the mise-pinned shellcheck instead of docker

### Performance Improvements
- **macos:** cut the processes of a focus toggle
- **macos:** spawn fewer processes when a popup opens


<a name="v1.1.0"></a>
## [v1.1.0] - 2026-10-22
### CI/CD
- **darwin:** dry-run the darwin packaging on workflow_dispatch

### Features
- **macos:** serve dfzf from a native Hammerspoon module
- **mail:** detach compose terminals without setsid The reply, reply-all, forward and write bindings spawn the compose terminal with `setsid -f` so it survives the popup closing on +abort. setsid comes from util-linux, which macOS does not ship, so these bindings failed there.
- **notifs:** browse Notification Center on macOS through notif macOS has no mako: dfzf-notifs now delegates to dfzf-notifs-macos, which lists Notification Center with the notif CLI (Accessibility API). enter clicks the pick (runs its action), ctrl-k dismisses it; ctrl-h reports that macOS keeps no history.
- **password:** copy the current otp code with ctrl-o


<a name="v1.0.0"></a>
## [v1.0.0] - 2026-10-17
### Bug Fixes
- **ci:** drop pipx and bump2version from the global mise tools

### Code Refactoring
- replace sed -z with perl -0777 for BSD sed portability

### Features
- **ci:** publish a darwin archive with the macOS scripts and spoon
- **git:** support the lazygit scratchpad on macOS
- **launcher:** open .app bundles on macOS
- **macos:** add hammerspoon backend and a test suite
- **windows:** list kittyx companion shells with --kitty-companions


<a name="v0.19.3"></a>
## [v0.19.3] - 2026-09-28
### Bug Fixes
- **mail:** save a copy of sent messages to Sent

### Features
- **git:** resolve repo from kitty cwd and add lazygit_args option


<a name="v0.19.2"></a>
## [v0.19.2] - 2026-07-30
### Bug Fixes
- **mail:** send replies instead of dropping them in mml's menu


<a name="v0.19.1"></a>
## [v0.19.1] - 2026-07-28
### Features
- **mail:** add alt-a attachment filter, surface search errors


<a name="v0.19.0"></a>
## [v0.19.0] - 2026-07-28
### Bug Fixes
- **ci:** block build and release on a failing pre-commit job
- **mail:** filter preview headers through mml read

### Features
- **mail:** port dfzf-mail to himalaya v2 + mml


<a name="v0.18.4"></a>
## [v0.18.4] - 2026-07-28
### Bug Fixes
- **ci:** resolve shellcheck warnings in dfzf-launcher and dfzf-scrollbacks


<a name="v0.18.3"></a>
## [v0.18.3] - 2026-07-28
### Bug Fixes
- **dfzf-windows:** pipe tree via stdin to avoid argv size limit


<a name="v0.18.2"></a>
## [v0.18.2] - 2026-07-13
### Features
- **dfzf-windows:** add --show-hidden flag for session-local hidden windows


<a name="v0.18.1"></a>
## [v0.18.1] - 2026-06-23
### Features
- **dfzf-mail:** add ctrl-f forward, move folder switch to ctrl-l


<a name="v0.18.0"></a>
## [v0.18.0] - 2026-06-22
### Features
- **dfzf:** add ? cheatsheet toggle across tools via dfzf-help


<a name="v0.17.4"></a>
## [v0.17.4] - 2026-06-22
### Features
- **dfzf-mail:** add ? to toggle a keybinding cheatsheet


<a name="v0.17.3"></a>
## [v0.17.3] - 2026-06-22
### Bug Fixes
- **dfzf-mail:** make ctrl-o actually move the mail


<a name="v0.17.2"></a>
## [v0.17.2] - 2026-06-22
### Features
- **dfzf-mail:** add ctrl-o to move a mail to another folder


<a name="v0.17.1"></a>
## [v0.17.1] - 2026-06-22
### Bug Fixes
- **dfzf-mail:** persist search query when accepting on empty fzf list


<a name="v0.17.0"></a>
## [v0.17.0] - 2026-06-22
### Features
- **dfzf-mail:** add ctrl-s server-side search via himalaya query


<a name="v0.16.3"></a>
## [v0.16.3] - 2026-06-22
### Code Refactoring
- **dfzf-mail:** rebind compose from ctrl-n to ctrl-w


<a name="v0.16.2"></a>
## [v0.16.2] - 2026-06-22
### Features
- **dfzf-mail:** show 📎 marker for mails with attachments


<a name="v0.16.1"></a>
## [v0.16.1] - 2026-06-22
### Features
- **dfzf-mail:** add ctrl-n to compose a new mail


<a name="v0.16.0"></a>
## [v0.16.0] - 2026-06-22
### Features
- **dfzf-mail:** add ctrl-d to download attachments to himalaya downloads-dir


<a name="v0.15.2"></a>
## [v0.15.2] - 2026-06-14

<a name="v0.15.1"></a>
## [v0.15.1] - 2026-06-11
### Features
- **dfzf-windows:** add --no-first-item to skip recency preselection
- **dfzf-windows:** hide dfzf-term from mod+tab window list


<a name="v0.15.0"></a>
## [v0.15.0] - 2026-06-04
### Bug Fixes
- **clipboard:** use explicit tab to avoid index mismatch
- **exit:** allow override default config
- **mail:** paginate envelope history with </>
- **mail:** pass current folder to preview/delete/export
- **mail:** export each message to a unique tmpdir on ctrl-j
- **mail:** hide himalaya warnings
- **notifs:** adapt to mako 1.11 JSON output
- **password:** use copyq for both x11 and wayland

### Code Refactoring
- unify terminal config on $DFZF_TERM, drop dfzf-term-exec

### Features
- **clipboard:** y key to pick an entry in the history
- **focus:** add dfzf-focus-toggle to bounce back to the origin window
- **mail:** make reply terminal-agnostic
- **mail:** reply to message via ctrl-r / ctrl-alt-r
- **mail:** switch folder and paginate history
- **password:** support other password cli tools, eg: gopass ([#11](https://github.com/parisni/dfzf/issues/11))
- **windows:** args to pre-filter by app ([#10](https://github.com/parisni/dfzf/issues/10))

### Maintenance
- migrate release automation from makefile to mise tasks
- replace requirements.txt with mise for pre-commit and bump2version


<a name="v0.14.0"></a>
## [v0.14.0] - 2025-07-17
### Features
- **dfzf-git:** implement smart git integration with lazygit toggle


<a name="v0.13.3"></a>
## [v0.13.3] - 2025-07-11
### Bug Fixes
- **windows:** keep state for show hidden windows


<a name="v0.13.2"></a>
## [v0.13.2] - 2025-07-10
### Features
- **windows:** add hidden windows toggle with ctrl-h


<a name="v0.13.1"></a>
## [v0.13.1] - 2025-07-06
### CI/CD
- fix rust build


<a name="v0.13.0"></a>
## [v0.13.0] - 2025-07-06
### Features
- **clipboard:** use copyq to support i3 ([#9](https://github.com/parisni/dfzf/issues/9))


<a name="v0.12.0"></a>
## [v0.12.0] - 2025-06-29
### Bug Fixes
- **launcher:** make sure anchor term started on slow system

### Features
- provide dfzf-workspace-representation, useful for devs
- **term:** keep compagnion containers at 2 windows by moving the accidental added away ([#8](https://github.com/parisni/dfzf/issues/8))


<a name="v0.11.4"></a>
## [v0.11.4] - 2025-06-29
### Maintenance
- **all:** make dfzf-exec calls quiet


<a name="v0.11.3"></a>
## [v0.11.3] - 2025-06-29
### Bug Fixes
- **term:** make toggle more robust

### Code Refactoring
- **term:** simplify logic

### Maintenance
- **windows:** rm terminal preview now used dfzf-scrollback


<a name="v0.11.2"></a>
## [v0.11.2] - 2025-06-29
### Bug Fixes
- **focus:** succeed when there is no windows

### Documentation
- fix typo


<a name="v0.11.1"></a>
## [v0.11.1] - 2025-06-28
### Bug Fixes
- **focus:** i3 compat ([#5](https://github.com/parisni/dfzf/issues/5))


<a name="v0.11.0"></a>
## [v0.11.0] - 2025-06-28
### Bug Fixes
- **launcher:** make sure run cmds in a tabbed layout
- **term:** improve i3 compatibility for term toggle ([#4](https://github.com/parisni/dfzf/issues/4))
- **windows:** handle case when there is no windows

### Features
- **windows:** resize popup as percentage of screen size

### Maintenance
- **term:** simplify code by reusing dfzf-resize


<a name="v0.10.5"></a>
## [v0.10.5] - 2025-06-27
### Bug Fixes
- **term:** resize scratchpad term on i3
- **term:** i3 support for scratchpad


<a name="v0.10.4"></a>
## [v0.10.4] - 2025-06-27
### Bug Fixes
- **scrollback:** drop empty lines
- **term:** pass whole terminal command

### Documentation
- **hub:** example of user custom cmds
- **term:** improve

### Features
- **scrollback:** make preview list terminal command


<a name="v0.10.3"></a>
## [v0.10.3] - 2025-06-24
### Maintenance
- **term:** support more than 2 windows in the term container


<a name="v0.10.2"></a>
## [v0.10.2] - 2025-06-23
### Documentation
- update with new features

### Features
- **launcher:** allow commands, and create the window at root container
- **term:** global scratchpad term


<a name="v0.10.1"></a>
## [v0.10.1] - 2025-06-23
### Bug Fixes
- **lanncher:** rollback focus first window since it prevent app to start


<a name="v0.10.0"></a>
## [v0.10.0] - 2025-06-22
### Features
- **term:** toggle a companion terminal on any window ([#3](https://github.com/parisni/dfzf/issues/3))


<a name="v0.9.5"></a>
## [v0.9.5] - 2025-06-22
### Bug Fixes
- i3 broken due to undefined var


<a name="v0.9.4"></a>
## [v0.9.4] - 2025-06-20
### Bug Fixes
- **password:** copy first line only


<a name="v0.9.3"></a>
## [v0.9.3] - 2025-06-13
### Bug Fixes
- **password:** clip cmd configurable be more robust


<a name="v0.9.2"></a>
## [v0.9.2] - 2025-06-09
### Features
- **windows:** turn prompt to category color and rm orange color


<a name="v0.9.1"></a>
## [v0.9.1] - 2025-06-06
### Bug Fixes
- **password:** don't kill popup after copy

### Documentation
- **windows:** color tagging system


<a name="v0.9.0"></a>
## [v0.9.0] - 2025-06-04
### Bug Fixes
- **windows:** better extract title to be merged with kitty title

### Features
- **windows:** keep category colors across invocation and in focus windows
- **windows:** support multiple color category per window


<a name="v0.8.4"></a>
## [v0.8.4] - 2025-06-01
### Features
- **windows:** kitty preview to only list prompt commands


<a name="v0.8.3"></a>
## [v0.8.3] - 2025-05-30
### Bug Fixes
- **tasks:** regression when fzf abort, tasks should continue

### Maintenance
- shellcheck
- pre-commit fmt


<a name="v0.8.2"></a>
## [v0.8.2] - 2025-05-29
### Bug Fixes
- **windows:** tiling robustness


<a name="v0.8.1"></a>
## [v0.8.1] - 2025-05-29
### Bug Fixes
- **windows:** auto-tile support on i3


<a name="v0.8.0"></a>
## [v0.8.0] - 2025-05-29
### Features
- **windows:** multi-select to toggle tilling windows


<a name="v0.7.1"></a>
## [v0.7.1] - 2025-05-29
### Bug Fixes
- **scrollbacks:** regression on scroll to accepted row in terminal

### Documentation
- **termial:** add comparison criteria


<a name="v0.7.0"></a>
## [v0.7.0] - 2025-05-28
### Bug Fixes
- **scrollbacks:** improve preview title
- **scrollbacks:** drop empty rows from terminal content
- **windows:** preview improvement for alacritty/foot

### Documentation
- improve sway/i3 config for kitty
- **terminal:** support table

### Features
- **exit:** allow press enter to chose action
- **windows:** auto disable floating on focused window


<a name="v0.6.4"></a>
## [v0.6.4] - 2025-05-28
### Bug Fixes
- **exec:** consider i3 if I3SOCK is set

### Documentation
- **kitty:** use singleton groups and start dfzf hidden


<a name="v0.6.3"></a>
## [v0.6.3] - 2025-05-28
### Bug Fixes
- **hub:** press enter to launch the tool
- **scrollbacks:** regression on kitty access to socket
- **windows:** fix kitty terminal preview regression
- **windows:** allow empty glyph


<a name="v0.6.2"></a>
## [v0.6.2] - 2025-05-27
### Bug Fixes
- **all:** force usage of bash in zsh
- **exec:** better identify sway/i3
- **scrollbacks:** enable hscroll

### Documentation
- remove floating windows popup not supported by i3
- **scrolback:** add screenshot
- **windows:** nerdfont (optional)requirement

### Features
- **all:** make escape key kill any dfzf-popup in kitty
- **tools:** add fastfetch


<a name="v0.6.1"></a>
## [v0.6.1] - 2025-05-25
### Bug Fixes
- make selector popup search disabled
- **notifs:** clean history flag

### Features
- **tools:** add fastfetch


<a name="v0.6.0"></a>
## [v0.6.0] - 2025-05-24
### Documentation
- **all:** add new features and complete table

### Features
- **hub:** central launcher for all dfzf tools
- **scrollbacks:** fzf all terminal content + focus window/scroll to it
- **tools:** wifi and bluetooth tui

### Maintenance
- **exit:** add default values


<a name="v0.5.0"></a>
## [v0.5.0] - 2025-05-22
### Bug Fixes
- **tasks:** avoid empty collection

### Features
- **clipboard:** add support for both batcat and bat ([#1](https://github.com/parisni/dfzf/issues/1))
- **tasks:** let choose the task collection
- **tools:** add clock, top and calendar popup

### Maintenance
- **all:** force uniform FZF_DEFAULT_OPTS


<a name="v0.4.0"></a>
## [v0.4.0] - 2025-05-19
### Documentation
- **all:** improve
- **tasks:** init tasks commands

### Features
- **tasks:** add color to priority
- **tasks:** dfzf-tasks to manage tasks with todoman
- **windows:** colorize only glyph and class


<a name="v0.3.1"></a>
## [v0.3.1] - 2025-05-15
### Bug Fixes
- **windows:** kitty terminal preview regression due to color
- **windows:** mark urgent regression


<a name="v0.3.0"></a>
## [v0.3.0] - 2025-05-15
### Bug Fixes
- **all:** silent killing other popups output
- **windows:** k to not kill the windows

### Documentation
- **windows:** add color to windows, and filter based on color
- **windows:** disable floating windows in sway/i3 config

### Features
- **windows:** group and filter windows by color: red, blue, green, orange
- **windows:** also list floating windows


<a name="v0.2.3"></a>
## [v0.2.3] - 2025-05-14
### Bug Fixes
- **windows:** regression on windows-load


<a name="v0.2.2"></a>
## [v0.2.2] - 2025-05-14
### Bug Fixes
- **all:** make fzf bind call execution silent
- **windows:** make first invocation call tree once


<a name="v0.2.1"></a>
## [v0.2.1] - 2025-05-13
### Bug Fixes
- **all:** unset FZF_DEFAULT_OPTS not to break dfzf
- **all:** keep one dfzf-popup open more efficiently


<a name="v0.2.0"></a>
## [v0.2.0] - 2025-05-12
### Bug Fixes
- **windows:** drop arbitrary sleep time in favor of sync calls

### Features
- **notifs:** toggle history
- **windows:** reload windows


<a name="v0.1.0"></a>
## v0.1.0 - 2025-05-08
### Bug Fixes
- window title lpad
- exit to not stop the term otw swaylock daemon stuck
- binary names, typos
- term kitty preview exact match window title
- support xwayland when windows list w/ null app_id
- vim glyph
- handle case when the window in created no focused
- rename marks
- better support for i3
- i3 missing app_id
- broken link
- jump on first item after any query change
- better extract window id
- improve windows terminal preview
- add border to preview
- cycle logic between windows
- clipboard cat
- lpad w/ space to align titles
- **password:** copy pass to configured clipboard
- **window:** i3 to focus on popup while preview
- **windows:** use blue of sway

### CI/CD
- introduce gha

### Documentation
- add depts
- add windows tips/features
- debian install
- fix term
- allow to use any terminal
- multi terminal support
- add related work
- add features
- add notif and clipboard daemon
- kitty terminal content preview hack
- build rust
- more is less
- polish readme
- introduction
- add firefox extensions and instructions
- move forward
- exit, mail and password bindings
- user config
- install/config/features
- kitty config
- collapse configuration for i3/sway
- reword and reorg
- collapse all
- **clipboard:** screenshot
- **exit:** screenshot
- **launcher:** screenshot
- **notifs:** screenshot
- **password:** screenshot
- **windows:** screenshot
- **windows:** share chromium extensions
- **windows:** add gif

### Features
- add gimp / vim glyph
- allow windows configs
- provide exit menu
- add email preview
- adapt for i3
- support debian fd-find
- password-store support
- preview window title in case kitten fails and wrap
- track full windows visit history in marks
- support multiple important marks
- copy last sway-launcher-desktop release
- implem dfzf-mark
- only rm dfzf marks
- make daemon code use node object
- introduce config file + use bind for exit
- email export html preview
- make launcher style uniform w/ others
- add clipboard
- add dfzf-windows
- improve notifs separating preview/items
- add more glyph for applications
- ansi color for urgent windows
- add a urgent hint, allow to toggle urgent
- add glyph based on window class
- make launcher by default only consider desktop
- fzf exact match by default
- make sure unique dfzf popup is alive
- support chafa preview for foot/alacritty
- support both sway and i3
- init readme
- add dfzf-notifs
- **windows:** make the current entry selectable
- **windows:** current focus blue
- **windows:** make glyph configurable
- **windows:** c-i add important mark
- **windows:** make preview keep the sort order

### Licensing
- gplv3
- drop mit

### Maintenance
- improve changelog fmt
- bump2version
- improve windows code
- improve daemon code
- rename rust tool and allow multiple binaries
- clean code
- add makefile to build release archive
- move to bin
- rename to dfzf-launcher
- rename from i3-back to dfzf-daemon
- rm useless _back mark


[Unreleased]: https://github.com/parisni/dfzf/compare/v1.4.5...HEAD
[v1.4.5]: https://github.com/parisni/dfzf/compare/v1.4.4...v1.4.5
[v1.4.4]: https://github.com/parisni/dfzf/compare/v1.4.3...v1.4.4
[v1.4.3]: https://github.com/parisni/dfzf/compare/v1.4.2...v1.4.3
[v1.4.2]: https://github.com/parisni/dfzf/compare/v1.4.1...v1.4.2
[v1.4.1]: https://github.com/parisni/dfzf/compare/v1.4.0...v1.4.1
[v1.4.0]: https://github.com/parisni/dfzf/compare/v1.3.6...v1.4.0
[v1.3.6]: https://github.com/parisni/dfzf/compare/v1.3.5...v1.3.6
[v1.3.5]: https://github.com/parisni/dfzf/compare/v1.3.4...v1.3.5
[v1.3.4]: https://github.com/parisni/dfzf/compare/v1.3.3...v1.3.4
[v1.3.3]: https://github.com/parisni/dfzf/compare/v1.3.2...v1.3.3
[v1.3.2]: https://github.com/parisni/dfzf/compare/v1.3.1...v1.3.2
[v1.3.1]: https://github.com/parisni/dfzf/compare/v1.3.0...v1.3.1
[v1.3.0]: https://github.com/parisni/dfzf/compare/v1.2.1...v1.3.0
[v1.2.1]: https://github.com/parisni/dfzf/compare/v1.2.0...v1.2.1
[v1.2.0]: https://github.com/parisni/dfzf/compare/v1.1.2...v1.2.0
[v1.1.2]: https://github.com/parisni/dfzf/compare/v1.1.1...v1.1.2
[v1.1.1]: https://github.com/parisni/dfzf/compare/v1.1.0...v1.1.1
[v1.1.0]: https://github.com/parisni/dfzf/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/parisni/dfzf/compare/v0.19.3...v1.0.0
[v0.19.3]: https://github.com/parisni/dfzf/compare/v0.19.2...v0.19.3
[v0.19.2]: https://github.com/parisni/dfzf/compare/v0.19.1...v0.19.2
[v0.19.1]: https://github.com/parisni/dfzf/compare/v0.19.0...v0.19.1
[v0.19.0]: https://github.com/parisni/dfzf/compare/v0.18.4...v0.19.0
[v0.18.4]: https://github.com/parisni/dfzf/compare/v0.18.3...v0.18.4
[v0.18.3]: https://github.com/parisni/dfzf/compare/v0.18.2...v0.18.3
[v0.18.2]: https://github.com/parisni/dfzf/compare/v0.18.1...v0.18.2
[v0.18.1]: https://github.com/parisni/dfzf/compare/v0.18.0...v0.18.1
[v0.18.0]: https://github.com/parisni/dfzf/compare/v0.17.4...v0.18.0
[v0.17.4]: https://github.com/parisni/dfzf/compare/v0.17.3...v0.17.4
[v0.17.3]: https://github.com/parisni/dfzf/compare/v0.17.2...v0.17.3
[v0.17.2]: https://github.com/parisni/dfzf/compare/v0.17.1...v0.17.2
[v0.17.1]: https://github.com/parisni/dfzf/compare/v0.17.0...v0.17.1
[v0.17.0]: https://github.com/parisni/dfzf/compare/v0.16.3...v0.17.0
[v0.16.3]: https://github.com/parisni/dfzf/compare/v0.16.2...v0.16.3
[v0.16.2]: https://github.com/parisni/dfzf/compare/v0.16.1...v0.16.2
[v0.16.1]: https://github.com/parisni/dfzf/compare/v0.16.0...v0.16.1
[v0.16.0]: https://github.com/parisni/dfzf/compare/v0.15.2...v0.16.0
[v0.15.2]: https://github.com/parisni/dfzf/compare/v0.15.1...v0.15.2
[v0.15.1]: https://github.com/parisni/dfzf/compare/v0.15.0...v0.15.1
[v0.15.0]: https://github.com/parisni/dfzf/compare/v0.14.0...v0.15.0
[v0.14.0]: https://github.com/parisni/dfzf/compare/v0.13.3...v0.14.0
[v0.13.3]: https://github.com/parisni/dfzf/compare/v0.13.2...v0.13.3
[v0.13.2]: https://github.com/parisni/dfzf/compare/v0.13.1...v0.13.2
[v0.13.1]: https://github.com/parisni/dfzf/compare/v0.13.0...v0.13.1
[v0.13.0]: https://github.com/parisni/dfzf/compare/v0.12.0...v0.13.0
[v0.12.0]: https://github.com/parisni/dfzf/compare/v0.11.4...v0.12.0
[v0.11.4]: https://github.com/parisni/dfzf/compare/v0.11.3...v0.11.4
[v0.11.3]: https://github.com/parisni/dfzf/compare/v0.11.2...v0.11.3
[v0.11.2]: https://github.com/parisni/dfzf/compare/v0.11.1...v0.11.2
[v0.11.1]: https://github.com/parisni/dfzf/compare/v0.11.0...v0.11.1
[v0.11.0]: https://github.com/parisni/dfzf/compare/v0.10.5...v0.11.0
[v0.10.5]: https://github.com/parisni/dfzf/compare/v0.10.4...v0.10.5
[v0.10.4]: https://github.com/parisni/dfzf/compare/v0.10.3...v0.10.4
[v0.10.3]: https://github.com/parisni/dfzf/compare/v0.10.2...v0.10.3
[v0.10.2]: https://github.com/parisni/dfzf/compare/v0.10.1...v0.10.2
[v0.10.1]: https://github.com/parisni/dfzf/compare/v0.10.0...v0.10.1
[v0.10.0]: https://github.com/parisni/dfzf/compare/v0.9.5...v0.10.0
[v0.9.5]: https://github.com/parisni/dfzf/compare/v0.9.4...v0.9.5
[v0.9.4]: https://github.com/parisni/dfzf/compare/v0.9.3...v0.9.4
[v0.9.3]: https://github.com/parisni/dfzf/compare/v0.9.2...v0.9.3
[v0.9.2]: https://github.com/parisni/dfzf/compare/v0.9.1...v0.9.2
[v0.9.1]: https://github.com/parisni/dfzf/compare/v0.9.0...v0.9.1
[v0.9.0]: https://github.com/parisni/dfzf/compare/v0.8.4...v0.9.0
[v0.8.4]: https://github.com/parisni/dfzf/compare/v0.8.3...v0.8.4
[v0.8.3]: https://github.com/parisni/dfzf/compare/v0.8.2...v0.8.3
[v0.8.2]: https://github.com/parisni/dfzf/compare/v0.8.1...v0.8.2
[v0.8.1]: https://github.com/parisni/dfzf/compare/v0.8.0...v0.8.1
[v0.8.0]: https://github.com/parisni/dfzf/compare/v0.7.1...v0.8.0
[v0.7.1]: https://github.com/parisni/dfzf/compare/v0.7.0...v0.7.1
[v0.7.0]: https://github.com/parisni/dfzf/compare/v0.6.4...v0.7.0
[v0.6.4]: https://github.com/parisni/dfzf/compare/v0.6.3...v0.6.4
[v0.6.3]: https://github.com/parisni/dfzf/compare/v0.6.2...v0.6.3
[v0.6.2]: https://github.com/parisni/dfzf/compare/v0.6.1...v0.6.2
[v0.6.1]: https://github.com/parisni/dfzf/compare/v0.6.0...v0.6.1
[v0.6.0]: https://github.com/parisni/dfzf/compare/v0.5.0...v0.6.0
[v0.5.0]: https://github.com/parisni/dfzf/compare/v0.4.0...v0.5.0
[v0.4.0]: https://github.com/parisni/dfzf/compare/v0.3.1...v0.4.0
[v0.3.1]: https://github.com/parisni/dfzf/compare/v0.3.0...v0.3.1
[v0.3.0]: https://github.com/parisni/dfzf/compare/v0.2.3...v0.3.0
[v0.2.3]: https://github.com/parisni/dfzf/compare/v0.2.2...v0.2.3
[v0.2.2]: https://github.com/parisni/dfzf/compare/v0.2.1...v0.2.2
[v0.2.1]: https://github.com/parisni/dfzf/compare/v0.2.0...v0.2.1
[v0.2.0]: https://github.com/parisni/dfzf/compare/v0.1.0...v0.2.0
