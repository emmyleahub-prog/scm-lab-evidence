\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?

A commit history records every change with a message, an author, a date and a unique ID, so I can see what changed, when and why. In my scm-lab-evidence repository, git log --oneline shows five commits, from 5570b4b "Add README for SCM evidence repository" to 459a5e4 "Add teammate file". If a bug appeared in the README, for example a wrong student name, I could look at the history and see that the name line was added in commit cc88f76 "Add student name to README". I could then inspect that exact change with git diff or git show and fix it, or go back to the earlier version. This makes maintenance faster because I do not have to guess when a problem was introduced.



\## Q2. Difference between Git and GitHub

Git is the version control program that runs on my computer, while GitHub is an online service that hosts Git repositories and adds collaboration features such as issues and pull requests. My scm-lab-evidence repository was created and developed with Git on my laptop using git init, git add, git commit, git switch and git merge, without needing the internet. Only when I ran git push did GitHub receive a copy of it. The skills-introduction-to-github repository was the opposite: I worked on it entirely in the GitHub website, creating a branch, committing PROFILE.md and merging pull request #2 in the browser. This shows that Git does the version control, and GitHub stores and shares the repositories.



\## Q3. What risk does working on a branch and using a pull request reduce?

Working on a branch reduces the risk of breaking the main branch with unfinished or incorrect changes. In the GitHub Skills exercise, I committed PROFILE.md on my-first-branch, so main stayed unchanged while I worked. The pull request #2 then showed exactly what would change and allowed the automatic checks to run before anything reached main. Only after the checks passed did I merge it. In a team, this also gives other developers a chance to review the change, which lowers the risk of bugs and conflicts reaching the main codebase.



\## Q4. Which commands changed only my computer and which changed GitHub?

Most of my commands changed only my computer: git config, git init, git status, git add, git commit, git diff, git log, git switch, git merge, git branch -d, git restore and git remote add. git clone and git pull also changed only my computer, because they download commits from GitHub into a local folder without changing GitHub. Only git push changed GitHub. I used it for the first upload of scm-lab-evidence (git push -u origin main), for the teammate's commit "Add teammate file", and I will use it again to upload this reflection. Everything in the GitHub Skills exercise also changed GitHub directly, because I did it in the browser.



\## Concept table (corrected)



| Term | Definition |

|---|---|

| Repository | A project folder together with all of its files and its complete revision history. |

| Working tree | The local folder on my computer containing the actual project files that I am currently viewing and editing. |

| Staging area | An intermediate holding area where I prepare specific file changes before permanently recording them in a commit. |

| Commit | A saved snapshot of my staged changes in the repository's history, with a unique ID, a message, an author and a date. |

| Branch | An independent line of development, a movable pointer to a line of commits such as my-first-branch, that lets me work without affecting main. |

| Merge | Combining the changes from one branch into another, for example merging session1-notes into main. |

| Remote | A copy of the repository on another server, for example origin on GitHub, used for collaboration and backup. |

| Push / Pull / Clone | Push uploads my local commits to the remote, Pull downloads and merges new commits from the remote, and Clone copies a remote repository to my computer for the first time. |

