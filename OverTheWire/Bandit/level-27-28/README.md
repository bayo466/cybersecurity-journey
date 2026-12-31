OverTheWire Bandit – Level 27 → Level 28
1. Objective

The objective was to clone a Git repository using provided credentials and locate the password within it.

2. Reconnaissance

The level indicated a Git repository accessible via SSH with bandit27's credentials.

3. Analysis and Discovery

I cloned the repository to inspect its contents.

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo
4. Investigation
cat README.md

The password was directly visible in the README file.

5. Tools Used
Kali Linux
Git
6. Key Concepts Learned
Cloning remote Git repositories over SSH.
Basic repository structure.
7. Security Takeaway

Credentials or sensitive data committed directly into a repository's tracked files are immediately exposed to anyone with clone access, a common real-world leak vector.

8. Conclusion

Introduced Git as a tool, setting up the deeper Git-based challenges that followed.
