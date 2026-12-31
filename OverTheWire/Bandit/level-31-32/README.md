OverTheWire Bandit – Level 31 → Level 32
1. Objective

The objective was to push a specific file with specific content to the repository in order to receive the next password.

2. Reconnaissance
cat README.md

specified an exact filename and content required, along with the presence of a .gitignore excluding that filename by default.

3. Analysis and Discovery

Since .gitignore normally prevents a file from being tracked, I needed to force Git to add it anyway.

4. Investigation
echo "May I come in?" > key.txt
git add -f key.txt
git commit -m "add key.txt"
git push origin master

The push succeeded and returned the next password.

5. Tools Used
Kali Linux
Git (add -f, commit, push)
6. Key Concepts Learned
The purpose and limitations of .gitignore.
Force-adding files that would otherwise be excluded.
Pushing changes to a remote repository.
7. Security Takeaway

.gitignore is a convenience mechanism, not a security boundary; it can always be bypassed with -f, so it should never be relied on to truly prevent sensitive files from being committed.

8. Conclusion

A practical, hands-on demonstration of Git's push/commit workflow and its limits as an access-control tool.
