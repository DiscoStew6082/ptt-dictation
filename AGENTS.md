# PTT Dictation agent instructions

- Default to dark mode first.
- For Discord/paste-friendly benchmark result displays, put model identity and quantization as text above the table, then keep the table columns focused on metrics such as context, wall time, prompt TPS, and generation TPS.
- Complete authorized implementation with relevant verification and a Git commit before reporting it finished, unless the user explicitly requests uncommitted work. When pushing is authorized, finish the push and verify the remote commit without another continuation prompt. Report the commit hash and push status prominently; identify and finish earlier agent work rather than treating it as unexplained user edits.

## Local installation and pinned shortcuts

- The default permanent executable is `%LOCALAPPDATA%\Programs\PttDictation\PttDictation.exe`. A user may choose any fully qualified local directory with `-InstallDirectory`; preserve that chosen path across updates so shortcuts remain valid.
- For every authorized local app update, validate the intended source/package, publish to a separate staging directory, then run `pwsh -File scripts\Update-LocalApp.ps1 -StagedPath <staging-directory> [-InstallDirectory <existing-install-directory>]`. Never leave the user running a staging, experimental, versioned, or worktree executable.
- Do not publish directly over the live directory, relocate or delete an existing installation, or change its selected destination without explicit user approval to relocate the installation and migrate shortcuts. A successful source build alone is not an installed update.
- The updater checks the package, installs at the selected stable path, verifies all package hashes and one normally launched process with no arguments, and attempts to restore/restart the previous package if installation fails. Report any failed recovery explicitly. It retains a backup and a deployment receipt; these are not alternative launch locations.
- Use `pwsh -File scripts\Update-LocalApp.ps1 -VerifyOnly [-InstallDirectory <existing-install-directory>]` for read-only path/process/hash verification. A missing receipt means deployment was not verified against a receipt; it does not establish when or how the package was installed. UI acceptance remains separate.

## Supported interaction and acceptance evidence

- PTT Dictation is tray-first. Do not use command-line arguments, a second app launch, single-instance activation, direct method calls, or `ToolStripMenuItem.PerformClick()` as acceptance evidence for a tray-menu bug unless the user explicitly asks to test that route.
- For a tray, menu, hotkey, or window defect, reproduce and accept the fix through the user's exact gesture on the canonical live executable. For Settings, right-click the actual PTT Dictation notification-area icon, click **Open Settings**, and verify exactly one visible, responsive Settings window.
- Lower-level tests may support diagnosis, but they do not replace the exact live interaction. Label evidence separately as code-path, layout, deployment, presentation, or user-interaction evidence.
- If available automation cannot perform the exact Windows interaction, report live acceptance as blocked. Finish safe source tests and deployment checks, then request one explicit manual verification. Never substitute a CLI or process/window check and claim the UI defect is fixed.
- Start the interactive app normally. Never use PowerShell `-WindowStyle Hidden` for PTT Dictation. Record the exact launch command and verify there is one canonical process running from the selected stable installation directory recorded in its deployment receipt with no unexpected arguments.
- After a reported regression or a previous failed fix, get a red reproduction before changing code. Test from a clean app restart, then exercise both the first and second **Open Settings** invocation. Compare the working **Session History** tray item with **Open Settings** to isolate menu wiring from form lifetime.
- A successful build, test run, publish, hash comparison, process restart, screenshot, or `MainWindowHandle` check is not proof that the reported interaction works.
- Do not change unrelated timing, launch behavior, or UX while investigating unless the user authorizes it.

## Live Settings acceptance gate

Before saying the tray Settings defect is fixed, verify all of the following or explicitly state which item is blocked:

1. The exact executable path and process identity are known.
2. The app was launched normally, with no hidden-window option or unexpected arguments.
3. The actual notification-area icon was right-clicked.
4. The exact **Open Settings** item was clicked on both the first and second invocation, with exactly one visible, responsive Settings window each time.
5. Any unavailable observation is reported as blocked rather than replaced with proxy evidence.
