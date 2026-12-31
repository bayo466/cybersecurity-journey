OverTheWire Bandit – Level 18 → Level 19
1. Objective

The objective was to bypass a login shell configured to immediately disconnect the user, in order to read a file.

2. Reconnaissance

Logging in normally resulted in an instant disconnect, caused by logic in .bashrc.

3. Analysis and Discovery

I reasoned that SSH allows passing a command to execute immediately upon connection, before any interactive shell logic (like .bashrc) fully takes over.

4. Investigation
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme

This read the file directly without triggering the disconnect logic.

5. Tools Used
Kali Linux
SSH
6. Key Concepts Learned
Passing remote commands directly through SSH.
Shell startup files (.bashrc) and how they can be used restrictively.
7. Security Takeaway

Restricting a shell via startup scripts is not a strong security boundary, SSH's command-passing feature can bypass it entirely.

8. Conclusion

First real "shell restriction bypass" level, a theme that repeated and deepened in later levels.
