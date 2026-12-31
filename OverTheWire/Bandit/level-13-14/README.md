OverTheWire Bandit – Level 13 → Level 14
1. Objective

The objective was to use a provided SSH private key to authenticate as the next level's user.

2. Reconnaissance

A file sshkey.private was present in the home directory.

3. Analysis and Discovery

SSH requires private key files to have restrictive permissions before use.

chmod 600 sshkey.private
4. Investigation
ssh -i sshkey.private bandit14@localhost

This logged me in directly as bandit14 without needing a password.

5. Tools Used
Kali Linux
SSH
6. Key Concepts Learned
Key-based SSH authentication.
File permission requirements for private keys (600).
7. Security Takeaway

Overly permissive key file permissions are a common misconfiguration that SSH itself refuses to tolerate, a good built-in safeguard worth understanding.

8. Conclusion

First real exposure to key-based authentication rather than password-based.
