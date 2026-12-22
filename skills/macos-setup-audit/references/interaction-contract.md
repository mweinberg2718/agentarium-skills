# Interaction contract: the same keys do the same thing

**Last reviewed:** 2026-12-21

One keyboard, one mouse, and one set of monitors are shared by a Windows machine and a Mac. This
contract lists what each physical input should do, so that the hands do not have to know which
machine is in front of them. Where macOS cannot do what Windows does, the row says so, and the
difference is accepted in writing.

It is the second layer of [`parity-checklist.md`](parity-checklist.md) and uses the same states
and controller rules. Check it separately from the engineering layer so a preference never fails
an engineering check.

Nothing here names a person, an employer, or a particular machine. A filled-in copy stays on the
machine it describes, outside repositories and synced folders.

## Scope

- Rows are about the shared keyboard and mouse. The laptop's own keyboard and trackpad are a
  separate scope: they stay as macOS made them, and remain a working way back if a remap goes
  wrong.
- The design in the column "On the Mac" was written in April 2026 and has not been confirmed on a
  managed Mac. It is where to start, not a record of what works.
- Every utility named here needs a privacy permission, and the remapper also installs a driver
  extension. On a managed Mac each of these is used only if the device allows it. A block is a
  stopping point, and the rows that needed the utility become accepted differences.

## How to read a row

- **Input and context** is the physical key or mouse action, and where it is pressed: on the
  desktop, in a text field, a browser, an editor, or a terminal.
- **Expected result** is what should happen on both machines.
- **On Windows** and **On the Mac** say what provides that result on each machine.
- **Controlled by**, **Check**, **State**, and **Decision** mean what they mean in the checklist.

A check here reads settings: whether a utility is installed, and what its settings files say. That
shows what is configured, not what happens when a key is pressed. **Only trying the input on each
machine proves a row.** The audit says which rows have the settings they need. The walk-through
below decides whether a row passes.

A count shows that something is configured, not what. Where a row checks remapper rules or editor
key overrides, it also has a `manual` clause: read the rule descriptions or overrides and confirm
they cover the listed keys. Such a row comes out as `DRIFT` or `MANUAL-CHECK`, never as `OK`.

A row marked `undecided` waits for the owner: the two machines differ today, or nothing has been
chosen yet. Its binding is not written down until it is decided, and a decision may change the
Windows machine as well as the Mac.

## Walk-through

1. Run a read-only check of the settings in this contract and note the state of each row.
2. On each machine, try every input of every row in the context the row names, and write what
   happened in the State column of that machine's copy.
3. Where the two machines differ, decide: change the Mac, change the Windows machine, or accept
   the difference. Write the decision in the Decision column.
4. Repeat after a macOS upgrade, a major version of one of the utilities, or a change of keyboard.

Before a binding is changed, list every chord of this contract with whatever claims it on each
machine: the operating system, the remapper, the launcher, the window switcher, the snapping tool,
each editor, and the terminal. A chord with two claimants is settled first. Known candidates:
Ctrl with an arrow key (word movement against switching desktops), Win with an arrow key on the Mac
(the snapping tool against the remapper's own Home and End rules), Alt+Tab (the remapper against
the window switcher), and Ctrl+Alt with a letter (the snapping tool against editor chords).

## Keys

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KEY-1 | Modifier keys | Ctrl, Win, and Alt on both sides, the menu key; anywhere | each key has one meaning on both machines, and no two modifiers are swapped | native | macOS reads Win as Command and Alt as Option; nothing is swapped in System Settings, and rules translate whole chords instead. A Caps Lock change made in System Settings also shows in this check; see KEY-2 | owner | `defaults -currentHost read -g` shows no `com.apple.keyboard.modifiermapping.*` swaps | | |
| KEY-2 | Caps Lock | Caps Lock; anywhere | one meaning on both machines | Caps Lock | the design turns it into Escape | owner | `undecided: Caps Lock or Escape, the same on both machines` | | |
| KEY-3 | Key repeat | holding a key down; in a text field | the same delay and the same speed, by feel | the shortest delay and a fast repeat | both are set on purpose, not left at the macOS default | owner | `defaults read -g KeyRepeat` and `defaults read -g InitialKeyRepeat` are both explicitly set | | |
| KEY-4 | Function keys | F1 to F12; anywhere | they act as function keys without holding Fn | native | the setting that makes them standard function keys is on | owner | `defaults read -g com.apple.keyboard.fnState` is `1` | | |
| KEY-5 | Windows-key actions | Win+L, Win+Shift+S, Print Screen, Win+E, Win+D, Win+period, Ctrl+Shift+Esc; anywhere | lock the screen, capture a region, capture the screen, open the file manager, show the desktop, open the emoji picker, open the task manager | native | the design maps Win+L only; macOS has keys of its own for the others | owner | `undecided: which of these join the contract` | | |
| KEY-6 | Remapper safety | the remapper's rules; anywhere | the rules act on the shared keyboard only and run no command | no remapper is used | Karabiner-Elements, with no rule that runs a shell command, and with the laptop's own keyboard left alone | owner | inspect `~/.config/karabiner/karabiner.json` for zero `shell_command` actions; `manual: confirm the rules leave the laptop's own keyboard alone` | | |

## Editing and browsing

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EDIT-1 | Editing commands | Ctrl+C, Ctrl+V, Ctrl+X, Ctrl+Z, Ctrl+Shift+Z, Ctrl+A, Ctrl+S, Ctrl+F; in ordinary apps, not in a terminal or an editor | copy, paste, cut, undo, redo, select all, save, find | native | remapper rules translate them outside terminals and editors | owner | Karabiner-Elements is installed and `~/.config/karabiner/karabiner.json` has rules; `manual: read the rule descriptions and confirm they cover these chords` | | |
| EDIT-2 | Redo | Ctrl+Y; in ordinary apps | redo | native | not in the design, which has redo on Ctrl+Shift+Z only | owner | `undecided: whether Ctrl+Y should redo on the Mac` | | |
| EDIT-3 | Move and select text | Home, End, Ctrl+Home, Ctrl+End, Ctrl+Left, Ctrl+Right, Ctrl+Backspace, Ctrl+Delete, each also with Shift; in a text field | start and end of the line, start and end of the document, one word left and right, delete one word left and right; Shift extends the selection | native | rules map Home, End, Ctrl+Home, Ctrl+End, and Ctrl+Backspace. macOS gives Ctrl+Left and Ctrl+Right to switching desktops, so those two system shortcuts are switched off first. Ctrl+Delete is not in the design | owner | `com.apple.symbolichotkeys` entries 79 and 81 (Move left/right a space) are off, and Karabiner rules exist; `manual: read the rule descriptions and confirm they cover Home, End, and the word keys` | | |
| EDIT-4 | Editors | Ctrl with a letter, and each editor's own chords; in VS Code, Grok Build, and Antigravity | the Windows chords work inside each editor | native | the remapper skips editors, and the key settings of each editor that is in use hold a block of overrides. An editor without a settings folder is left out | owner | check `keybindings.json` in each in-use editor's `~/Library/Application Support/<Editor>/User/` folder has entries; `manual: confirm the overrides are the block of Windows chords` | | |
| BRW-1 | Browser | Ctrl+T, Ctrl+W, Ctrl+Tab, Ctrl+Shift+T, Ctrl+L, F5; in the browser | new tab, close tab, next tab, reopen the closed tab, go to the address bar, reload | native | remapper rules. The design maps F5 in one browser only, and maps neither the hard refresh nor the bookmark key | owner | Karabiner-Elements is installed and `~/.config/karabiner/karabiner.json` has rules; `manual: read the rule descriptions and confirm they cover these keys` | | |

## Terminal

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TRM-1 | Terminal: copy | selecting text with the mouse; in the terminal app and in each editor's terminal | the selection is copied | the terminal copies on selection | iTerm2 is the terminal app and copies on selection, and the terminal of each editor that is in use is set the same way | owner | `/Applications/iTerm.app` exists, `com.googlecode.iterm2` `CopySelection` is `1` or unset (default on), and each in-use editor's `settings.json` sets `terminal.integrated.copyOnSelection` to `true` | | |
| TRM-2 | Terminal: right click | right click; in the terminal app and in each editor's terminal | the clipboard is pasted | the terminal pastes on right click | iTerm2 is the terminal app and has a paste action stored for the right button, and the terminal of each editor that is in use pastes on right click | owner | `/Applications/iTerm.app` exists, `com.googlecode.iterm2` right-click pointer action is `kPasteFromClipboardPointerAction` or `kPasteFromSelectionPointerAction`, and each in-use editor's `settings.json` sets `terminal.integrated.rightClickBehavior` to `paste` or `copyPaste` | | |
| TRM-3 | Terminal: paste key | Ctrl+V; in a terminal | to decide | the terminal pastes | not in the design: the remapper skips terminals | owner | `undecided: whether Ctrl+V should paste in a terminal on the Mac` | | |
| TRM-4 | Terminal: interrupt | Ctrl+C with and without a selection, Ctrl+D; in every terminal and every editor's terminal | Ctrl+C interrupts the running program, and Ctrl+D ends the input | native | the remapper skips terminals and editors, so the key reaches the program | owner | `manual: try it in every terminal and editor in use; Ctrl+C must interrupt everywhere` | | |
| TRM-5 | Prompt, font, and names | the prompt, the font, and the alias names; in a terminal | the same information in the prompt, the same font, and the same alias names for the same tools | a prompt theme, a Nerd Font, a navigation helper, and a few aliases | zsh with a prompt theme, the same font, the same navigation helper, and aliases for the same tools | owner | `manual: keep one list of alias names for both machines` | | |

## Windows, desktops, and the taskbar

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WIN-1 | Switch among all windows | Alt+Tab, Alt+Shift+Tab; on the desktop | every open window is offered, one entry per window, and Shift goes backwards | native | AltTab on those keys, with the remapper's own Alt+Tab rules switched off | owner | `/Applications/AltTab.app` exists, `com.lwouis.alt-tab-macos` `holdShortcut` is Option (or unset default) and `nextWindowShortcut` is Tab (or unset default) | | |
| WIN-2 | Switch among one app's windows | Alt and the key to the left of 1; on the desktop | the windows of the current app are offered | not set up | a second AltTab shortcut on that key | owner | `undecided: whether to add it on Windows, and the exact key on the Mac` | | |
| WIN-3 | Snap a window | keys to be decided; on the desktop | left, middle, and right third, both two-thirds positions, and the halves | a zone tool with those layouts | Rectangle. The design binds the halves and the thirds, not both two-thirds positions | owner | `/Applications/Rectangle.app` exists; `undecided: one set of keys for all positions on both machines` | | |
| WIN-4 | Maximize, restore, minimize, other display | Win+Up, Win+Down, Win+Shift with an arrow key; on the desktop | maximize, restore or minimize, and move the window to the other display | native | Rectangle has maximize on another chord; minimize is not in the design | owner | `undecided: one set of keys for both machines` | | |
| WIN-5 | Close and quit | Ctrl+W, Alt+F4, the close button; in any app | Ctrl+W closes a tab or a window; what Alt+F4 does is to be decided | native: closing the last window ends most apps | Ctrl+W closes a tab or a window; the design maps Alt+F4 to quitting the whole app; closing the last window leaves the app running | owner | `undecided: what Alt+F4 does on the Mac; the close button is an accepted difference` | | |
| WIN-6 | Maximize button | a click on the maximize button, a double click on the title bar | the window fills the screen's work area | native | the button makes the window full screen unless Option is held; a double click on the title bar is set to zoom or to fill, or is left at the macOS default. The button is an accepted difference | owner | `defaults read -g AppleActionOnDoubleClick` is `Maximize`, `Fill`, or unset | | |
| WIN-7 | Keep a window on top | to be written down | the chosen window stays above the others | a utility's key | macOS has nothing system-wide for this | owner | `manual: an accepted difference, unless a tool is found` | | |
| WIN-8 | Virtual desktops | Win+Ctrl+Left, Win+Ctrl+Right, Win+Tab, moving a window to another desktop | to decide | native | macOS desktops, kept separate for each display | owner | `defaults read com.apple.spaces spans-displays` is `0` or unset; `undecided: whether desktops belong in the contract` | | |
| FIL-1 | File manager | F2, Enter, Delete, Ctrl+X then Ctrl+V, typing a path; in the file manager | rename, open, delete, move, go to a folder | native | Finder has another key for each of these | owner | `manual: accepted differences, unless one is worth a remap` | | |
| BAR-1 | Taskbar | the taskbar on each display | each window has a button on the display that holds it, a minimized window keeps its button, and a click brings the window forward | native, on every display | uBar on each external display, with the Dock hidden. uBar is paid software | owner | `/Applications/uBar.app` exists and `defaults read com.apple.dock autohide` is `1` | | |
| PLC-1 | What goes where | none | each kind of window has a usual place on each monitor | not written down | not written down | owner | `undecided: write the arrangement once, for both machines` | | |

## Launcher and clipboard

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LCH-1 | Launcher | Alt+Space; anywhere | the launcher opens | a launcher utility on that key | Raycast on the same two physical keys, which macOS calls Option+Space | owner | `/Applications/Raycast.app` exists and `com.raycast.macos` `raycastGlobalHotkey` is `Option-49` (Space) or unset default | | |
| LCH-2 | Find a file by name | to be written down | typing part of a name finds the file | a file search utility | the launcher's file search | owner | `undecided: which tool and which key` | | |
| CLP-1 | Clipboard history | to decide | earlier copies can be pasted again | to be written down | the launcher has one. It stays off until the employer's rules for it, the apps it must ignore, and how long it keeps things are settled. It is tried with made-up text only, and its content is never exported or audited | owner | `undecided: off on the Mac until its rules are settled` | | |

## Mouse

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MSE-1 | Mouse wheel | turning the wheel; anywhere | the page moves the same way on both machines | native | Scroll Reverser is switched on, turns the mouse wheel around, and leaves the trackpad alone. Version 1 keeps one switch for each kind of device, and version 2 keeps a direction for each device instead, so read whichever form is present | owner | `/Applications/Scroll Reverser.app` exists and `com.pilotmoon.scroll-reverser` is enabled; `manual: confirm the mouse wheel is reversed and the trackpad is not` | | |
| MSE-2 | Pointer acceleration | moving the mouse | the pointer moves the same way on both machines | acceleration on, the system default | the design switches acceleration off | owner | `undecided: on or off, the same on both machines` | | |
| MSE-3 | Mouse buttons | the side buttons and the right button | back and forward on the side buttons, the context menu on the right button | a profile stored in the mouse | the same profile, because it is stored in the mouse | owner | note any installed mouse or input tools; `manual: try the buttons after switching machines` | | |

## Agents, the switch, and permissions

| Id | Area | Input and context | Expected result | On Windows | On the Mac | Controlled by | Check | State | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AKY-1 | Agent keys | each agent app's own keys: quick entry, T3 Code's keys, agent mode in the editors | the same key opens the same agent function on both machines | to be listed | to be listed | owner | note whether `~/.t3/userdata/keybindings.json` has entries; `undecided: list the keys on both machines first` | | |
| KVM-1 | After the switch | switching the keyboard, mouse, and monitors to the other machine, in each direction | the keyboard is recognized, no modifier is stuck, the mouse keeps its profile, the displays keep their order, windows are back in their places, the taskbar is on the right displays, and every shortcut works | to observe | to observe | owner | `manual: observe after a switch in each direction` | | |
| PRM-1 | Privacy permissions | what each utility asks for: Accessibility, Input Monitoring, Screen Recording, and the remapper's driver extension | each one is allowed by the device, or the rows that need it become accepted differences | not applicable | granted only as far as the managed device allows | employer | `manual: look in System Settings under Privacy and Security; a block is a stopping point` | | |
