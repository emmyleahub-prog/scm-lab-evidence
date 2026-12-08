# Session 2 Reflection



## Q1. How do Issues and pull requests together support change control?

An Issue records the reason for a change and its acceptance criteria, while a pull request carries the actual change and its review. In my repository, Issue #1 explained why the traceability template was needed, and pull request #2 proposed the file from the branch issue-1-traceability-template. My commit message used "refs #1" and the pull request description used "Closes #1", so GitHub linked them and closed the issue automatically when PR #2 was merged. This means every change can be traced back from the merge to its reason and review.



## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b both started from the same commit (b73f40f) and changed the same line of session2/conflict-demo.md in different ways, one to staging and one to production. Git could not decide which version was correct, so it paused the merge and asked me to choose. A team can reduce such conflicts by keeping branches small and short-lived, pulling or merging main often, and agreeing who is responsible for which files. Communicating through Issues before starting work also helps avoid two people changing the same part at the same time.



## Q3. What would be lost if people merged straight into main without a pull request?

Without a pull request, there would be no review step, so mistakes could go straight into main without anyone checking them. The change would also lose its link to the Issue that explains why it was made, as well as the discussion and review comments that are recorded in the pull request. Automatic checks, like the ones in the GitHub Skills exercises, would not run before the merge. As a result, the project history would be harder to trace and maintenance would become riskier.

