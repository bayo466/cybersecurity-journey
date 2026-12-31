OverTheWire Bandit – Level 32 → Level 33
1. Objective

The objective was to bypass a restricted shell that forcibly converted all input to uppercase before execution.

2. Reconnaissance

Logging in dropped me into a shell where any command I typed was transformed to uppercase (seemingly via tr), making normal commands fail since Linux commands are case-sensitive.

3. Analysis and Discovery

I reasoned that shell special variables/constructs might be processed differently than plain text, before the uppercase transformation could interfere with them.

4. Investigation
$0

Executing $0 (which refers to the current shell itself) spawned a fresh interactive shell, outside the uppercase-forcing logic, allowing normal lowercase commands afterward.

cat /etc/bandit_pass/bandit33
5. Tools Used
Kali Linux
Shell variable manipulation
6. Key Concepts Learned
Special shell parameters (like $0).
How input-filtering restrictions can be bypassed if they don't account for every execution path.
7. Security Takeaway

Input sanitization/restriction logic must account for all possible execution vectors; a single overlooked bypass (like an unfiltered special variable) can defeat the entire restriction.

8. Conclusion

A fitting final challenge, testing accumulated knowledge of shell internals built up across the whole wargame.
