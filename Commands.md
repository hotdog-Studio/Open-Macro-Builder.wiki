This is the list of the shared commands of version 1.0.9, the version at the top of `CHANGELOG.md` when the page was written. A command is a function in a command file that takes the macro as its only parameter; the layout file's `action` names it. Every command below has the same name in the AutoHotkey version (`ahk/commands/`) and in the PowerShell version (`powershell/commands/`), and does the same thing. A later release can add or remove commands: the [changelog](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/CHANGELOG.md) says which, and `node scripts/validate-config.mjs` tells you whether a layout still finds every command it names.

There are 110 commands. The list was made from the doc blocks in the command files, so a command that is in the code is in the list. To write your own, see [Writing commands](Writing-Commands); to add a shared one, see [Adding a command](Adding-a-Command).

## What a command receives

Every command takes one parameter, the macro: the entry of the layout file that ran it. It holds `action`, `name`, `description` and `icon` (in PowerShell `Action`, `Name`, `Description` and `Icon`). Most commands ignore it. These four read it:

| Command | Reads | What it does with it |
| --- | --- | --- |
| `Message` | `name`, `description` | The message box has the name as its title and the description as its text. |
| `ReplaceMe` | `name` | The message box says `Replace <name> with your own!`. |
| `SshMacroName` | `name` | The name is the PuTTY session to open. |
| `SshMacroDescription` | `description` | The description is the PuTTY session to open. |

[Writing commands](Writing-Commands#what-the-macro-parameter-holds) says more.

## The commands, by file

The example `config.json` puts most of them on a key. These are in no layer of it: `ReplaceMe`, `WinSleep`, `Hibernate`, `Restart`, `Shutdown`, `MoveWindowUp`, `MoveWindowDown`, `FocusWindow`, `EnsureActiveOrOpenChrome`, `ChromeOpen`, `ChromeNewTabInGroup`, `ChromeOpenBookmarks`, `ChromeOpenExtensions`, `ChromeOpenSettings`, `ChromeBookmarkPage`, `ActivateOrCycleChromeAddressBar`, `SshMacroDescription`, and the VS Code commands `VsCodeNextGroup`, `VsCodePreviousGroup`, `VsCodeMoveGroupLeft`, `VsCodeMoveGroupRight`, `VsCodeMovePanelRight`, `VsCodeMovePanelLeft`, `VsCodeAddInlineBreakpoint` and `VsCodePeekImplementations`.

### `helper`

Files: `ahk/commands/helper.ahk` and `powershell/commands/helper.ps1`.

| Command | What it does |
| --- | --- |
| `Message` | Shows a message box with the macro's description as its text and its name as its title. |
| `ReplaceMe` | Shows a message box that says to replace this macro with your own; a placeholder for a key with no real command yet. |

### `media`

Files: `ahk/commands/media.ahk` and `powershell/commands/media.ps1`.

| Command | What it does |
| --- | --- |
| `PreviousTrack` | Sends the Media Previous Track command. |
| `PlayPause` | Sends the Media Play/Pause command. |
| `NextTrack` | Sends the Media Next Track command. |
| `VolumeDown` | Sends the Volume Down command. |
| `VolumeUp` | Sends the Volume Up command. |

### `power`

Files: `ahk/commands/power.ahk` and `powershell/commands/power.ps1`.

| Command | What it does |
| --- | --- |
| `TurnMonitorsOff` | Turns the monitors off, a second after the key is pressed. |
| `Lock` | Locks the computer. |
| `WinSleep` | Puts the computer to sleep. |
| `Hibernate` | Hibernates the computer. |
| `Restart` | Restarts the computer (shutdown /r /t 1). |
| `Shutdown` | Shuts the computer down (`shutdown /s /t 1`). |

### `windows`

Files: `ahk/commands/windows.ahk` and `powershell/commands/windows.ps1`.

| Command | What it does |
| --- | --- |
| `OpenFileExplorer` | Opens or activates a File Explorer window. |
| `OpenPowershell` | Opens or activates Windows PowerShell (a console, or a Windows Terminal window whose title names PowerShell). |
| `OpenCommandPrompt` | Opens or activates Command Prompt (a console, or a Windows Terminal window that names cmd). |
| `OpenTaskManager` | Opens or activates Task Manager. |
| `OpenControlPanel` | Opens the Control Panel. |
| `OpenSettings` | Opens or activates Windows Settings. |
| `OpenServices` | Opens the Windows Services management console. |
| `SnapWindowTop` | Snaps the active window to the top half of the screen. |
| `SnapWindowBottom` | Snaps the active window to the bottom half of the screen. |
| `SnapWindowLeft` | Snaps the active window to the left half of the screen. |
| `SnapWindowRight` | Snaps the active window to the right half of the screen. |
| `MoveWindowUp` | Maximizes the active window (Win+Up). |
| `MoveWindowDown` | Minimizes the active window (Win+Down). |
| `NextWindow` | Switches to the next window (Alt+Tab). |
| `PreviousWindow` | Switches to the previous window (Alt+Shift+Tab). |
| `FocusWindow` | Minimizes every window except the active one, or restores them on the next press (Win+Home). |
| `CloseWindow` | Closes the current window (Alt+F4). |
| `CreateDesktop` | Creates a virtual desktop (Win+Ctrl+D). |
| `CloseDesktop` | Closes the current virtual desktop (Win+Ctrl+F4). |
| `NextDesktop` | Switches to the next virtual desktop (Ctrl+Win+Right). |
| `PreviousDesktop` | Switches to the previous virtual desktop (Ctrl+Win+Left). |
| `ShowDesktop` | Shows the desktop, minimising every window (Win+D). |
| `NextScreen` | Moves the active window to the monitor on the right (Win+Shift+Right). |
| `PreviousScreen` | Moves the active window to the monitor on the left (Win+Shift+Left). |
| `TaskView` | Opens Task View (Win+Tab). |
| `PrintScreen` | Sends Print Screen: a screenshot of the whole screen. |
| `PrintActiveWindow` | Sends Alt+Print Screen: a screenshot of the active window. |
| `SnippingTool` | Opens the Snipping Tool. |
| `MoveFocusLeft` | Sends the Left arrow, for moving the focus in dialogs. |
| `Enter` | Sends Enter, for dialogs. |
| `Escape` | Sends Escape, for dialogs. |
| `MoveFocusRight` | Sends the Right arrow, for moving the focus in dialogs. |

### `custom/automation`

Files: `ahk/commands/custom/automation.ahk` and `powershell/commands/custom/automation.ps1`.

| Command | What it does |
| --- | --- |
| `ShowDelayedKeyForm` | Opens a small form that sends a key, or a `Send` sequence such as `^+{t}`, after a delay. **Record key** captures the next key pressed with its modifiers. |
| `ShowDelayedClickForm` | Opens a small form that records one mouse click (button and screen position) and replays it after a delay. |

### `custom/chrome`

Files: `ahk/commands/custom/chrome.ahk` and `powershell/commands/custom/chrome.ps1`.

| Command | What it does |
| --- | --- |
| `EnsureActiveOrOpenChrome` | Makes a Chrome window the active window, starting Chrome when it has none. The other Chrome commands that send keys call it first. |
| `OpenYoutube` | Opens YouTube in Google Chrome. |
| `OpenGoogle` | Opens Google in Google Chrome. |
| `ChromeOpen` | Opens or activates Google Chrome. |
| `ChromeNewTab` | Opens a new tab in Google Chrome. |
| `ChromeNewTabInGroup` | Opens a new tab right after the active tab, inside the same tab group (Chrome has no shortcut for it). |
| `ChromeOpenNewWindow` | Opens a new window in Google Chrome. |
| `ChromeOpenIncognitoWindow` | Opens a new incognito window in Google Chrome. |
| `ChromeOpenDownloads` | Opens the downloads page in Google Chrome. |
| `ChromeOpenHistory` | Opens the browsing history page in Google Chrome. |
| `ChromeOpenBookmarks` | Opens the bookmarks manager in Google Chrome. |
| `ChromeOpenExtensions` | Opens the extensions page in Google Chrome, through the address bar (Chrome has no shortcut for it). |
| `ChromeOpenSettings` | Opens the settings page in Google Chrome, through the address bar (Chrome has no shortcut for it). |
| `ChromePreviousTab` | Switches to the previous tab in Google Chrome. |
| `ChromeNextTab` | Switches to the next tab in Google Chrome. |
| `ChromeDevTools` | Opens Chrome Developer Tools. |
| `ChromeCloseTab` | Closes the current tab in Google Chrome. |
| `ChromeReopenClosedTab` | Reopens the last closed tab in Google Chrome. |
| `ChromeBookmarkPage` | Bookmarks the current page in Google Chrome. |
| `ActivateOrCycleChromeAddressBar` | Puts the keyboard in the address bar of Chrome (Ctrl+L). |

### `custom/examples`

Files: `ahk/commands/custom/examples.ahk` and `powershell/commands/custom/examples.ps1`.

| Command | What it does |
| --- | --- |
| `ExampleOpenWebsite` | Example: opens a website in Google Chrome, reusing a running Chrome. |
| `ExampleOpenProgram` | Example: opens or activates Notepad, the pattern for any program. |
| `OpenCalculator` | Opens or activates Calculator. |
| `ExampleOpenFolder` | Example: opens your Documents folder in File Explorer, wherever Windows keeps it, and brings the new window to the front: the pattern for any folder or share. |

### `custom/ssh`

Files: `ahk/commands/custom/ssh.ahk` and `powershell/commands/custom/ssh.ps1`.

| Command | What it does |
| --- | --- |
| `SshMacroName` | Opens the saved PuTTY session that has the same name as the macro. |
| `SshMacroDescription` | Opens the saved PuTTY session named in the macro's description. |
| `SshExample` | Example: opens an SSH session with Windows' own ssh client in a new console window. |

### `custom/vscode`

Files: `ahk/commands/custom/vscode.ahk` and `powershell/commands/custom/vscode.ps1`.

| Command | What it does |
| --- | --- |
| `VsCodeToggleBottomPanel` | Shows or hides the panel below the editors: Terminal, Problems, Output, Debug Console (Ctrl+J). |
| `VsCodeToggleSidebar` | Shows or hides the sidebar (Ctrl+B). |
| `VsCodeToggleZenMode` | Turns Zen Mode on or off (Ctrl+K, then Z). |
| `VsCodeCloseEditor` | Closes the current editor (Ctrl+W). |
| `VsCodeReopenClosedEditor` | Reopens the editor closed last (Ctrl+Shift+T). |
| `VsCodeNextEditor` | Switches to the next editor tab (Ctrl+PgDn). |
| `VsCodePreviousEditor` | Switches to the previous editor tab (Ctrl+PgUp). |
| `VsCodeNextGroup` | Moves the focus into the editor group on the right (Ctrl+K, then Ctrl+Right). |
| `VsCodePreviousGroup` | Moves the focus into the editor group on the left (Ctrl+K, then Ctrl+Left). |
| `VsCodeMoveGroupLeft` | Moves the active editor group to the left (Ctrl+K, then Left). |
| `VsCodeMoveGroupRight` | Moves the active editor group to the right (Ctrl+K, then Right). |
| `VsCodeSearchInFiles` | Shows the Search view, to search in files (Ctrl+Shift+F). |
| `VsCodeMovePanelRight` | Moves the current editor into the next editor group (Ctrl+Alt+Right). |
| `VsCodeMovePanelLeft` | Moves the current editor into the previous editor group (Ctrl+Alt+Left). |
| `VsCodeOpenSourceControl` | Opens the Source Control view (Ctrl+Shift+G). |
| `VsCodeSplitPanel` | Splits the current editor (Ctrl+\). |
| `VsCodeOpenCommandPalette` | Opens the Command Palette (Ctrl+Shift+P). |
| `VsCodeOpenTerminal` | Opens a new terminal (Ctrl+Shift+backtick). |
| `VsCodeDebug` | Starts debugging, or continues when paused (F5). |
| `VsCodeAddBreakpoint` | Sets or removes a breakpoint on the current line (F9). |
| `VsCodeAddInlineBreakpoint` | Sets an inline breakpoint at the cursor, during a debugging session (Shift+F9). |
| `VsCodeStopDebugging` | Stops debugging (Shift+F5). |
| `VsCodeRestartDebugging` | Restarts the debugging session (Ctrl+Shift+F5). |
| `VsCodePauseDebugging` | Pauses the program being debugged (F6). |
| `VsCodeStepInto` | Steps into the function called on the current line (F11). |
| `VsCodeStepOut` | Steps out of the current function (Shift+F11). |
| `VsCodeStepOver` | Steps over the current line (F10). |
| `VsCodeGoToDefinition` | Goes to the definition of the symbol at the cursor (F12). |
| `VsCodePeekDefinition` | Shows the definition of the symbol at the cursor in a peek window (Alt+F12). |
| `VsCodeGoToReferences` | Lists the references to the symbol at the cursor (Shift+F12). |
| `VsCodePeekImplementations` | Lists the implementations of the symbol at the cursor in a peek window (Ctrl+Shift+F12). |
| `VsCodeGoToImplementation` | Goes to the implementation of the symbol at the cursor (Ctrl+F12). |

### `custom/vsstudio`

Files: `ahk/commands/custom/vsstudio.ahk` and `powershell/commands/custom/vsstudio.ps1`.

| Command | What it does |
| --- | --- |
| `VsStudioShowSolutionExplorer` | Shows or hides the Solution Explorer. |
| `VsStudioShowTestExplorer` | Shows the Test Explorer (Ctrl+E, T: Ctrl+E, then T without Ctrl). |
| `VsStudioBuild` | Builds the solution. |
| `VsStudioGoToDefinition` | Goes to the definition of the selected item. |

Notes on single commands:

- `ChromeNewTabInGroup` has no keyboard shortcut to press. It posts Chrome's own "new tab to the right" command to the active Chrome window, so it works in any display language and needs no extension. To try it, put it on a key, open a tab group with a few tabs in Chrome and click a tab in the middle of it, then press the key: a New Tab page opens right after that tab, inside the same group, with the cursor in its address bar. It was checked against Chrome's source for version 159; `chrome://version` shows yours. It does nothing while a bubble or dialog of Chrome's has the keyboard.
- The Chrome commands that send keys (`ChromeNewTab`, `ChromeOpenNewWindow`, `ChromeOpenIncognitoWindow`, `ChromeOpenDownloads`, `ChromeOpenHistory`, `ChromeOpenBookmarks`, `ChromeOpenExtensions`, `ChromeOpenSettings`, `ChromeNewTabInGroup`) first call `EnsureActiveOrOpenChrome` and send their keys only when a Chrome window is active at the end, so the keys never go to another program.
- `OpenPowershell` and `OpenCommandPrompt` are best effort: a Windows Terminal window is found by its title, and a title that was changed or translated is not found, so the key opens another shell.
- The power commands `WinSleep`, `Hibernate`, `Restart`, `Shutdown`, `Lock` and `TurnMonitorsOff` act on the whole PC. `WinSleep` and `Hibernate` report an error when Windows refuses (hibernation turned off, for example), and `TurnMonitorsOff` waits a second so that the key's release does not wake the monitors again.
- `custom/automation` defines more functions than its two commands. In the AutoHotkey file they are named `Automation...`, in the PowerShell file `New-DelayedKeyForm`, `Start-KeyRecording` and the like. They run the two forms and are not commands.

## Helper functions in the command files

These functions are in the command files, take more than the macro, and are not commands: you call them from commands. They are not offered as commands in the configurator's **Commands** tab, which counts only functions with the macro as their one parameter; it shows their doc blocks.

| Function | Parameters (AutoHotkey) | Parameters (PowerShell) | What it does |
| --- | --- | --- | --- |
| `ActivateOrOpen` | `Window, Program, Args := ""` | `Exe, Program, Arguments = ''` | Activates the program's window, or starts the program when it has none; with a matching window already active, brings the bottom one forward, so a second press steps through the windows. |
| `Open` | `Window, Program, Args := ""` | `Exe, Program, Arguments = ''` | Starts the program every time and activates its window once it appears (up to 5 seconds). |
| `EnsureActiveOrOpen` | `Window, Program, Args := ""` | `Exe, Program, Arguments = ''` | Makes the program's window active, starting the program when needed. Returns true when a matching window is active at the end; check it before sending keys. |
| `ActivateOrOpenApp` | `AppId, Program, Args := ""` | `AppId, Program, Arguments = ''` | `ActivateOrOpen` for an app that Windows shows in its app frame (Settings, Calculator), found by application id. |
| `RunPythonScript` | `ScriptPath, Args := ""` | `ScriptPath, Arguments = ''` | Runs a Python script without waiting. |
| `RunPowerShellScript` | `ScriptPath, Args := ""` | `ScriptPath, Arguments = ''` | Runs a PowerShell script without the profile and with the execution policy bypassed (a Group Policy still applies), without waiting. |
| `RunBatchScript` | `ScriptPath, Args := ""` | `ScriptPath, Arguments = ''` | Runs a batch file without waiting. |
| `ActivateOrOpenChrome` | `Url := ""` | `Url = ''` | Switches to Chrome, or starts it, or opens a web address in it. |
| `LoadPuttySession` | `Name` | `Name` | Starts a saved PuTTY session and brings a PuTTY window forward. |

The first parameter of `ActivateOrOpen`, `Open` and `EnsureActiveOrOpen` differs between the versions: AutoHotkey takes a WinTitle (`"ahk_exe notepad.exe"`), PowerShell takes the program's exe name (`'notepad.exe'`). `powershell/commands/helper.ps1` has four more functions the AutoHotkey version does not need:

| PowerShell function | What it does |
| --- | --- |
| `ActivateOrOpenWindow` | `ActivateOrOpen` for a window found by title or class, such as a shell in Windows Terminal. |
| `Show-MessageBox` | AutoHotkey's `MsgBox`: a message box with an OK button, in front of the active window. `Message` and `ReplaceMe` use it. |
| `Get-ExplorerWindows` | The handles of the open File Explorer windows. |
| `Open-ExplorerWindow` | Opens a File Explorer window, at a folder when one is given, and brings it forward. |

`power.ps1` also defines the seams `Lock-Workstation` and `Invoke-SuspendState`, which the tests replace, and `examples.ps1` defines `Get-DocumentsFolder`. They are not commands.

## Keys the commands press

The PowerShell commands send keys as chords (`Send-Chord 'LWin+Left'`) and the AutoHotkey commands use `Send` syntax; a test (`powershell/tests/ChordParity.Tests.ps1`) checks that both press the same keys for each command that is a single key chord. [Writing commands](Writing-Commands#what-a-powershell-command-can-call) lists the PowerShell functions you can use in your own.
