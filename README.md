# EvtList

The Windows Event Log as folders in Total Commander.
A read-only file system plugin (WFX), 32- and 64-bit.

What is new: [CHANGELOG.md](CHANGELOG.md)

The package contains this guide as HTML in English, German, Russian, Ukrainian and Danish.

## Why

The Windows Event Viewer stores everything, but it hides the answers behind
technical terms. EvtList starts from the questions people actually have:
*What went wrong? Why did my PC restart? Which program keeps crashing?*
Raw data is still there, one step further down, for those who want it.

## Folders

| Folder | Shows |
|---|---|
| `_Guide.txt` | Short guide in the language of Total Commander (F3) |
| Errors | Critical errors and errors from the Application and System logs |
| Restarts & Crashes | Unexpected restarts, blue screens, planned shutdowns, Windows start/stop |
| Program Crashes | Crashed and frozen programs, named by program (e.g. `AkelPad.exe`) |
| All Logs | The complete logs Application, System and Security, named as in the Windows Event Viewer |
| Task History | What scheduled tasks did (Task Scheduler log). `Task History\<task path>\` shows a single task. If the history is off in Windows, Enter on the note turns it on (administrator rights) |

Each folder names its entries by what answers its question:

| Folder | Name | Note column |
|---|---|---|
| Errors | Meaning if known (`XYplorer.exe crashed`), otherwise source | Log; "Critical" for critical events |
| Restarts & Crashes | Meaning (`Unexpected restart`) | For planned shutdowns: user, type (restart/shutdown) and triggering program |
| Program Crashes | Program (`TOTALCMD64.EXE`) | "not responding" for frozen programs, ".NET" |
| All Logs | Source as in Windows (`Kernel-Power`) | Meaning if known |
| Task History | Task name; inside a single task: what happened (`Task completed`, Windows text) | All tasks: what happened |

Equal names are numbered `[2]`, `[3]`. A name stays with its event as long as Total Commander is running.
Default view: Name, Date and Time, Level, Event ID, Note. The icon also shows the level.

## Working together with StartupLens and TaskPlan

EvtList works on its own. Two other Total Commander plugins by the same author can jump into it:

- **StartupLens** (2.0 or later): when a service has failed, "Show in EvtList" opens All Logs\System
  with the cursor on exactly that event, so you can see what else happened around it.
  **This needs EvtList 0.9.4 or later.** The event is listed even if it is older than the period you have set.
- **TaskPlan**: jumps from a scheduled task to its history in Task History (EvtList 0.9.3 or later).

Your own buttons can do this too: every folder also has its English name in every language,
for example `cd \\\EvtList\Task History\`.

## Keys

| Key | Action |
|---|---|
| F3 | Read the event: meaning, message, fields and details |
| Enter | Open the original in the Windows Event Viewer |
| Alt+Enter | Action menu, e.g. *Search the web* (also: right-click > Properties) |
| Ctrl+S | Quick filter by name, source or event ID |

The action menu offers: search the web, copy for a forum, copy message,
*what happened at the same time?* (all readable logs ±5 minutes),
open in Event Viewer, settings.

Custom columns: Hint, Level, DateTime, Source, SourceFull, EventID, TaskCategory,
User, Computer, Log, Meaning.

## Settings

Right-click on *EvtList* in the network neighbourhood > Properties,
or Alt+Enter on an event > Settings.

- Period per folder group: 1 hour, 24 hours, 7/30/90 days, all
- Show or hide folders: Errors, Restarts & Crashes, Program Crashes, All Logs\Security, Guide
- Search engine: Google, DuckDuckGo, Bing, Startpage, Ecosia or custom.
  For a custom engine, search there for the word `evtlist` and paste the address from the browser into the field.
- What *Copy for forum* includes, whether personal data is removed, `[code]` tags
- Language: like Total Commander or a fixed language (after restarting Total Commander)
- Auto refresh: off, 30 seconds, 5/15/30 minutes, 1 hour (only while the active panel shows EvtList)
- *Open EvtList.ini*: saves the input and opens the file in the default editor (also in the action menu)

The dialog can be resized; on small screens it shows scroll bars.

All settings are stored in `EvtList.ini` in the plugin folder; it is created on first start.
If the plugin folder is read-only, the file is stored next to `wincmd.ini` instead.
INI only: `MaxItems=` (at most this many events per folder, 50–100000, default 2000),
`AutoRefreshMaxIdleMin=` (pause after this many minutes without input, 0 = never).
A reference in five languages is in the package under `notes\settings`.

## Privacy

EvtList only reads the local event logs. It sends nothing anywhere.
*Search the web* opens your browser with the source name and event ID only.
*Copy for forum* removes by default: user name, PC name, personal SIDs
and user profile paths (`C:\Users\<USER>\…`).

## Installation

Open the zip file in Total Commander and confirm the installation.
When updating, make sure `EvtList.lng` is replaced as well.
If an older version left a custom column view, delete the section
`[CustomFields_EvtList]` in `wincmd.ini` (with Total Commander closed).

## Requirements and limitations

- Windows Vista or later. Tested with Windows 11 and Total Commander 11.58 (64-bit).
- The *Security* log is only readable when Total Commander runs as administrator
  or the user account is a member of the local group "Event Log Readers".
  Enter on the line `[Access denied …]` starts Total Commander as administrator in this folder.
- At most `MaxItems=` events per folder. F3 on the line `[Only the newest …]` shows the total in the period.
- Event messages come from Windows in the language of Windows, not of Total Commander.
  Some Microsoft sources provide task categories in English only.
- The action menu works on the event under the cursor, not on a selection.
  Several events can be copied as text files with F5.
- *What happened at the same time?* opens in the default editor for `.txt` files.

## Translations

English, German, Russian, Ukrainian, Danish in `EvtList.lng`.
The Russian, Ukrainian and Danish texts have not yet been reviewed by native speakers;
corrections are welcome. A new language is a new section in `EvtList.lng`,
named after Total Commander's language file (`WCMD_POL.LNG` → `[pol]`).

## Building

MinGW-w64, see `build.bat` in the source package. Sources: `evtlist.cpp` (WFX), `evtsource.cpp` (event log access),
`settings.cpp` (ini and dialog), `lang.cpp` (translations).

## License

MIT. Author: Native2904.
