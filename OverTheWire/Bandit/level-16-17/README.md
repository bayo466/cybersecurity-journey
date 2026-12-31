OverTheWire Bandit – Level 16 → Level 17
1. Objective

The objective was to identify which port, within a given range, spoke SSL and returned meaningfully different output, then retrieve a private key from it.

2. Reconnaissance

I scanned the specified port range to see which ports were open and what services they ran.

nmap -sV --script=ssl-enum-ciphers -p 31000-32000 localhost
3. Analysis and Discovery

Several ports accepted SSL connections, but most simply echoed back whatever I sent.

4. Investigation

I connected individually to each SSL-enabled port and submitted the current password, watching for a response that differed from a simple echo.

openssl s_client -connect localhost:<port> -quiet

One port returned a new SSH private key instead of an echo.

5. Tools Used
Kali Linux
nmap, openssl
6. Key Concepts Learned
Port scanning with service/version detection.
Manually probing multiple services to distinguish real functionality from decoys.
7. Security Takeaway

Exposing multiple similar-looking services can be used defensively (honeypots/decoys) or can simply indicate poor segmentation, both worth recognizing during an assessment.

8. Conclusion

Combined scanning and manual probing skills from earlier levels into one investigation.
