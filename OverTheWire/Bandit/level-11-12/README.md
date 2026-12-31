OverTheWire Bandit – Level 11 → Level 12
1. Objective

The objective was to decode text obfuscated with the ROT13 cipher.

2. Reconnaissance

data.txt contained readable-looking but scrambled English text.

3. Analysis and Discovery

I recognized the pattern as ROT13 (each letter rotated by 13 positions) and reversed it with tr.

cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
4. Investigation

The output was the plaintext password.

5. Tools Used
Kali Linux
tr
6. Key Concepts Learned
ROT13 as a simple substitution cipher.
Using tr for character transliteration.
7. Security Takeaway

Substitution ciphers like ROT13 offer no real security, they're used for obfuscation (e.g. hiding spoilers), not confidentiality.

8. Conclusion

Reinforced basic cipher recognition and character-mapping tools.
