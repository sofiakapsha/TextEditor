# Simple Text Editor — Procedural & Structured Programming in C

A console-based text editor implemented in C, built around a linked-list memory model 
with full undo/redo, clipboard, and cursor-based editing support.

## Features

- **Core text operations** — append text, start new lines, print buffer to console.
- **File I/O** — save and load text using file descriptors (`fopen`/`fputs`/`fgets`).
- **Insert by line/index** — insert text at an arbitrary position with memory reallocation 
  and node-based data shifting.
- **Substring search** — finds all occurrences of a pattern across the whole buffer, 
  not just the first match.
- **Delete command** — removes a specified number of symbols starting from a given 
  line/index.
- **Undo / Redo** — multi-step undo/redo (3+ steps) built on a custom history structure 
  that preserves node pointers, including for Cut/Copy/Paste operations.
- **Cut / Copy / Paste** — clipboard logic built on top of existing delete/insert 
  primitives, with safe memory handling during node copying.
- **Insert with replacement mode** — overwrite existing text at a given position.
- **Cursor-based editing** — all major commands (insert, delete, cut/copy/paste) 
  operate relative to a movable cursor.
- **Defensive memory handling** — explicit `NULL` checks, validation of `realloc` 
  results, and cleanup of the undo stack on file load.

## Tech Stack

C (manual memory management, linked lists, dynamic reallocation)

## How to Run

```bash
gcc main.c -o text_editor
./text_editor
```

Use the on-screen numbered menu to choose a command (append, save/load, print, 
insert, search, delete, undo/redo, cut/copy/paste).

## Memory Model

Text is stored as a linked list of lines, each line holding a dynamically allocated 
character buffer terminated by `\0`. Insertions/deletions trigger reallocation and 
data shifting rather than fixed-size arrays, allowing the editor to handle text of 
unbounded length.

## Author

Solo project completed as part of a Procedural & Structured Programming course (CS560).
