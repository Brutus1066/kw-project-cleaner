# KW Project Cleaner

## Purpose

Safely remove common build artifacts, cache folders, and junk files from development projects. The tool recursively scans a directory, identifies predefined targets (like `__pycache__`, `node_modules`, `.DS_Store`, etc.), and deletes them. Supports dry-run mode to preview changes before deletion, and provides size estimates for targets found.

## Requirements

- Python 3.10+
- Windows or Linux
- No external dependencies

## Quick Start

```bash
python kw_project_cleaner.py C:\Projects\MyApp --dry-run
```

## Usage

```bash
python kw_project_cleaner.py <path> [options]
```

### Options

- `path` - Directory to clean (required, positional)
- `--dry-run` - Show what would be deleted without removing anything
- `--verbose` - Print detailed operations and progress
- `--version` - Show tool version and exit

## Output

The tool prints a summary of found targets, deletion results, and optional size estimates:

```text
Found 3 folder(s) and 2 file(s) to clean
Approximate size: 145.32 MB

Deleted 3 folder(s)
Deleted 2 file(s)

=== Cleanup complete ===
```

In dry-run mode, messages are prefixed with `[DRY-RUN]`:

```text
=== DRY RUN MODE - No files will be deleted ===

[DRY-RUN] Would delete 3 folder(s)
[DRY-RUN] Would delete 2 file(s)

=== Dry run complete - No changes made ===
```

## Safety Notes

- **Predefined targets only**: The tool only deletes specific, hardcoded folder and file names; source files and custom folders are never touched
- **Dry-run recommended**: Always run with `--dry-run` first to verify what will be deleted
- **Recursive scanning**: The tool scans all subdirectories, but only deletes known targets
- **Symlinks not followed**: Symbolic links are skipped and not followed
- **Error tolerance**: Permission errors are logged to stderr; processing continues with remaining targets
- **No root deletion**: The tool will not delete the root directory itself, only its contents

## Targets

### Folders

- `__pycache__` - Python bytecode cache
- `node_modules` - Node.js dependencies
- `bin` - Build binaries
- `obj` - Object files
- `.vs` - Visual Studio cache
- `.idea` - JetBrains IDE cache
- `dist` - Distribution builds
- `build` - Build output

### Files

- `.DS_Store` - macOS folder metadata
- `Thumbs.db` - Windows thumbnail cache

## Examples

### Dry-run (preview changes without deleting)

```bash
python kw_project_cleaner.py C:\Projects\MyApp --dry-run
```

### Clean a project

```bash
python kw_project_cleaner.py C:\Projects\MyApp
```

### Clean with verbose output

```bash
python kw_project_cleaner.py C:\Projects\MyApp --verbose
```

### Clean with dry-run and verbose output

```bash
python kw_project_cleaner.py C:\Projects\MyApp --dry-run --verbose
```

### Clean current directory

```bash
python kw_project_cleaner.py . --dry-run
```

### Clean multiple projects (run command for each)

```bash
python kw_project_cleaner.py C:\Projects\Project1 --dry-run
python kw_project_cleaner.py C:\Projects\Project2 --dry-run
```
