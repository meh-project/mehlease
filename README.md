# mehlease

Release tag-scoped `dist/` artifacts to GitHub Releases.

## Build

```sh
mehc build
```

## Test

```sh
mehc test release -v
mehc test tui -v
mehc test gitmeh -v
```

## Usage

```sh
mehlease [options] [tag]
mehlease [options] <repo-path> <tag>
```

### Examples

```sh
# Dry-run using the latest semver tag in the current repository
mehlease --dry-run

# Interactive TUI tag picker
mehlease --tui

# Release a specific tag from another repository directory
mehlease /path/to/repo v0.82.0 --generate-notes
```

### Key Options

- `-V, --version`: Print version and exit.
- `-C, --repo-path <path>`: Path to git repository (default: `.`).
- `-r, --repo <owner/repo>`: GitHub `owner/repo` (defaults to `origin` remote).
- `-d, --dir <path>`: Artifacts directory relative to repo path (default: `dist`).
- `-T, --tui`: Interactive TUI tag picker (with non-TTY fallback).
- `--draft`: Create or keep release as a draft (default: published).
- `--prerelease` / `--no-prerelease`: Explicitly mark as prerelease or stable (otherwise auto-detected from `-rc`, `-alpha`, `-beta`, `-dev`, `-test`, `-experimental`, etc.).
- `--title`, `--notes`, `--notes-file`, `--generate-notes`: Release metadata.
- `-y, --yes`, `-f, --force`: Skip confirmation prompts (required for non-interactive stdin).
- `--dry-run`: Preview matched/ignored files and checksums without modifying GitHub.
- `--no-checksums`: Skip generating `checksums-<tag>.txt` (uploaded as `checksums.txt`).
- `-j, --jobs <n>`: Concurrent asset uploads (1–8, default: 4).

## Install

```sh
mehc install --prefix /usr/local
```
