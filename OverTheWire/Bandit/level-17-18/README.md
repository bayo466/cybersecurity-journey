OverTheWire Bandit – Level 17 → Level 18
1. Objective

The objective was to identify a single changed line between two near-identical files.

2. Reconnaissance

Two files, passwords.old and passwords.new, were present, both large.

3. Analysis and Discovery

I compared them directly rather than reading manually.

diff passwords.old passwords.new
4. Investigation

The output isolated the single differing line, which was the new password.

5. Tools Used
Kali Linux
diff
6. Key Concepts Learned
File comparison using diff.
7. Security Takeaway

Automated diffing is far more reliable than manual comparison for detecting unauthorized or unexpected changes in configuration/data files.

8. Conclusion

A quick, practical lesson in using comparison tools instead of manual inspection.
