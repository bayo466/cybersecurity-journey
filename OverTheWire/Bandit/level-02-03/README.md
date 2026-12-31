OverTheWire Bandit – Level 2 → Level 3
1. Objective

The objective was to read a file whose name contained spaces.

2. Reconnaissance
ls -la

revealed a file named spaces in this filename.

3. Analysis and Discovery

Typing the filename unquoted causes Bash to treat each word as a separate argument.

4. Investigation

I wrapped the filename in quotes so Bash treated it as one single argument.

cat "spaces in this filename"
5. Tools Used
Kali Linux
Bash
6. Key Concepts Learned
Quoting in shell commands.
Word-splitting behavior of Bash.
7. Security Takeaway

Filenames with unusual characters (spaces, special symbols) can cause scripts to behave unexpectedly if not properly quoted, a real source of bugs and vulnerabilities in automation.

8. Conclusion

Reinforced the importance of correct quoting when scripting or handling user-supplied filenames.
