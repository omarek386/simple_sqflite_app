<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=210&section=header&text=Simple%20SQFlite%20App&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Flutter%20SQLite%20CRUD%20Notes%20App%20%E2%80%A2%20BLoC%20Cubit&descSize=16&descAlignY=62&descColor=E6F2F2"
    alt="Simple SQFlite App Header Banner"
  />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-SDK-396685?style=for-the-badge&logo=flutter&logoColor=white&labelColor=21384A" alt="Flutter SDK" />
  <img src="https://img.shields.io/badge/Dart-%5E3.6.1-396685?style=for-the-badge&logo=dart&logoColor=white&labelColor=21384A" alt="Dart ^3.6.1" />
  <img src="https://img.shields.io/badge/sqflite-%5E2.4.1-79ADAD?style=for-the-badge&logo=sqlite&logoColor=white&labelColor=21384A" alt="sqflite ^2.4.1" />
  <img src="https://img.shields.io/badge/flutter__bloc-%5E9.0.0-396685?style=for-the-badge&labelColor=21384A" alt="flutter_bloc ^9.0.0" />
  <img src="https://img.shields.io/badge/flutter__screenutil-%5E5.9.3-79ADAD?style=for-the-badge&labelColor=21384A" alt="flutter_screenutil ^5.9.3" />
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#code-review-notes">Code Review</a> •
  <a href="#author">Author</a>
</p>

---

## Overview

**Simple SQFlite App** (Dart package `sqflite_app`) is a lightweight Flutter notes application demonstrating local SQLite persistence using [`sqflite`](https://pub.dev/packages/sqflite) paired with Cubit state management from [`flutter_bloc`](https://pub.dev/packages/flutter_bloc).

The app stores notes locally in an on-device SQLite database (`notes.db`, table `notes` with columns `id`, `title`, and `content`) and provides a single-screen interface (`HomeScreen`) with a modal bottom sheet for creating and updating notes. Responsive spacing and border radii are scaled through [`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil) (`designSize: Size(360, 690)`).

---

## Features

All capabilities listed below are verified directly against the current source files under `lib/`:

- **Create Notes** — Tap the floating `+` button (`MyActionButton`) to open a modal bottom sheet (`showMySheet`) with `Title` and `Content` fields and insert a record into SQLite. Empty inputs default to `'no title'` and `'no content'`.
- **List Stored Notes** — Reads all rows from the `notes` table on startup and renders each note as a rounded card (`NoteCard`) inside a `ListView.builder`.
- **Update Notes** — Tap the edit icon on any `NoteCard` to pre-populate the bottom sheet with that note's title and content, then persist changes by `id`.
- **Delete Notes** — Tap the delete icon on any `NoteCard` to remove that row from SQLite by `id` and refresh the list.
- **Reactive UI States** — `DataBaseCubit` and `BlocBuilder` transition between loading (`CircularProgressIndicator`), loaded list (`DataBaseLoaded`), empty state (`"No notes available"`), and error display (`DataBaseError`).

### Database Operations

| Operation | `DatabaseHelper` Method | `DataBaseCubit` Method | `sqflite` / SQL Execution | Wired in UI? |
| :--- | :--- | :--- | :--- | :---: |
| **Initialize DB** | `initializeDatabase()` / `getDatabase()` | Called lazily via helper | `openDatabase('notes.db', version: 1)` creating `notes(id, title, content)` | Yes (on first query) |
| **Create** | `addNote(NoteModel)` | `addNoteToDatabase()` | `db.insert('notes', note.toMap())` | Yes (`MyActionButton` → `showMySheet`) |
| **Read All** | `getNotes()` | `getAllNotesFromDatabase()` | `db.query('notes')` | Yes (`HomeScreen`) |
| **Update** | `updateNoteContent(NoteModel)` | `updateNoteInDatabase(NoteModel)` | `db.update('notes', note.toMap(), where: 'id = ?', whereArgs: [note.id])` | Yes (`NoteCard` edit icon → `showMySheet`) |
| **Delete One** | `deleteNote(int id)` | `deleteNoteFromDatabase(NoteModel)` | `db.delete('notes', where: 'id = ?', whereArgs: [id])` | Yes (`NoteCard` delete icon) |
| **Delete All** | `deleAllNotes()` | — | `db.execute('DELETE FROM notes')` | No (defined in helper only) |

### Screens & UI Components

| Component | File | Role |
| :--- | :--- | :--- |
| **`HomeScreen`** | `lib/presentation/screens/home_screen.dart` | Only screen in the app. Displays the `"Sqlite CRUD"` `AppBar`, reactive notes list / empty / loading / error states, and floating action button. |
| **`NoteCard`** | `lib/presentation/widgets/note_card.dart` | Renders a single `NoteModel` in a rounded green `ListTile` with edit and delete `IconButton` actions. |
| **`MyActionButton`** | `lib/presentation/widgets/my_action_button.dart` | Circular blue `FloatingActionButton` (`tooltip: 'Add Note'`) that launches the bottom sheet for adding a note. |
| **`showMySheet`** | `lib/presentation/widgets/my_button_sheet.dart` | Modal bottom sheet containing `Title` and `Content` `TextField`s and a configurable submit `ElevatedButton` (`'Add Note'` or `'Update Note'`). |

---

## Tech Stack

Every package below comes directly from `pubspec.yaml` (and `pubspec.lock`):

| Category | Technology / Package | Version Constraint | Role in This Repository |
| :--- | :--- | :--- | :--- |
| **Framework** | Flutter | SDK | Cross-platform UI toolkit |
| **Language** | Dart | `^3.6.1` | Application language |
| **Local Database** | `sqflite` | `^2.4.1` | On-device SQLite database (`notes.db`) |
| **File Paths** | `path` | `^1.9.0` | Joins `getDatabasesPath()` with `notes.db` |
| **State Management** | `bloc` / `flutter_bloc` | `^9.0.0` | `DataBaseCubit`, `BlocProvider`, and `BlocBuilder` |
| **Responsive UI** | `flutter_screenutil` | `^5.9.3` | `ScreenUtilInit` (`360×690`) and `.w` / `.h` / `.r` sizing |
| **Icons** | `cupertino_icons` | `^1.0.8` | Declared in `pubspec.yaml` (Material icons are used in widgets) |
| **Linting (Dev)** | `flutter_lints` | `^5.0.0` | Static analysis rules configured in `analysis_options.yaml` |

---

## Project Structure

```text
simple_sqflite_app/
├── lib/
│   ├── main.dart                                  # Entry point, ScreenUtilInit, MaterialApp & BlocProvider
│   ├── extensions/
│   │   └── navigator.dart                         # BuildContext navigation extension (currently unused)
│   ├── logic/
│   │   ├── data_base_cubit.dart                   # DataBaseCubit: CRUD orchestration & TextEditingControllers
│   │   └── data_base_state.dart                   # Part file defining DataBaseState subclasses
│   ├── models/
│   │   └── note_model.dart                        # NoteModel (id, title, content) + toMap()
│   ├── presentation/
│   │   ├── screens/
│   │   │   └── home_screen.dart                   # Main notes list screen
│   │   └── widgets/
│   │       ├── my_action_button.dart              # FloatingActionButton to add notes
│   │       ├── my_button_sheet.dart               # Modal bottom sheet form (Add / Update Note)
│   │       └── note_card.dart                     # Note ListTile with edit & delete actions
│   └── services/
│       └── Database/
│           └── database_helper.dart               # SQLite open/create & CRUD operations
├── test/
│   └── widget_test.dart                           # Default Flutter counter smoke test template
├── docs/
│   └── code-review.md                             # Detailed, file-by-file technical code review notes
├── android/                                       # Android platform runner & Gradle config
├── ios/                                           # iOS platform runner & Xcode project
├── macos/                                         # macOS platform runner
├── linux/                                         # Linux platform runner (template)
├── windows/                                       # Windows platform runner (template)
├── web/                                           # Web platform files (template)
├── analysis_options.yaml                          # flutter_lints + custom const/final lint rules
├── pubspec.yaml                                   # Package manifest & dependencies
└── pubspec.lock                                   # Locked dependency versions
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** compatible with **Dart SDK `^3.6.1`**
- A configured target device or emulator (**Android**, **iOS**, or **macOS** — see note below)

> [!NOTE]
> `sqflite` (`^2.4.1`) natively supports **Android, iOS, and macOS**. Although Flutter's default `linux/`, `windows/`, and `web/` folders exist in the repository, `sqflite_common_ffi` and `sqflite_common_ffi_web` are not configured in `pubspec.yaml`, so running on Linux, Windows, or Web will fail at database initialization unless an FFI/web factory is added.

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/omarek386/simple_sqflite_app.git
cd simple_sqflite_app

# 2. Install Flutter dependencies
flutter pub get

# 3. Run the application on a connected device or emulator
flutter run
```

### Static Analysis

```bash
flutter analyze
```

---

## Screenshots

Existing application screenshots from the repository:

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc8fbdc6-1005-4f69-8226-512f447d5fad" alt="Home Screen" width="280" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/88462d37-3424-4993-a4ea-30c79527f1ab" alt="Add or Edit Note Bottom Sheet" width="280" />
</p>

<p align="center">
  <sub><strong>Left:</strong> Home Screen &nbsp;•&nbsp; <strong>Right:</strong> Add / Update Note Bottom Sheet</sub>
</p>

---

## Code Review Notes

> [!IMPORTANT]
> The findings below are **factual, read-only observations** based on inspecting every file in `lib/`, `test/`, and `pubspec.yaml`. No application code was modified. For the full line-by-line audit, see [`docs/code-review.md`](docs/code-review.md).

### Summary of Findings

| Area | Current Behavior (Verified in Code) | Key Risks |
| :--- | :--- | :--- |
| **Database Layer** (`database_helper.dart`) | Opens `notes.db` (v1), creates `notes` table via `db.batch()`, and exposes CRUD methods plus unused `deleAllNotes()`. | `batch.commit()` inside `onCreate` is **not `await`ed** (callback is not `async`), risking queries running before table creation completes. `DatabaseHelper` is not a singleton and has no init lock; `getDatabase()` / `initializeDatabase()` / `deleAllNotes()` lack strict return types (`Future<Database>`, `Future<void>`); `db.execute(...)` in `deleAllNotes()` is not awaited; `NoteModel` fields assume non-null `title`/`content` despite nullable SQLite columns. |
| **SQL Safety** | `addNote`, `updateNoteContent`, and `deleteNote` use `sqflite` helpers (`insert`, `update`, `delete`) with parameterized `where: 'id = ?', whereArgs: [...]`. | **No SQL injection vectors** exist in current queries (the only interpolated string is the `static const String tableName = 'notes'`). However, `updateNoteContent` passes nullable `note.id` without a null check, and `deleteNote` / `updateNoteInDatabase` force-unwrap `note.id!`. |
| **Error Handling** | Every `DataBaseCubit` method catches `e` and emits `DataBaseError(e.toString())`, which `HomeScreen` renders directly as plain `Text`. | Raw exception strings are exposed to users with **no retry button** or recovery path; `addNoteToDatabase`, `deleteNoteFromDatabase`, and `getAllNotesFromDatabase` are `void async` (errors/completion cannot be awaited by callers); `Navigator.pop(context)` runs immediately without awaiting DB completion. |
| **State Management** (`data_base_cubit.dart`) | `DataBaseCubit` manages 8 states, directly instantiates `DatabaseHelper()`, and owns two `TextEditingController`s. | `titleController` and `contentController` are **never disposed** (missing `close()` override). `getAllNotesFromDatabase()` is invoked **inside `HomeScreen.build()`** when `state is DataBaseInitial`. Transient states (`DataBaseNoteAdded`, `DataBaseNoteUpdated`, `DataBaseNoteDeleted`) are immediately overwritten by `DataBaseLoading` and never observed by a `BlocListener`. No `isClosed` guard before `emit()` after `await`. |
| **UI, UX & Testing** | Single screen + modal bottom sheet; default Flutter counter test remains in `test/widget_test.dart`. | Dismissing an edit bottom sheet leaves stale text in the shared controllers when tapping `+` to add a new note. `showModalBottomSheet` omits `isScrollControlled: true` and `viewInsets.bottom` padding (risk of keyboard overlap). Deleting a note has no confirmation dialog. `test/widget_test.dart` tests the template counter app and does not cover `HomeScreen` or `DataBaseCubit`. Unused code exists (`deleAllNotes`, `clearState`, `NavigatorExtension`, `cupertino_icons`), and no `LICENSE` file is present in the repository root. |

### Suggested Improvements *(Suggestions Only — Not Applied)*

- **Suggestion (Database Reliability):** Make `onCreate` `async` and `await db.execute(...)` (or `await batch.commit()`), add explicit return types (`Future<Database>`, `Future<void>`), enforce `NOT NULL` constraints (or null-safe `NoteModel.fromMap`), and guard concurrent `getDatabase()` calls with a shared `Future<Database>` or singleton instance.
- **Suggestion (Lifecycle & Architecture):** Override `Future<void> close()` in `DataBaseCubit` to dispose `TextEditingController`s (or move controllers into a `StatefulWidget` for the bottom sheet so state is scoped to the form and automatically cleared on dismiss). Inject `DatabaseHelper` via constructor for testability.
- **Suggestion (State & Side Effects):** Trigger initial loading in `BlocProvider(create: (_) => DataBaseCubit()..getAllNotesFromDatabase())` rather than inside `HomeScreen.build()`. Use `sealed class DataBaseState` for Dart 3 exhaustiveness, guard `emit` with `if (isClosed) return;`, and handle one-shot events/errors via `BlocConsumer` (`SnackBar` + retry button).
- **Suggestion (UX & Cleanup):** Add `isScrollControlled: true` and keyboard inset padding to `showMySheet`, clear controllers when opening the "Add Note" sheet, add a delete confirmation dialog, fix typos (`my_button_sheet.dart`, `opPressed`, `deleAllNotes`, `NoteCard.notes`), remove dead code (`NavigatorExtension`, `clearState`), replace the template `test/widget_test.dart` with real unit/widget tests, and add a `LICENSE` file if open-source licensing is intended.

👉 Read the complete line-referenced breakdown in **[`docs/code-review.md`](docs/code-review.md)**.

---

## Author

<p align="center">
  <strong>Omar Khalifa</strong>
</p>

<p align="center">
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&logo=github&logoColor=white&labelColor=21384A" alt="GitHub" />
  </a>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Website-omarkhalifa.me-79ADAD?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=21384A" alt="Website" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&logo=gmail&logoColor=white&labelColor=21384A" alt="Email" />
  </a>
</p>

<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=110&section=footer&text=Omar%20Khalifa%20%E2%80%A2%20omarkhalifa.me&fontSize=15&fontColor=ffffff&fontAlignY=68"
    alt="Omar Khalifa Footer Banner"
  />
</p>
