# 0-shell — Minimal Unix-like Shell in Rust

A minimalist Unix-like shell written in **Rust**, built as part of the **Zone01 Oujda** “0-shell” project.
It implements a small set of core Unix commands **from scratch** (without calling external binaries like `bash`, `sh`, `ls`, etc.).

Inspired by lightweight toolsets like **BusyBox**, this project focuses on Unix-like behaviors: reading commands in a loop, parsing input, interacting with the filesystem, and handling errors robustly.

---

## Core Requirements
Your shell must:

- Display a prompt: **`$ `**
- Read user input, parse it, and execute commands
- Return to the prompt **only after** command execution finishes
- Handle **Ctrl+D (EOF)** gracefully to exit
- If a command is unrecognized, print:

```txt
Command '<name>' not found
```

### Constraints
- No piping (`|`), redirection (`>`, `<`), globbing (`*`), etc. (basic syntax only)
- Do **not** spawn external binaries or rely on an existing shell
- Behavior should follow Unix conventions as much as possible

---

## Implemented Commands
This repository implements (or is structured to implement) these commands:

- `cd`
- `ls` (supports: `-l`, `-a`, `-F`)
- `cat`
- `cp`
- `mv`
- `rm` (supports: `-r`)
- `mkdir`
- `clear`
- `exit`

> Some implementations also include `echo` / `pwd`. If you added them, document them here too.

---

## Project Structure

```txt
shell/
├── src/
│   ├── main.rs
│   ├── commands/
│   │   ├── mod.rs
│   │   ├── cat.rs
│   │   ├── cd.rs
│   │   ├── clear.rs
│   │   ├── cp.rs
│   │   ├── ls.rs
│   │   ├── mkdir.rs
│   │   ├── mv.rs
│   │   └── rm.rs
│   ├── parsing/
│   │   ├── mod.rs
│   │   └── split_save.rs
│   └── variables/
│       ├── mod.rs
│       └── var.rs
├── Cargo.toml
├── Cargo.lock
├── Readme.md
└── .gitignore
```

### Folder Overview

- **`src/main.rs`**  
  Shell entry point: prompt loop, reading stdin, dispatching commands.

- **`src/commands/`**  
  Each built-in command is implemented here as a Rust module (e.g., `ls`, `cd`, `rm`, etc.).

- **`src/parsing/`**  
  Parsing utilities used to tokenize and safely split user input (handles spaces and basic quoting depending on your implementation).

- **`src/variables/`**  
  Variable handling (environment-like variables, `$NAME` expansion, or internal state).  
  This is especially useful if you implemented bonus features around environment variables.

---

## Build & Run

### 1) Build
From the `shell/` directory:

```bash
cargo build
```

### 2) Run
```bash
cargo run
```

Or run the compiled binary:

```bash
./target/debug/shell
```

> If your binary name differs, check `Cargo.toml` or `target/debug/`.

---

## Usage Examples

```txt
student$ cargo run
$ cd dev
$ ls -l
total 0
drwxr-xr-x  2 user user 4096 Feb 10 10:00 src
$ cat file.txt
Hello There
$ something
Command 'something' not found
$ exit
student$
```

---

## Command Notes (Behavior)

### `cd`
- Changes the current working directory
- Typical behavior:
  - `cd <path>` moves into a directory
  - `cd` may default to `$HOME` (if you implemented it)

### `ls` (`-l`, `-a`, `-F`)
- `-a`: show hidden files
- `-l`: long listing format (permissions, size, etc. depending on your implementation)
- `-F`: append indicators like `/` for directories (and others if implemented)

### `rm` (`-r`)
- Removes files
- With `-r`, removes directories recursively

### `cp`, `mv`, `mkdir`, `cat`, `clear`, `exit`
- Implemented using filesystem operations and standard Rust APIs / OS interactions
- Must not call external commands

---

## Error Handling
The shell aims to be stable:
- Invalid paths, missing files, permission issues, and bad flags are handled gracefully
- The shell should keep running unless:
  - `exit` is called, or
  - Ctrl+D (EOF) is received

---


