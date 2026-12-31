OverTheWire Bandit – Level 25 → Level 26
1. Objective

The objective was to escape a restricted login shell (a text pager) to obtain a real interactive shell.

2. Reconnaissance

Logging in as bandit26 immediately launched a pager program (more) displaying a text file, then disconnected once the file ended.

3. Analysis and Discovery

I shrank my terminal window before connecting, forcing the pager to paginate rather than dump the whole file instantly, giving me time to act while it was still "open."

4. Investigation

While the pager was active, I pressed v, a classic pager shortcut that opens the current file in vi. From inside vi, I set the shell explicitly and escaped to it:

:set shell=/bin/bash
:shell

This gave me a real, persistent bash shell as bandit26.

5. Tools Used
Kali Linux
SSH, more, vi
6. Key Concepts Learned
Restricted shells implemented via custom login programs.
Hidden functionality inside common CLI tools (more → vi → shell).
The difference between shell builtins and external programs (relevant to understanding why some escape attempts don't work).
7. Security Takeaway

Restricting a user to "just one program" is rarely sufficient if that program has any feature allowing file editing, command execution, or shell access, these need to be explicitly disabled, not assumed safe.

8. Conclusion

One of the most conceptually rich levels in the wargame, directly demonstrating how "restricted" environments are often not truly restrictive.
