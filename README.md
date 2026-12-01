# mehlease

Release tag-scoped `dist/` artifacts to GitHub Releases.

## Build

```sh
mehc build
```

## Test

```sh
mehc test release -v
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
mehlease /path/to/repo v0.82.0 --publish --generate-notes
```

### Key Options

- `-t, --tag <tag>`: Target git tag (defaults to latest semver tag).
- `-r, --repo <owner/repo>`: GitHub `owner/repo` (defaults to `git remote get-url origin`).
- `-d, --dir <path>`: Artifacts directory (default: `dist`).
- `-T, --tui`: Interactive TUI tag picker (with non-TTY fallback).
- `--draft` / `--publish`: Create/keep as draft (default) or publish (`draft: false`).
- `--prerelease`: Mark as prerelease (otherwise auto-detected from `-rc`, `-alpha`, `-beta`, `-dev`, `-test`, `-experimental`, etc.).
- `--title`, `--notes`, `--notes-file`, `--generate-notes`: Release metadata.
- `-y, --yes`, `-f, --force`: Skip confirmation prompts.
- `--dry-run`: Preview matched/ignored files and checksums without modifying GitHub.
- `--no-checksums`: Skip generating `checksums-<tag>.txt` (uploaded as `checksums.txt`).

## Install

```sh
mehc install --prefix /usr/local
```
