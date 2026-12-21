---
name: dotfiles
description: Use when syncing the bare dotfiles repo ~/.cfg (work tree $HOME, alias `config`, GitHub gameliee/config) - checking if this machine is behind or ahead of GitHub, back-merging main into the machine branch, or handling a merge conflict or a file that blocks the merge.
---

# Dotfiles repo (`~/.cfg`)

`~/.cfg` is a bare git repo whose work tree is the whole home folder: a wrong
command changes the user's real files. `main` on GitHub holds what all machines
share. Each machine has its own branch (`airm3`, `macos`, `linux`) and gets
`main` by a **back-merge**. Shared changes go to `main` by PR. What to track,
per-machine differences, bootstrap: `~/.config/dotconfig/AGENTS.md`.

## Rules

- Run each block whole, as one command (sh, bash or zsh; macOS or Linux). Its
  first line sets `GIT_DIR` and `GIT_WORK_TREE` inside `( )`, so `git` acts on
  `~/.cfg` only there. Elsewhere, type `git --git-dir="$HOME/.cfg" --work-tree="$HOME"`. Do not
  define a function or alias `config` (the user's alias): it breaks their shells.
- `git status` hides untracked files on purpose. Add `-u <folder>` to see some.
- Never `switch`, `checkout <branch>`, `reset --hard`, `clean`, `stash`,
  `push --force`, or commit on `main`: they rewrite or delete files in `$HOME`.
  If one seems needed, suggest it and wait for a clear yes.
- Ask the user first: any push, and which version of a `DIFFERENT` file to keep.

## 1. Check the state (read-only)

```sh
(export GIT_DIR="$HOME/.cfg" GIT_WORK_TREE="$HOME"; git fetch origin --prune && git status -sb &&
echo "--- on main, not here:" && git log --oneline HEAD..origin/main &&
echo "--- here, not on main:" && git log --oneline --no-merges origin/main..HEAD)
```

| You see | Do |
|---|---|
| "on main, not here" is empty, no `behind` in line 1 | Up to date. Stop. |
| "on main, not here" lists commits | Back-merge (section 2). |
| `behind B`: GitHub has commits for this branch that are not here | Ask the user. |
| `ahead A`: commits only here | Push only when the user says so. |
| `M <file>` (uncommitted) that every machine wants | Tell the user. It goes to `main` by PR: a commit here makes the next back-merge conflict. |

## 2. Back-merge `main` (stop at the first step that fails)

**Step 1. Make a backup branch and list the blocker files:** changed or new
files in `$HOME` that the merge writes. `SAME`: the file already equals `main`'s.

```sh
(export GIT_DIR="$HOME/.cfg" GIT_WORK_TREE="$HOME"; cd "$HOME" && M="$HOME/.cfg/merge" &&
B=$(git branch --show-current) && [ -n "$B" ] && [ "$B" != main ] && mkdir -p "$M" &&
N="$B-old-$(git rev-parse --short HEAD)" && git branch -f "$N" && echo "backup branch: $N" ||
{ echo "STOP: no backup branch (on main or a detached HEAD?)."; exit 1; }
git diff --name-only HEAD...origin/main | while IFS= read -r f; do
  { [ -e "$f" ] || [ -L "$f" ]; } && [ -n "$(git status --porcelain -uall --ignored -- "$f")" ] || continue
  if [ -L "$f" ]; then h=$(printf %s "$(readlink "$f")" | git hash-object --stdin); else h=$(git hash-object -- "$f"); fi
  if [ -n "$h" ] && [ "$h" = "$(git rev-parse -q --verify "origin/main:$f")" ]; then echo "SAME $f"; else echo "DIFFERENT $f"; fi
done >| "$M/blockers.txt" && cat "$M/blockers.txt" && echo "($(wc -l < "$M/blockers.txt" | tr -d ' ') blocker files)")
```

For each `DIFFERENT` file, show the user the difference
(`git --git-dir="$HOME/.cfg" show "origin/main:<file>" | command diff - "$HOME/<file>"`)
and ask which to keep: `KEEP` (the local one) or `MAIN` (`main`'s). Record it:
`f=<file> c=<KEEP or MAIN> L="$HOME/.cfg/merge/blockers.txt" && awk -v f="$f" -v c="$c" '$0 == "DIFFERENT " f { $0 = c " " f } 1' "$L" >| "$L.new" && command mv -f "$L.new" "$L"`

**Step 2. Merge.** The block moves each listed file aside into
`~/.cfg/merge/<SAME|KEEP|MAIN>`, merges, then puts back the `KEEP` files (they
show as `M`, as expected). If the merge fails, it undoes it and puts all files
back: tell the user what failed. It never writes over a file in `$HOME`: a
write through a symlink changes the linked file (for example in `~/.zprezto`).

```sh
(export GIT_DIR="$HOME/.cfg" GIT_WORK_TREE="$HOME"; cd "$HOME" && M="$HOME/.cfg/merge" || exit 1
if grep -qvE '^(SAME|KEEP|MAIN) ' "$M/blockers.txt"; then echo "STOP: a line is not SAME, KEEP or MAIN."; exit 1; fi
for k in SAME KEEP MAIN; do [ ! -e "$M/$k" ] || { echo "STOP: $M/$k is from an earlier merge. Ask the user."; exit 1; }; done
ok=1; while read -r k f; do mkdir -p "$M/$k/$(dirname "$f")" && command cp -Pp "$f" "$M/$k/$f" &&
  command rm "${f:?}" || { ok=; break; }; done < "$M/blockers.txt"
rc=0; if [ -n "$ok" ] && git merge --no-edit origin/main; then set -- KEEP
else rc=1; git merge --abort 2>/dev/null; set -- SAME KEEP MAIN; echo "FAILED: merge undone, files put back."; fi
for k; do [ -d "$M/$k" ] || continue; (cd "$M/$k" && find . -type f -o -type l) | while IFS= read -r f; do
  mkdir -p "$(dirname "$HOME/$f")" && command rm -f "$HOME/${f:?}" && command cp -Pp "$M/$k/$f" "$HOME/$f" || exit 1
done && command rm -r "${M:?}/${k:?}" && echo "put back: $k" || exit 1; done; exit $rc)
```

**Step 3. Check the result** right after step 2: `ORIG_HEAD` is this branch
before the merge, until another git command moves it.

```sh
(export GIT_DIR="$HOME/.cfg" GIT_WORK_TREE="$HOME"; cd "$HOME" && M="$HOME/.cfg/merge"
sed -n 's/^SAME //p' "$M/blockers.txt" | while IFS= read -r f; do
  if git diff --quiet origin/main -- "$f"; then echo "same: $f"; else echo "CHANGED: $f"; fi; done
git status -sb
echo "--- differs from main before the merge:"; git diff --stat ORIG_HEAD origin/main
echo "--- differs from main now:"; git diff --stat HEAD origin/main
K=.config/karabiner/karabiner.json; if [ -f "$K" ]; then echo "keyboard_fn count now: $(grep -c keyboard_fn "$K")"
  for r in ORIG_HEAD origin/main; do echo "keyboard_fn count in $r: $(git show "$r:$K" 2>/dev/null | grep -c keyboard_fn)"; done; fi)
```

- All `same`, and "now" lists no file that "before" lacks: clean up with
  `command rm -r "$HOME/.cfg/merge"`.
- Any `CHANGED`: stop and tell the user. Keep `~/.cfg/merge`.
- Report differences that `AGENTS.md` does not record. Ones already in "before"
  do not block the cleanup.
- Karabiner count fell from non-zero to 0: the merge dropped the fn/left-option
  swap. Tell the user. The fix is
  `git --git-dir="$HOME/.cfg" --work-tree="$HOME" checkout origin/main -- .config/karabiner/karabiner.json`.
  Already 0 before the merge: report it, do not change it.
- Push only when the user says so: `git --git-dir="$HOME/.cfg" push origin <branch>`.
  If GitHub refuses it, stop. Never force.
