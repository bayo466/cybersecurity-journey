OverTheWire Bandit – Level 5 → Level 6
1. Objective

The objective was to locate a specific file among many nested directories, based on defined attributes (size, permissions, readability).

2. Reconnaissance

The directory contained many subfolders and files with similar names.

3. Analysis and Discovery

I used find with filters matching the level's stated criteria: human-readable, 1033 bytes, not executable.

find . -type f -size 1033c ! -executable
4. Investigation

The command returned a single matching file, which I then read directly.

5. Tools Used
Kali Linux
find
6. Key Concepts Learned
Using find with multiple combined filters.
File size filtering in bytes (c suffix) vs. other units.
7. Security Takeaway

find is a powerful reconnaissance tool, useful both for legitimate system administration and for an attacker searching a compromised system for specific files.

8. Conclusion

Strengthened my ability to construct precise find queries instead of manually browsing directories.
