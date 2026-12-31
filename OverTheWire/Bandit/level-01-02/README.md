OverTheWire Bandit – Level 1 → Level 2
1. Objective

The objective was to read a file whose name could be misinterpreted by the shell as a command-line option.

2. Reconnaissance

Listing the home directory revealed a file literally named -.

ls -la
3. Analysis and Discovery

Running cat - directly fails, because the shell treats a leading dash as the start of a flag, not a filename.

4. Investigation

I prefixed the filename with ./ to force the shell to treat it as a path in the current directory.

cat ./-
5. Tools Used
Kali Linux
Bash
6. Key Concepts Learned
Argument parsing: How Bash/Linux commands interpret leading dashes.
The ./ prefix as a way to disambiguate filenames from flags.
7. Security Takeaway

Unusual filenames can be used to confuse scripts or hide files from careless automation, worth checking for when auditing a filesystem.

8. Conclusion

A small but important lesson in how the shell parses input, not just what commands do.
