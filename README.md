\# Git \& GitHub Foundation — Hands-on Learning Project



A practical, step-by-step Git and GitHub learning project documenting my journey from installing Git to managing repositories, understanding Git internals, working with branches, resolving merge conflicts, recovering deleted commits, and publishing a complete repository to GitHub.



This repository was built through hands-on practice rather than simply following theoretical examples.



\---



\## 1. Project Overview



\*\*Project Name:\*\* my-notes  

\*\*Platform:\*\* Windows 11  

\*\*Version Control:\*\* Git  

\*\*Remote Platform:\*\* GitHub  

\*\*Terminal:\*\* Git Bash (MINGW64/UCRT64)  

\*\*Default Branch:\*\* main  

\*\*Repository Visibility:\*\* Public  

\*\*GitHub Username:\*\* Anish7718



\### Repository Location



Local repository:



```text

E:\\GitProjects\\my-notes

```



Git installation:



```text

C:\\Program Files\\Git

```



GitHub repository:



https://github.com/Anish7718/my-notes



\---



\## 2. Project Objectives



The primary objective was to understand Git and GitHub from the ground up through practical implementation.



The learning objectives included:



\- Understanding distributed version control.

\- Installing and configuring Git on Windows.

\- Initializing local repositories.

\- Understanding Git's internal object architecture.

\- Tracking files through staging and commits.

\- Understanding branches and parallel development.

\- Creating and resolving merge conflicts.

\- Comparing file changes using Git Diff.

\- Temporarily saving changes using Git Stash.

\- Creating lightweight and annotated tags.

\- Understanding Git Merge and Rebase.

\- Recovering deleted branch commits using Git Reflog.

\- Configuring SSH authentication.

\- Connecting a local repository to GitHub.

\- Publishing branches, commits, and tags to a remote repository.



\---



\# 3. Git Installation and Initial Configuration



Git was installed on Windows using the official Git for Windows installer.



\### Verify Git Installation



```bash

git --version

```



Verified version:



```text

git version 2.56.1.windows.2

```



\### Configure Git Identity



```bash

git config --global user.name "Anish Kumar"



git config --global user.email "anishchandel16@gmail.com"

```



\### Configure VS Code as Default Editor



```bash

git config --global core.editor "code --wait"

```



\### Verify Global Configuration



```bash

git config --global --list

```



The configuration includes:



\- User name

\- User email

\- Default Git editor



These details are associated with commits created by the user.



\---



\# 4. Repository Structure



The repository is organized as follows:



```text

my-notes/

│

├── .git/

│

├── notes.txt

├── todos.txt

├── goals.txt

├── progress.txt

└── scratch.txt

```



\### File Descriptions



| File | Purpose |

|---|---|

| notes.txt | Daily learning notes |

| todos.txt | Learning tasks and completion status |

| goals.txt | Project learning objectives |

| progress.txt | Learning progress record |

| scratch.txt | Recovered experimental notes |



The `.git` directory contains Git's internal repository data, including objects, references, configuration, and other metadata.



\---



\# 5. Part 1 — Repository Initialization



Created the project directory:



```bash

mkdir -p /e/GitProjects/my-notes



cd /e/GitProjects/my-notes

```



Initialized the repository:



```bash

git init

```



The repository was initialized with the `main` branch.



\### Verify Repository



```bash

git status

```



\### Create the First File



```bash

echo "Day 1: Learning Git with RR Skillverse." > notes.txt

```



Verify:



```bash

cat notes.txt

```



\### Stage the File



```bash

git add notes.txt

```



\### Create the First Commit



```bash

git commit -m "Add initial notes file"

```



\### View Commit History



```bash

git log --oneline

```



The first commit established the initial repository history.



\---



\# 6. Part 2 — Understanding Git Internals



One of the most important concepts explored was Git's internal object architecture.



Git primarily stores three types of objects:



\### 1. Blob



A Blob stores the contents of a file.



It does not store the filename or directory path.



\### 2. Tree



A Tree stores directory information and references to other Trees or Blobs.



It connects filenames with their corresponding objects.



\### 3. Commit



A Commit stores:



\- Reference to a root Tree.

\- Parent commit reference(s), if present.

\- Author information.

\- Committer information.

\- Timestamp.

\- Commit message.



\### Inspect Git Objects



Get the commit hash:



```bash

git log --oneline

```



Check object type:



```bash

git cat-file -t HEAD

```



Read commit information:



```bash

git cat-file -p HEAD

```



Find files inside a Tree:



```bash

git ls-tree HEAD

```



Inspect a file's Blob:



```bash

git cat-file -t HEAD:notes.txt



git cat-file -p HEAD:notes.txt

```



View the commit changes:



```bash

git show HEAD

```



\### Object Relationship



```text

Commit

&#x20; |

&#x20; v

Tree

&#x20; |

&#x20; v

Blob

&#x20; |

&#x20; v

File Content

```



This exercise demonstrated how Git stores and connects repository data internally.



\---



\# 7. Part 3 — Branching and Merge Conflicts



Branching allows developers to work independently without immediately modifying the main development line.



\### Create a Feature Branch



```bash

git switch -c feature/add-todos

```



\### Modify Existing File



The Day 1 content in `notes.txt` was modified on the feature branch.



\### Create todos.txt



```text

TODO: read Git \& GitHub Part 4

```



Stage and commit:



```bash

git add notes.txt todos.txt



git commit -m "Add todos list and update Day 1 note"

```



\### Switch to Main



```bash

git switch main

```



The original version of `notes.txt` was restored.



\### Create a Different Change on Main



The same line in `notes.txt` was modified differently.



```bash

git add notes.txt



git commit -m "Update Day 1 note on main"

```



\### Attempt the Merge



```bash

git merge feature/add-todos

```



Git detected a content conflict in `notes.txt`.



\### Understanding Conflict Markers



```text

<<<<<<< HEAD



Main branch version



=======



Feature branch version



>>>>>>> feature/add-todos

```



These markers identify the conflicting sections.



\### Resolve the Conflict



The final resolved content was:



```text

Day 1: Learning Git — version control starts here. Every change tracked.

```



Stage the resolved file:



```bash

git add notes.txt

```



Complete the merge:



```bash

git commit -m "Merge feature/add-todos: combine Day 1 note edits"

```



\### Visualize Branch History



```bash

git log --oneline --graph --all

```



This demonstrated:



\- Branch creation.

\- Independent commits.

\- Branch divergence.

\- Merge conflicts.

\- Manual conflict resolution.

\- Merge commits.



\---



\# 8. Part 4 — Git Diff, Stash and Tags



\## A. Git Diff



Git Diff helps identify changes between different repository states.



\### Unstaged Changes



```bash

git diff

```



Compares working directory changes against the staging area.



\### Staged Changes



```bash

git diff --staged

```



Displays changes prepared for the next commit.



\### All Changes Since HEAD



```bash

git diff HEAD

```



Displays staged and unstaged changes compared with the latest commit.



\### Compare Two Commits



```bash

git diff <commit-1> <commit-2>

```



\### Understanding Diff Symbols



| Symbol | Meaning |

|---|---|

| `+` | Added line |

| `-` | Removed line |

| Space | Unchanged context line |

| `@@` | Hunk header |



\## B. Git Stash



Git Stash temporarily stores uncommitted changes without creating a commit.



\### Save Changes



```bash

git stash

```



\### View Stash Entries



```bash

git stash list

```



\### Restore and Remove Latest Stash



```bash

git stash pop

```



\### Restore Without Removing



```bash

git stash apply

```



\### Include Untracked Files



```bash

git stash -u

```



\### Include Ignored Files



```bash

git stash --all

```



The project demonstrated temporarily saving the Day 2 note and restoring it after switching branches.



\## C. Git Tags



Tags provide meaningful names to specific commits.



\### Lightweight Tag



```bash

git tag v1.0

```



\### Annotated Tag



```bash

git tag -a v1.0 -m "First stable version of my notes"

```



\### List Tags



```bash

git tag

```



\### Inspect Tag



```bash

git show v1.0

```



\### Push Tags



```bash

git push origin --tags

```



The project contains an annotated tag:



```text

v1.0

```



It marks the Day 2 learning milestone.



\---



\# 9. Part 5 — Rebase and Merge Concepts



The project explored how Git integrates work from different branches.



\### Create Feature Branch



```bash

git switch -c feature/daily-log

```



\### Create goals.txt



```text

Goal 1: Complete the Git \& GitHub Foundation series.

Goal 2: Push my notes to GitHub in Part 7.

```



Commit:



```bash

git add goals.txt



git commit -m "Add goals file for the learning project"

```



\### Update todos.txt



```text

TODO: read Git \& GitHub Part 4 ✓

TODO: read Git \& GitHub Part 5 ✓

TODO: read Git \& GitHub Part 6 (in progress)

```



Commit:



```bash

git add todos.txt



git commit -m "Update todos: mark Parts 4 and 5 complete"

```



\### Create a Commit on Main



```bash

git switch main

```



Create `progress.txt`:



```text

Progress log started: 2026-08-07

Parts completed: 1 through 5

```



Commit:



```bash

git add progress.txt



git commit -m "Add progress log to main"

```



\### Merge Feature Branch



```bash

git switch main



git merge feature/daily-log

```



The actual execution created a merge commit using Git's `ort` merge strategy.



The resulting commit was:



```text

ab4c4da Merge branch 'feature/daily-log'

```



\### Important Conceptual Difference



\*\*Merge:\*\*

\- Integrates histories.

\- Can create a merge commit.

\- Preserves branch topology.



\*\*Rebase:\*\*

\- Replays commits onto another base.

\- Creates new commit hashes.

\- Produces a more linear history when used appropriately.



Both techniques were studied. The actual integration in this repository used merge rather than rebase.



\---



\# 10. Part 6 — Git Reflog and Commit Recovery



This exercise demonstrated recovery of work after deleting an unmerged branch.



\### Create Experiment Branch



```bash

git switch -c experiment

```



\### Create scratch.txt



```bash

printf '%s\\n' \\

"Scratch notes: testing reflog recovery." \\

"This file was on a deleted branch." > scratch.txt

```



\### Stage and Commit



```bash

git add scratch.txt



git commit -m "Add scratch notes on experiment branch"

```



The resulting commit hash was:



```text

4364880

```



\### Switch Back to Main



```bash

git switch main

```



\### Delete the Unmerged Branch



```bash

git branch -D experiment

```



The experiment branch was deleted, but its commit remained recoverable.



\### Inspect Reflog



```bash

git reflog

```



The reflog showed the deleted branch's commit:



```text

4364880 HEAD@{1}: commit: Add scratch notes on experiment branch

```



\### Recover the Commit



```bash

git reset --hard 4364880

```



Git restored the commit to the current `main` branch.



\### Verify Recovery



```bash

cat scratch.txt



git log --oneline --graph --all



git status

```



Recovered file content:



```text

Scratch notes: testing reflog recovery.

This file was on a deleted branch.

```



Final recovery commit:



```text

4364880

```



This exercise demonstrated that deleting a branch does not immediately delete its underlying commit objects.



\*\*Important:\*\* `git reset --hard` changes the current branch pointer and working directory. It should be used carefully, especially when uncommitted work exists.



\---



\# 11. Part 7 — GitHub SSH Authentication and Remote Setup



The final stage involved connecting the local repository to GitHub.



\## A. Generate SSH Key



```bash

ssh-keygen -t ed25519 -C "anishchandel16@gmail.com"

```



The generated files:



```text

\~/.ssh/id\_ed25519

\~/.ssh/id\_ed25519.pub

```



\- `id\_ed25519`: Private key.

\- `id\_ed25519.pub`: Public key.



The private key must never be shared.



\## B. Copy Public Key



```bash

clip < \~/.ssh/id\_ed25519.pub

```



The public key was added through:



GitHub → Settings → SSH and GPG keys → New SSH key.



\## C. Test SSH Authentication



```bash

ssh -T git@github.com

```



Successful authentication:



```text

Hi Anish7718! You've successfully authenticated,

but GitHub does not provide shell access.

```



This confirmed successful SSH authentication.



\## D. Create GitHub Repository



Repository:



```text

Anish7718/my-notes

```



The GitHub repository was created empty to avoid conflicting initial commits.



\## E. Add Remote



```bash

git remote add origin git@github.com:Anish7718/my-notes.git

```



Verify:



```bash

git remote -v

```



\## F. Push Branches



```bash

git push -u origin --all

```



This published the local branches to GitHub.



\## G. Push Tags



```bash

git push origin --tags

```



This published the annotated tag.



The repository was successfully published on GitHub.



\---



\# 12. Final Repository Status



\### Files



```text

my-notes/

│

├── notes.txt

├── todos.txt

├── goals.txt

├── progress.txt

└── scratch.txt

```



\### Branches



```text

main

feature/add-todos

feature/daily-log

```



The `experiment` branch was deleted after its commit was recovered.



\### Tag



```text

v1.0

```



\### Important Commit History



| Commit | Description |

|---|---|

| `71fb48b` | Add initial notes file |

| `a1ffd95` | Update Day 1 note on main |

| `98178d0` | Add todos list and update Day 1 note |

| `b02a541` | Merge feature/add-todos |

| `0e5ebce` | Add Day 2 note: diff, stash, and tags |

| `e30598f` | Add goals file for the learning project |

| `bd71863` | Update todos: mark Parts 4 and 5 complete |

| `3f071a9` | Add progress log to main |

| `ab4c4da` | Merge feature/daily-log |

| `4364880` | Add scratch notes on experiment branch |



\*\*Total commits:\*\* 10  

\*\*Local branches:\*\* 3  

\*\*Tags:\*\* 1  

\*\*Project files:\*\* 5



The `v1.0` tag points to commit `0e5ebce`.



The current main branch points to commit `4364880`.



\---



\# 13. Essential Git Commands Reference



| Command | Purpose |

|---|---|

| `git init` | Initialize repository |

| `git clone` | Clone remote repository |

| `git status` | Check repository status |

| `git add` | Stage changes |

| `git commit` | Save a snapshot |

| `git log` | View commit history |

| `git branch` | List branches |

| `git switch` | Switch branches |

| `git switch -c` | Create and switch branch |

| `git merge` | Merge branches |

| `git rebase` | Replay commits onto another base |

| `git diff` | Compare changes |

| `git stash` | Temporarily save changes |

| `git tag` | Create and list tags |

| `git show` | Inspect commits and tags |

| `git reflog` | Inspect reference history |

| `git reset` | Move branch pointer |

| `git cat-file` | Inspect Git objects |

| `git ls-tree` | Inspect Tree objects |

| `git remote -v` | View remote URLs |

| `git fetch` | Download remote references |

| `git pull` | Fetch and integrate remote changes |

| `git push` | Publish local commits |



\---



\# 14. Key Learnings



Through this project, I gained practical understanding of:



1\. Git's distributed version control architecture.

2\. The relationship between commits, trees, and blobs.

3\. The staging area and working directory.

4\. Branch-based development.

5\. Merge conflicts and manual resolution.

6\. Git history visualization.

7\. Stashing and restoring temporary work.

8\. Annotated and lightweight tags.

9\. Merge and rebase concepts.

10\. Commit recovery using reflog.

11\. SSH-based GitHub authentication.

12\. Remote repository management.

13\. Publishing branches and tags.

14\. Maintaining a clean and traceable Git history.



\---



\# 15. Future Learning Roadmap



The following concepts are potential next steps beyond the completed exercises:



\- Pull Requests and code reviews.

\- Forking and collaborative workflows.

\- `.gitignore` and repository hygiene.

\- Git Fetch vs Git Pull.

\- Cherry-pick.

\- Interactive rebase.

\- Reset vs Revert.

\- GitHub Actions and CI/CD.

\- Branch protection rules.

\- Release management.



\---



\# 16. Author



\*\*Anish Kumar\*\*



MCA — Artificial Intelligence \& Machine Learning  

Chandigarh University



GitHub: \[@Anish7718](https://github.com/Anish7718)



Project Repository: \[my-notes](https://github.com/Anish7718/my-notes)



\---



\## Conclusion



This repository documents my hands-on journey through the fundamentals of Git and GitHub.



Starting from Git installation and repository initialization, I explored Git's internal architecture, committed changes, created branches, resolved merge conflicts, inspected differences, managed stashes and tags, merged independent development histories, recovered deleted branch work, configured SSH authentication, and published the complete repository to GitHub.



The project serves as a practical reference for understanding version control and building a foundation for collaborative software development.



\*\*Learning by doing. Understanding by experimenting. Improving through practice.\*\*

