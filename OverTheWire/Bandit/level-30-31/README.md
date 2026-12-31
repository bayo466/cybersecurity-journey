OverTheWire Bandit – Level 30 → Level 31
1. Objective

The objective was to locate a password that wasn't present in any file's visible content, requiring deeper inspection of the repository.

2. Reconnaissance

Both available branches were checked, along with the sole commit's message, none revealed the password directly.

3. Analysis and Discovery

I considered other places Git stores information beyond file content and commit messages: full commit metadata, and tags.

4. Investigation
ls -la
git log --format=full
git tag
git show <tag-name>

The password was found through one of these additional metadata sources rather than in the files themselves.

5. Tools Used
Kali Linux
Git (log --format=full, tag, show)
6. Key Concepts Learned
Git tags as markers for specific points in history.
Full commit metadata (author name/email) as a potential information source.
7. Security Takeaway

A thorough security review of a Git repository must go beyond file content, tags, commit authorship, and metadata can all carry sensitive or revealing information.

8. Conclusion

Pushed my Git investigation skills beyond the basics into less commonly checked areas of a repository.
