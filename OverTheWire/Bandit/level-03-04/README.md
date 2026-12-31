OverTheWire Bandit – Level 3 → Level 4
1. Objective

The objective was to locate a hidden file inside a directory.

2. Reconnaissance
cd inhere
ls

showed an empty-looking directory.

3. Analysis and Discovery

A plain ls does not show dotfiles (hidden files beginning with .).

4. Investigation
ls -la
cat .hidden

revealed and read the hidden file.

5. Tools Used
Kali Linux
Bash
6. Key Concepts Learned
Hidden files in Linux (dotfiles).
The difference between ls and ls -la.
7. Security Takeaway

Hiding files with a leading dot is not a security control, it's purely cosmetic and trivially bypassed.

8. Conclusion

A reminder that "hidden" in Linux doesn't mean "protected."
