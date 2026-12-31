OverTheWire Bandit – Level 4 → Level 5
1. Objective

The objective was to identify the one human-readable file among several, where filenames gave no indication of content type.

2. Reconnaissance
cd inhere
ls

showed multiple files named similarly (e.g. -file00 through -file09).

3. Analysis and Discovery

I used the file command to inspect each file's actual type rather than guessing from the name.

file ./-file*
4. Investigation

One file was reported as ASCII text; I read it directly.

cat ./-file07
5. Tools Used
Kali Linux
file command
6. Key Concepts Learned
File type identification independent of file extension/name.
Magic bytes/file signatures.
7. Security Takeaway

File extensions and names cannot be trusted to indicate real content, malware is often disguised this way.

8. Conclusion

Learned to verify file types directly instead of trusting naming conventions.
