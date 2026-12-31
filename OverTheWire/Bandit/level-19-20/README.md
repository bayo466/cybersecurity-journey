OverTheWire Bandit – Level 19 → Level 20
1. Objective

The objective was to use a setuid binary to read a password file owned by another user.

2. Reconnaissance

A binary, bandit20-do, was present with the setuid bit set and owned by bandit20.

3. Analysis and Discovery

Since the binary ran with the owner's privileges regardless of who executed it, I used it to run cat on a file I otherwise couldn't access.

4. Investigation
./bandit20-do cat /etc/bandit_pass/bandit20
5. Tools Used
Kali Linux
setuid binary
6. Key Concepts Learned
The setuid permission bit and its effect on process privilege.
Using a privileged wrapper to run arbitrary commands.
7. Security Takeaway

setuid binaries are a classic privilege escalation vector if they allow execution of arbitrary commands, real-world audits specifically hunt for these misconfigurations.

8. Conclusion

This was the conceptual foundation for several following levels built on the same idea.
