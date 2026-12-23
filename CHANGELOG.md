# EvtList – Version history

## 0.9.4

- **Jump from StartupLens:** "Show in EvtList" in StartupLens (2.0 or later) opens All Logs\System with the cursor on exactly the event that explains why a service failed. This needs EvtList 0.9.4 or later.
- **The event is always there:** it is listed even if it is older than the period set for the folder, or beyond the limit `MaxItems`. It stays in the list as long as Total Commander is running.
- Readme files updated in all five languages.

## 0.9.3 (2026-12-13)

- **New folder Task History:** shows what scheduled tasks did (started, completed, failed), read from the Task Scheduler log. `Task History\<task path>\` shows a single task, without a time limit.
- Windows keeps this history off by default. EvtList shows a note line in that case; Enter on it switches the history on (administrator rights).
- **English folder names work in every language**, so other plugins and buttons can jump into EvtList. TaskPlan uses this to jump from a task to its history.
- Readme files as HTML in five languages, together with the settings reference.
- Source package with `build.bat` for MinGW-w64.
- When updating, replace `EvtList.lng` as well.

## 0.9.2 (2026-12-03)

- New: open the Security log as administrator directly from Total Commander (UAC prompt).
- New: automatic refresh, 30 seconds to 1 hour.
- New: quick access to `EvtList.ini`.
- New: information and shield icons for the note and access-denied lines.
- New default columns: Name, Date and Time, Level, Event ID, Note.
- Clearer name for the Security folder in the settings.
- Fixed: F3 now stays with the selected event.
- Fixed: access to the line `[Only the newest …]`; clearer event counts.
- Fixed: duplicate event details and a wrong label in the settings.

## 0.9.1 (2026-11-27)

- **Folders renamed:** "Problems" is now "Errors". All Logs uses the names of Windows (Application, System, Security), and so do the event levels.
- **Names that fit the folder:** the meaning in Errors and Restarts & Crashes, the program in Program Crashes, the source in All Logs. Equal names are numbered `[2]`, `[3]`.
- **New column Note** with extra information for each folder.
- Planned shutdowns show the user, the type and the program that triggered them.
- **Faster:** large folders open instantly when you return to them, and the list flickers less.
- Fixed: opening the zip in Total Commander starts the installation again.

## 0.7.8 (2026-10-02)

- Alt+Enter works as expected.
- Settings dialog without scroll bars.
- Code streamlined.

## 0.7.4 (2026-10-01)

- First public version.
