OverTheWire Bandit – Level 8 → Level 9
1. Objective

The objective was to find the single unique line in a file where every other line appeared multiple times.

2. Reconnaissance

data.txt contained thousands of duplicate lines, with one standing out as unique.

3. Analysis and Discovery

I combined sorting with duplicate detection.

sort data.txt | uniq -u
4. Investigation

uniq -u only outputs lines that occur exactly once, after sorting groups duplicates together, isolating the password.

5. Tools Used
Kali Linux
sort, uniq
6. Key Concepts Learned
The requirement that uniq needs sorted input to work correctly.
Using -u to isolate non-duplicated lines.
7. Security Takeaway

Combining simple Unix tools (sort + uniq) is a powerful way to analyze large datasets without writing custom code.

8. Conclusion

Learned the classic "sort then uniq" pattern for text analysis.
