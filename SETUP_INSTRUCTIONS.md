# Session 19 — What We Build Today (Live, Nothing Pre-Made)

This is the verbal guide for what gets typed live in the terminal today. No commands below
have been run yet — the instructor types every one of them live, exactly as scripted in the
Instructor Guide. Never paste. Always type.

## ════ PART 1 — TODO: close the Session 06 gap (branch, clone, pull, fetch) ════
- `git init` this folder as a repo, commit `README.md` + `TeamNotes.md` on `main`.
- Create a GitHub repo, `git remote add origin`, `git push -u origin main`.
- Demonstrate `git branch`, `git checkout -b` / `git switch -c`, `git clone` (into a second
  local folder simulating a teammate), `git pull`, `git fetch` (and how it differs from pull).

## ════ PART 2 — TODO: merge + merge conflicts, live ════
- Create branch `sara/update-standup` — edit the "Open Questions" line in `TeamNotes.md`.
- Create branch `omar/update-standup` (from the SAME starting commit) — edit the SAME line
  in `TeamNotes.md` differently.
- Merge `sara/update-standup` into `main` first (clean fast-forward or 3-way merge — no conflict).
- Merge `omar/update-standup` into `main` second — THIS is where the conflict happens (both
  branches touched the same line since the common ancestor).
- Show the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) live, resolve by hand, `git add`,
  `git commit` to complete the merge.

## ════ PART 3 — TODO: Pull Request + code review, on GitHub.com ════
- Push a new branch `feature/faq-section` with one clean addition to `TeamNotes.md`.
- Open a Pull Request on GitHub.com comparing `feature/faq-section` → `main`.
- Add a review comment, request a change, push a fix commit to the same branch (PR updates
  automatically), approve, merge (discuss squash vs merge commit), delete the branch.

## ════ PART 4 — TODO: branching strategies, tagging, stashing ════
- No new commits here — this is a discussion + a couple of quick live demos:
  `git tag v1.0.0 -m "First release"`, `git push origin v1.0.0`.
  `git stash` mid-edit, switch branches, come back, `git stash pop`.

## ════ PART 5 — TODO: guided practice — team merge conflict + first PR review ════
- Students repeat Part 2's conflict scenario themselves in pairs (or solo with two local
  clones), then repeat Part 3's PR flow on their own repo, reviewing a partner's PR.

## ════ End of session ════
- Type: `git log --oneline --graph --all` to see the whole branch/merge history built today.
