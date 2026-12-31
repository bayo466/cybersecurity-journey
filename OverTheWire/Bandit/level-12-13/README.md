OverTheWire Bandit – Level 12 → Level 13
1. Objective

The objective was to reverse multiple layers of hex-encoding and compression applied to a file.

2. Reconnaissance

data.txt was described as a hexdump of a file repeatedly compressed in different formats.

3. Analysis and Discovery

I worked in a dedicated temp directory and reversed the hex dump first, then used file to identify each resulting layer before decompressing it.

mkdir /tmp/myworkdir12
cp data.txt /tmp/myworkdir12
cd /tmp/myworkdir12
xxd -r data.txt > layer1
file layer1
4. Investigation

I repeated the process: rename with the correct extension, decompress using the matching tool (gzip -d, bzip2 -d, tar -xf), and re-check the file type, until a final readable file emerged.

5. Tools Used
Kali Linux
xxd, file, gzip, bzip2, tar
6. Key Concepts Learned
Hex dumps and their reversal.
Nested/multi-layer compression.
Iterative file-type verification.
7. Security Takeaway

Multiple layers of obfuscation can slow down analysis but don't prevent it, patient, methodical investigation eventually reveals the original content.

8. Conclusion

The most process-heavy level so far, it reinforced patience and systematic verification at each step.
