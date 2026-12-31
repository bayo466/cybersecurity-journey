OverTheWire Bandit – Level 22 → Level 23
1. Objective

The objective was similar to the previous level, but the output filename was dynamically computed rather than fixed.

2. Reconnaissance

The cron script computed its output filename using a hash of a value (such as the username).

3. Analysis and Discovery

I reproduced the same command the script used to generate the filename.

4. Investigation

Running that exact command myself gave me the filename, which I then read directly.

cat /tmp/<computed_filename>
5. Tools Used
Kali Linux
Hashing utilities (e.g. md5sum/sha1sum, depending on the script)
6. Key Concepts Learned
Hash-based filename obfuscation.
Reproducing a script's logic manually to predict its output.
7. Security Takeaway

Security through obscurity (like a hashed filename) fails once the generation logic is exposed, which it was, since the script itself was readable.

8. Conclusion

Reinforced that obfuscation isn't protection if the method is discoverable.
