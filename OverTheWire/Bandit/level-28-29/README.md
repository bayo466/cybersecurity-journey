OverTheWire Bandit – Level 28 → Level 29
1. Objective

The objective was to recover a password that had been removed from the current version of a file but still existed in the repository's history.

2. Reconnaissance

The cloned README showed a masked password (e.g. a string of x characters) instead of a real one.

3. Analysis and Discovery

I reasoned that Git retains every historical version of a file, so an earlier commit likely contained the real value before it was edited out.

4. Investigation
git log
git log -p README.md

Reviewing the diff output revealed the original password from an earlier commit.

5. Tools Used
Kali Linux
Git (log, log -p)
6. Key Concepts Learned
Git commit history and how changes are tracked over time.
Viewing historical diffs with git log -p.
7. Security Takeaway

Deleting or masking sensitive data in a file's current version does not remove it from version control history, a very common real-world mistake (committed API keys, passwords, etc. remain recoverable from Git history even after "removal").

8. Conclusion

One of the most realistic lessons in the entire wargame regarding accidental secret exposure via version control.
