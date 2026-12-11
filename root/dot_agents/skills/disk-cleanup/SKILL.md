---
name: disk-cleanup
description: Free local disk space on a developer machine after user confirmation. Use when the disk is full or low, or to remove build caches, package caches, Bazel output bases, or stale worktrees.
---

# Disk Cleanup

## Measure first

- Run `df -h /` to get the used and free space.
- Find the large directories with `du -xsk <dir>/* | sort -rn | head`, one level at a time.
  - Start with `~/Library/Caches`, `~/Library/Application Support`, the top-level home directories, and the worktree roots.
  - A scan of the full home directory can take more than 10 minutes. Run large scans in the background with no time limit.
  - Use `-x` to stay on one file system.
- Get cache paths from the tool. Do not assume the default paths.
  - Example: `go env GOCACHE GOMODCACHE`. `GOMODCACHE` is often not `~/go/pkg/mod`.
- Sparse disk images have a large apparent size. Compare the real size with `ls -lsh <file>`, for example for Docker's `Docker.raw`.
- For Docker, load the `docker-cleanup` skill.

## Sort the findings into tiers

1. **Regenerable caches.** Removal only makes the next build, install, or download slower. Recommend these.
2. **Costly to rebuild.** Removal causes full re-downloads or cold builds. Examples are module caches and the Bazel output bases of active workspaces. List these as options.
3. **User data.** Examples are worktrees, main checkouts, browser profiles, and application data in `~/Library/Application Support`. Report these only. Remove items only when the user selects them by name.

Do not touch Docker Desktop's `Docker.raw` or the macOS system directories.

## Regenerable caches

| Cache              | Size check               | Command                        | Tier   |
| ------------------ | ------------------------ | ------------------------------ | ------ |
| Go build cache     | `go env GOCACHE`         | `go clean -cache`              | 1      |
| Go module cache    | `go env GOMODCACHE`      | `go clean -modcache`           | 2      |
| npm                | `~/.npm`                 | `npm cache clean --force`      | 1      |
| pnpm store         | `pnpm store path`        | `pnpm store prune`             | 1      |
| pnpm metadata      | `~/Library/Caches/pnpm`  | `rm -rf ~/Library/Caches/pnpm` | 1      |
| Homebrew           | `brew cleanup -n`        | `brew cleanup --prune=all`     | 1      |
| uv                 | `uv cache dir`           | `uv cache clean`               | 1      |
| pip                | `pip cache dir`          | `pip cache purge`              | 1      |
| Bun                | `~/Library/Caches/bun`   | `bun pm cache rm`              | 1      |
| Bazel output bases | See "Bazel output bases" | See "Bazel output bases"       | 1 or 2 |

- `pnpm store prune` removes only the packages that no project references.
- The Go build cache can grow to tens of GB, although Go trims entries that it did not use for some days.

## Bazel output bases

- Output bases are in `~/Library/Caches/bazel/_bazel_$USER/<hash>` on macOS and in `~/.cache/bazel/_bazel_$USER/<hash>` on Linux.
- Map each output base to its workspace. The `README` file in the output base contains the workspace path.
  - **Orphaned:** the workspace directory does not exist anymore. Tier 1.
  - **Active:** the workspace exists. Tier 2. The next build in that workspace starts from zero.
- Check for a running Bazel server: read `<hash>/server/server.pid.txt` and run `ps -p <pid>`.
  - If a server runs, run `bazel shutdown` in its workspace before removal.
- Remove output bases directly. Do not run `bazel clean --expunge` in each workspace. It starts a server and can download a Bazel version first.
- Bazel makes some files read-only. Run `chmod -R u+w <hash> && rm -rf <hash>`.
- Keep `cache/` (shared repository and disk cache) and `install/` unless the user asks for their removal.
- Removal of large output bases is slow. For example, 60 GB took about 12 minutes. Run it in the background.

This script lists each output base with its size, state, and workspace:

```bash
cd ~/Library/Caches/bazel/_bazel_$USER
for b in */; do
  b=${b%/}
  ws=$(grep -o '/[^ ]*' "$b/README" 2>/dev/null | head -1)
  st=n/a
  if [[ -n $ws ]]; then
    if [[ -d $ws ]]; then st=exists; else st=GONE; fi
  fi
  printf '%s\t%s\t%s\t%s\n' "$(du -xsk "$b" | cut -f1)" "$b" "$st" "$ws"
done | sort -rn
```

## Worktrees

- Never remove a worktree without the user's explicit selection. Worktrees often have uncommitted changes or unpushed branches.
- For each worktree, report the number of changed files, the upstream branch, the number of commits ahead, and the date of the last commit:

```bash
git -C "$w" status --porcelain | wc -l
git -C "$w" rev-parse --abbrev-ref '@{u}'
git -C "$w" rev-list --count '@{u}..HEAD'
git -C "$w" log -1 --format=%cr
```

- Safer candidates have no changes, track a remote branch, and are not ahead of it. Check whether their merge requests are merged before you recommend removal.
- Remove tool-managed worktrees (for example, Orca worktrees) through the tool. Then the tool's state stays consistent.
- A removed worktree leaves an orphaned Bazel output base behind. Include it in the cleanup.

## Get confirmation

- Show a table of the large locations with their sizes.
- Show the exact commands for tier 1 as one block. List the tier 2 and tier 3 items as options.
- Wait for the user's confirmation in chat. If the user requests unattended cleanup, do not wait.

## Run and report

- Record the free space with `df -k /` before and after each batch. Report the freed space for each batch.
- Report the items that you kept and the reason.
- Tell the user which next builds, installs, or downloads become slower.
