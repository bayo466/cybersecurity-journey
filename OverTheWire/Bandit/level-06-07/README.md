OverTheWire Bandit – Level 6 → Level 7
1. Objective

The objective was to locate a file anywhere on the entire filesystem, not just the home directory, based on ownership and size.

2. Reconnaissance

No file was present in the home directory, so I searched system-wide.

3. Analysis and Discovery

I used find starting from root, filtering by user, group, and size, redirecting permission errors away.

find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
4. Investigation

The search returned one accessible file, which contained the password.

5. Tools Used
Kali Linux
find
6. Key Concepts Learned
System-wide file searching.
Filtering by file ownership (-user, -group).
Suppressing stderr noise with 2>/dev/null.
7. Security Takeaway

A regular user can still search much of the filesystem; sensitive files must rely on actual permission restrictions, not obscurity of location.

8. Conclusion

Learned to search broadly while filtering out noise from inaccessible directories.
