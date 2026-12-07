# 0067: Android Studio is placed like a JetBrains IDE

- Status: accepted
- Amendment: none
- Amends: 0029
- Answers: —
- Relates to: 0029, 0049, 0051, 0060, 0062
- Date: 2026-12-07

## Context

Android Studio is built on the JetBrains platform, but its bundle id is `com.google.android.studio` and its product
directories are in `~/Library/Application Support/Google/`. Its titles were parsed, but its windows got no
`ide_project` item, not even when the title carried the path, so the windows of all checkouts were places of the
Android Studio app item. The resolver used the generic host for a session in its terminal, which cannot choose between
several windows. The checkout's item then had only windowless sessions, and no Go target (decision 0060).

## Decision

- **appcontext** resolves the project path of an Android Studio window by the JetBrains rules, with
  `Google/AndroidStudio<version>/options/recentProjects.xml` as the project list.
- **The resolver** places a session in Android Studio with the JetBrains join. Its host kind is `jetbrains`.
- In `Google/` only directories that start with `AndroidStudio` are looked into.

## Consequences

- A checkout open in Android Studio has its window as an open place, and Go focuses it.
- A window that names no project, such as a single opened file, stays with the Android Studio app item.
- Focus spans recorded before this change stay with the app item.
