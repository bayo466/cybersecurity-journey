OverTheWire Bandit – Level 23 → Level 24
1. Objective

The objective was to exploit a cron job that executed any script placed in a specific shared directory, running as bandit24.

2. Reconnaissance

The cron configuration showed it executed scripts from a particular folder regardless of who placed them there.

3. Analysis and Discovery

Since the folder was writable by any user, I could place my own script for the cron job to execute with bandit24's privileges.

4. Investigation
mkdir /tmp/myworkdir24
cd /tmp/myworkdir24
cat > script.sh << 'EOF'
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/myworkdir24/out.txt
EOF
chmod 777 script.sh

After the cron job ran, I read the output file.

5. Tools Used
Kali Linux
Bash scripting, cron
6. Key Concepts Learned
Exploiting world-writable directories used by privileged scheduled tasks.
Writing a minimal payload script for a specific purpose.
7. Security Takeaway

Any directory that a privileged scheduled job executes from must be tightly access-controlled, this is a textbook privilege escalation pattern in real systems.

8. Conclusion

One of the clearest demonstrations in the wargame of how misconfigured automation leads directly to privilege escalation.
