OverTheWire Bandit – Level 7 → Level 8
1. Objective

The objective was to find a specific password located next to a marker word inside a large text file.

2. Reconnaissance

The file data.txt contained many lines of unrelated word/value pairs.

3. Analysis and Discovery

I searched for the specific marker word mentioned in the level instructions.

grep "millionth" data.txt
4. Investigation

The matching line contained the password directly next to the marker word.

5. Tools Used
Kali Linux
grep
6. Key Concepts Learned
Pattern searching in large text files with grep.
7. Security Takeaway

Sensitive data embedded in plaintext logs or data files is easily discoverable with simple pattern matching, a common real-world data leakage vector.

8. Conclusion

Reinforced grep as a fast first tool for searching unstructured text.
