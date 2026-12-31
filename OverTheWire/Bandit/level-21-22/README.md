OverTheWire Bandit – Level 21 → Level 22
1. Objective

The objective was to locate and read a cron job that wrote the next password to a temporary file.

2. Reconnaissance
cat /etc/cron.d/cronjob_bandit22

revealed a scheduled script running as bandit22.

3. Analysis and Discovery

Reading the referenced script showed it copied the password file into /tmp under a specific filename.

4. Investigation

I waited for the cron job to execute, then read the resulting file.

cat /tmp/<filename>
5. Tools Used
Kali Linux
cron, cat
6. Key Concepts Learned
Cron job scheduling and the /etc/cron.d/ directory.
Reading a script to understand its runtime behavior before acting.
7. Security Takeaway

Scheduled jobs that write sensitive data to world-readable locations like /tmp create a window of exposure, a real and common misconfiguration.

8. Conclusion

First exposure to cron as an attack surface, not just a scheduling tool.
