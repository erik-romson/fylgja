# 0068: An IDE window that names no project gets the one that is left

- Status: accepted
- Amendment: none
- Amends: 0029, 0067
- Answers: —
- Relates to: 0029, 0049, 0060, 0062, 0065, 0067
- Date: 2026-12-07

## Context

An Android Studio window can show a file name where the project name belongs (`gradle.properties – gradle.properties`),
for days. No rule on that title alone finds the project, so the workspace was labelled by the app and a title word, and
the session in the window's terminal had no window and no Go. The other windows of the IDE carried their paths, and
`recentProjects.xml` listed one more `opened` project than those.

The store also shows what else an IDE opens: dialogs (`Conflicts`, `Push Commits to …`), detached editors and windows
without a title have no ` – ` part, but the settings dialog is titled `Settings – <project>`.

## Decision

- **appcontext** compares all windows of one IDE. When one `opened` project and one window are left, the window gets
  that project: `ide_project` with `via` `elimination`, at `medium`.
- **A project is left** when no window resolved to it and no title shows one of its names. A name that several projects
  share takes all of them, so a shared name never frees a project.
- **A window is left** when its title names no project and has a file (or console) part. `Settings – …` and
  `Preferences – …` are excluded. Dialogs, detached editors and untitled windows therefore neither get a project nor
  make the answer ambiguous.
- **The window must be older than the file.** `recentProjects.xml` is saved late (decision 0062): on the daily store
  one IDE's file was 25 days old and still listed a closed project as `opened`. A window that was open when the file
  was saved has its project among the `opened` ones, so when one is free, it is that one. A newer window is not linked.
  The window's age is the start of its first `windows_snapshot` interval with the same process id.
- **The link holds** while the window shows the same project name, the project is `opened`, and no other window names
  it. A window that opens or closes next to it does not change it.
- **The resolver** does not repeat the rule. When no title matches the session's project, the JetBrains join takes the
  window whose context item says `elimination` for that project: `parent-chain+project-path` at `medium`. Other context
  paths are not used, because some are a guess between checkouts with one name.

## Consequences

- `medium` and `low` give the same label and the same Go; the confidence only orders context items and is shown.
- An odd-titled window opened after the last save stays unlinked until the IDE saves the file again.
- A project closed since the last save is still free, so it can make the answer ambiguous, but not wrong.
- With the appcontext collector off, a session is not placed by elimination.
- A session is placed by the first resolver refresh after the context item arrives, at most one maintenance tick later.
