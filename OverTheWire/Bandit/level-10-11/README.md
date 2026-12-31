OverTheWire Bandit – Level 10 → Level 11
1. Objective

The objective was to decode data encoded in Base64 format.

2. Reconnaissance

data.txt contained a block of Base64-looking text.

3. Analysis and Discovery

I decoded it using the standard base64 utility.

base64 -d data.txt
4. Investigation

The decoded output revealed the plaintext password.

5. Tools Used
Kali Linux
base64
6. Key Concepts Learned
Base64 as an encoding (not encryption) scheme.
Recognizing Base64 by its character set and padding.
7. Security Takeaway

Base64 provides no confidentiality, it is often mistaken for encryption, but it's trivially reversible and should never be relied on to protect sensitive data.

8. Conclusion

Clarified the distinction between encoding and encryption.
