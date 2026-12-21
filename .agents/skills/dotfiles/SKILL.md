---
name: dotfiles
description: Use when syncing the bare dotfiles repo ~/.cfg (work tree $HOME, alias `config`, GitHub gameliee/config) - checking if this machine is behind or ahead of GitHub, back-merging main into the machine branch, or handling a merge conflict or a file that blocks the merge.
---

# Dotfiles repo (`~/.cfg`)

`~/.cfg` is a bare git repo. Its work tree is the whole home folder, so a
wrong command changes the user's real files.

- `main` on GitHub holds what every machine shares.
- Each machine sits on its own branch (for example `airm3`, `macos`, `linux`).
- Shared changes go **up** to `main` by PR. A machine gets them by a
  **back-merge** of `main` into its branch.
- What to track, per-machine differences, bootstrap:
  `~/.config/dotconfig/AGENTS.md`.

## How to run the commands

- Type the full form `git --git-dir="$HOME/.cfg" --work-tree="$HOME" ...`,
  as in the blocks below. Humans use the alias `config` for this, but your
  shell may not have it. Do not define a function or alias named `config`:
  that breaks bash and zsh where the alias exists.
- Run each block as one shell command. The blocks work in sh, bash and zsh,
  on macOS and Linux.
- `git status` does not show new (untracked) files. This is on purpose
  (`status.showUntrackedFiles=no`). To see new files in one folder:
  `git --git-dir="$HOME/.cfg" --work-tree="$HOME" status -u <folder>`.

## Never

- Never `switch` or `checkout <branch>` in `~/.cfg`. It rewrites `$HOME`.
- Never `reset --hard`, `clean`, `stash` or `push --force` in `~/.cfg`.
  `clean` deletes every untracked file in `$HOME`. If you think a reset or a
  force push is needed, suggest it to the user and wait for a clear yes.
- Never commit on `main` in `~/.cfg`.

## Ask the user first

- Any push to GitHub.
- Which version to keep for a blocker file that is `DIFFERENT` (section 3).
- An action not in this file that would overwrite or discard tracked content
  the user did not ask about.

Do not ask again for choices the user already made, or for the mechanical
steps that follow from them (moving blockers aside, saving and restoring the
chosen version, cleaning up after a verified merge).

## 1. Check the state (read-only)

```sh
cd "$HOME" &&
git --git-dir="$HOME/.cfg" --work-tree="$HOME" fetch origin --prune &&
git --git-dir="$HOME/.cfg" --work-tree="$HOME" status -sb &&
echo "--- on main, not here:" &&
git --git-dir="$HOME/.cfg" --work-tree="$HOME" log --oneline HEAD..origin/main &&
echo "--- here, not on main:" &&
git --git-dir="$HOME/.cfg" --work-tree="$HOME" log --oneline --no-merges origin/main..HEAD
```

How to read it:

- First line `## <branch>...origin/<branch> [ahead A, behind B]`.
  `ahead A`: A commits only on this machine. `behind B`: B commits only on
  the GitHub copy of this branch.
- `M <file>`: a tracked file with changes that are not committed.

## 2. Decide

| You see | Do |
|---|---|
| "on main, not here" is empty, no `behind` | Up to date. Stop. |
| "on main, not here" lists commits | Back-merge `main` (section 3). |
| `behind B` on this branch | GitHub has commits for this machine that are not here. Ask the user. |
| `ahead A` | Commits only here. Push only when the user says so. |
| `M` file that every machine wants | Tell the user. Do not commit it here: it goes to `main` by PR. A commit here makes this branch and `main` drift apart, and the next back-merge conflicts. |

## 3. Back-merge (bring `main` into this machine)

Do the steps in order. Stop at the first step that fails.

**Step 1. Make a backup branch.**

```sh
B=$(git --git-dir="$HOME/.cfg" branch --show-current) &&
H=$(git --git-dir="$HOME/.cfg" rev-parse --short HEAD) &&
[ -n "$B" ] && [ "$B" != main ] &&
{ git --git-dir="$HOME/.cfg" rev-parse -q --verify "refs/heads/$B-old-$H" >/dev/null ||
  git --git-dir="$HOME/.cfg" branch "$B-old-$H"; } &&
echo "$B-old-$H" > "$HOME/.cfg/merge-pre-branch" &&
echo "backup branch: $B-old-$H"
```

**Step 2. Find the blocker files.** Git stops a merge when a file that the
merge writes is changed or new in `$HOME`. This block lists them in
`~/.cfg/merge-blockers.txt`.

```sh
cd "$HOME" && L="$HOME/.cfg/merge-blockers.txt" &&
git --git-dir="$HOME/.cfg" --work-tree="$HOME" diff --name-only HEAD...origin/main |
while IFS= read -r f; do
  [ -e "$f" ] || [ -L "$f" ] || continue
  if git --git-dir="$HOME/.cfg" --work-tree="$HOME" ls-files --error-unmatch -- "$f" >/dev/null 2>&1 &&
     git --git-dir="$HOME/.cfg" --work-tree="$HOME" diff --quiet HEAD -- "$f"; then continue; fi
  mode=$(git --git-dir="$HOME/.cfg" ls-tree origin/main -- "$f" | cut -d' ' -f1)
  if [ "$mode" = 120000 ] && [ -L "$f" ]; then
    if [ "$(readlink "$f")" = "$(git --git-dir="$HOME/.cfg" cat-file -p "origin/main:$f")" ]
    then echo "SAME $f"; else echo "DIFFERENT $f"; fi
  elif [ "$mode" != 120000 ] && [ ! -L "$f" ] &&
       git --git-dir="$HOME/.cfg" show "origin/main:$f" 2>/dev/null | cmp -s - "$f"
  then echo "SAME $f"; else echo "DIFFERENT $f"; fi
done > "$L"; cat "$L"; echo "($(wc -l < "$L" | tr -d ' ') blocker files)"
```

- `0 blocker files`: go to step 4.
- Any `DIFFERENT` line: stop. Show the user the difference, then ask which
  version to keep:
  `git --git-dir="$HOME/.cfg" show "origin/main:<file>" | diff - "$HOME/<file>"`
  After the user picks, resolve each `DIFFERENT` file with the matching
  block below, re-run this step, then continue from the new list.
- Only `SAME` lines: go to step 3.

**Resolve a `DIFFERENT` file.** Set `f` to its path and use the block for the
version the user chose.

Keep `main`'s version (the local copy is discarded):

```sh
f=<file> &&
if [ "$(git --git-dir="$HOME/.cfg" ls-tree origin/main -- "$f" | cut -d' ' -f1)" = 120000 ]; then
  command rm -f "$HOME/$f" &&
  ln -s "$(git --git-dir="$HOME/.cfg" cat-file -p "origin/main:$f")" "$HOME/$f"
else
  git --git-dir="$HOME/.cfg" show "origin/main:$f" > "$HOME/$f"
fi && echo "took main's version: $f"
```

Keep the local version:

```sh
f=<file> && SAVE="$HOME/.cfg/merge-keep-local/$f" &&
mkdir -p "$(dirname "$SAVE")" &&
command cp -Pp "$HOME/$f" "$SAVE" &&
if [ -L "$SAVE" ]; then [ "$(readlink "$SAVE")" = "$(readlink "$HOME/$f")" ]
else cmp -s "$HOME/$f" "$SAVE"; fi &&
command rm "$HOME/$f" && echo "saved local copy: $SAVE (restore after the merge)"
```

A copied symlink can be dangling inside `~/.cfg/merge-keep-local`; compare
its `readlink` target, not the file it points to. Remember each file you
saved.

After Step 4, restore each saved local file:

```sh
f=<file> && SAVE="$HOME/.cfg/merge-keep-local/$f" &&
if [ -L "$SAVE" ]; then
  command rm -f "$HOME/$f" && command cp -Pp "$SAVE" "$HOME/$f"
else
  command cp -p "$SAVE" "$HOME/$f"
fi && echo "restored local version: $f"
```

Then remove `~/.cfg/merge-keep-local`. A restored local file shows as `M` in
`git status`; that is expected: the user chose to keep it uncommitted.

**Step 3. Move the `SAME` files aside.** They already equal `main`, so the
merge writes back the same bytes. Copies go to `~/.cfg/merge-backup`.

```sh
cd "$HOME" && L="$HOME/.cfg/merge-blockers.txt" && BK="$HOME/.cfg/merge-backup" &&
if grep -q '^DIFFERENT ' "$L"; then echo "STOP: DIFFERENT files. Ask the user."; false
elif [ -e "$BK" ]; then echo "STOP: $BK exists from an earlier merge. Ask the user."; false
else sed -n 's/^SAME //p' "$L" | while IFS= read -r f; do
  mkdir -p "$BK/$(dirname "$f")" && command cp -Pp "$f" "$BK/$f" && command rm "$f" && echo "moved aside: $f"
done; fi
```

**Step 4. Merge.**

```sh
git --git-dir="$HOME/.cfg" --work-tree="$HOME" merge --no-edit origin/main
```

If the merge fails (conflict, or "would be overwritten"): undo it and put the
files back, then tell the user what failed.

```sh
git --git-dir="$HOME/.cfg" --work-tree="$HOME" merge --abort 2>/dev/null
[ -d "$HOME/.cfg/merge-backup" ] && command cp -RPp "$HOME/.cfg/merge-backup/." "$HOME/" &&
command rm -r "$HOME/.cfg/merge-backup" && echo "files put back"
command rm -f "$HOME/.cfg/merge-pre-branch"
```

**Step 5. Check the result.**

```sh
cd "$HOME" && BK="$HOME/.cfg/merge-backup" && PRE=$(cat "$HOME/.cfg/merge-pre-branch" 2>/dev/null) &&
if [ -d "$BK" ]; then (cd "$BK" && find . \( -type f -o -type l \)) | while IFS= read -r f; do
  if [ -L "$BK/$f" ] || [ -L "$HOME/$f" ]; then
    if [ -L "$BK/$f" ] && [ -L "$HOME/$f" ] &&
       [ "$(readlink "$BK/$f")" = "$(readlink "$HOME/$f")" ]
    then echo "same: $f"; else echo "CHANGED: $f"; fi
  elif cmp -s "$BK/$f" "$HOME/$f"; then echo "same: $f"; else echo "CHANGED: $f"; fi
done; fi
git --git-dir="$HOME/.cfg" --work-tree="$HOME" status -sb
echo "--- divergences before the merge (baseline, for comparison):"
[ -n "$PRE" ] && git --git-dir="$HOME/.cfg" diff --stat "$PRE" origin/main
echo "--- divergences after the merge (informational; pre-existing ones stay):"
git --git-dir="$HOME/.cfg" --work-tree="$HOME" diff --stat HEAD origin/main
K=.config/karabiner/karabiner.json
if [ -f "$K" ]; then
  NOW=$(grep -c keyboard_fn "$K" || true)
  BEFORE=$NOW
  [ -n "$PRE" ] && BEFORE=$(git --git-dir="$HOME/.cfg" show "$PRE:$K" 2>/dev/null | grep -c keyboard_fn || true)
  MAIN=$(git --git-dir="$HOME/.cfg" show "origin/main:$K" 2>/dev/null | grep -c keyboard_fn || true)
  echo "karabiner keyboard_fn count: $NOW (before merge: $BEFORE; main: $MAIN)"
fi
```

- All `same`, and no new divergence files (the after list adds no file absent
  from the before list): remove the state files.
  `command rm -r "$HOME/.cfg/merge-backup" "$HOME/.cfg/merge-blockers.txt" "$HOME/.cfg/merge-pre-branch"`
- Any `CHANGED` line: stop and tell the user. Keep the backup.
- Divergences not recorded in `AGENTS.md`: report them. Pre-existing ones do
  not block the merge and are not a reason to keep the backup files.
- Karabiner count fell from non-zero before the merge to 0: the merge
  dropped the fn/left-option swap. Tell the user. The fix is
  `git --git-dir="$HOME/.cfg" --work-tree="$HOME" checkout origin/main -- .config/karabiner/karabiner.json`
  A count already 0 before the merge is a pre-existing machine divergence:
  report it and do not overwrite without asking.
- Push this branch to GitHub only when the user says so:
  `git --git-dir="$HOME/.cfg" push origin <branch>`. If GitHub refuses it,
  stop. Never force.
