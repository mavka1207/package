# Package

`package` is a small Flutter package that provides a simple local notes storage layer backed by SQLite (`sqflite`).

It includes:

- A `Note` model with mapping helpers.
- A `NotesDatabase` service for CRUD operations.
- Automatic database initialization in the app documents directory.

## Features

- Create notes
- Read all notes (ordered by newest first)
- Update existing notes by `id`
- Delete one note or clear all notes
- Convert notes to/from `Map<String, dynamic>`

## Installation

Add the package to your `pubspec.yaml`:

```yaml
dependencies:
  note:
    path: ../note
```

Then fetch dependencies:

```bash
flutter pub get
```

## Usage

```dart
import 'package:note/note.dart';

Future<void> notesExample() async {
  final db = NotesDatabase();

  // Create
  final createdId = await db.addNote(
    note: const Note(
      title: 'First note',
      body: 'Hello from SQLite',
      date: '2026-01-01',
    ),
  );

  // Read
  final notes = await db.getAllNotes();

  // Update
  final original = notes.firstWhere((n) => n.id == createdId);
  final updated = original.copyWith(title: 'Updated title');
  await db.updateNote(oldNote: original, newNote: updated);

  // Delete one note
  await db.deleteNote(note: updated);

  // Optional: clear all notes
  // await db.deleteAllNotes();

  await db.close();
}
```

## API overview

### `Note`

Fields:

- `id` (`int?`)
- `title` (`String`)
- `body` (`String`)
- `date` (`String`)

Helpers:

- `copyWith(...)`
- `toMap()`
- `Note.fromMap(...)`

### `NotesDatabase`

Methods:

- `Future<List<Note>> getAllNotes()`
- `Future<int> addNote({required Note note})`
- `Future<int> updateNote({required Note oldNote, required Note newNote})`
- `Future<int> deleteNote({required Note note})`
- `Future<int> deleteAllNotes()`
- `Future close()`

## Notes

- `updateNote` and `deleteNote` require `id` to be non-null and throw `ArgumentError` otherwise.
- The table name is `Note` in database file `secure_notes.db`.

