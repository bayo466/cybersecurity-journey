OverTheWire Bandit – Level 29 → Level 30
1. Objective

The objective was to locate a password that existed only on a non-default branch of the repository.

2. Reconnaissance

The README on the default branch explicitly stated the password wasn't present "in production."

3. Analysis and Discovery

I reasoned this was a hint pointing toward Git's branching feature, separate lines of development that can contain different content.

4. Investigation
git branch -a
git checkout dev
cat README.md

The password was present in the README on the dev branch.

5. Tools Used
Kali Linux
Git (branch, checkout)
6. Key Concepts Learned
Git branches and how they diverge from the main/production line.
Switching between branches to inspect different states of a project.
7. Security Takeaway

Sensitive information can leak through development or feature branches even if the production branch is clean, a reminder to audit all branches, not just the default one.

8. Conclusion

Extended the Git knowledge from the prior level into multi-branch investigation.
