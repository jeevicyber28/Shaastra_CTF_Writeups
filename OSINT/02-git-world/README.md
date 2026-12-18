# #02 [OSINT] Git World

- **Points:** 50 | **Solves:** 469
- **Target / Artifact:** small_folder.zip
- **Flag:** `Shaastra{m@ster_!n_g1t_commit}`

![Challenge Card](../../assets/02-git-world-card.png)

### 1. Initial Inspection
Unzipping `small_folder.zip` shows only `msg.txt` in the working directory. Running `git branch -a -vv` and `git log --all --graph --decorate --oneline --stat` reveals 11 commits across two branches (`master` and `side`).

### 2. Recovering All Three Fragments
1. **Fragment 1 (Deleted line in Commit 7):** Historical commit `9033644` added `Here is the flag for you: Shaastra{m@` to `msg.txt`, later removed in commit 8.
2. **Fragment 2 (Commit 4 Author Metadata):** Commit `5f1fc36` added a decoy line pointing to commit metadata; inspecting with `git show` reveals author name `ster_!n <ster--n@gitworld.example>`, yielding `ster_!n`.
3. **Fragment 3 (Side Branch File):** `git log --all` reveals commit `f1d52f5` on branch `side` introducing `flag.txt` with `_g1t_commit}`.

### 3. Reconstruction & Takeaway
Concatenating all three pieces yields `Shaastra{m@ster_!n_g1t_commit}`. Always inspect `--all` branches, commit history, and author/committer metadata in Git investigations.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/02-git-world-walkthrough-1.png)
