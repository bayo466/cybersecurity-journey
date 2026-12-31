OverTheWire Bandit – Level 14 → Level 15
1. Objective

The objective was to submit the current password to a specific port on localhost to retrieve the next one.

2. Reconnaissance

The level description specified port 30000.

3. Analysis and Discovery

I used nc to send data directly to that port.

cat /etc/bandit_pass/bandit14 | nc localhost 30000
4. Investigation

The service responded with the password for bandit15.

5. Tools Used
Kali Linux
nc (netcat)
6. Key Concepts Learned
Basic TCP interaction using netcat.
Piping file content directly into a network connection.
7. Security Takeaway

Services that accept plaintext credentials over unencrypted connections are vulnerable to interception, a key motivator for TLS/SSL.

8. Conclusion

Introduced raw network interaction, which later levels built on heavily
