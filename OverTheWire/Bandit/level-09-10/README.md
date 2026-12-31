1. Objective

The objective was to extract readable text from a file containing a mix of binary and text data.

2. Reconnaissance

data.txt appeared garbled when opened directly with cat.

3. Analysis and Discovery

I used strings to extract only the printable sequences from the binary data, then filtered for the expected format.

strings data.txt | grep "="
4. Investigation

The password was located near a line containing an = character, matching the level's described format.

5. Tools Used
Kali Linux
strings, grep
6. Key Concepts Learned
Extracting printable strings from binary data.
Filtering extracted output further with grep.
7. Security Takeaway

Sensitive strings (credentials, keys) embedded in compiled binaries can often be recovered trivially with strings, a basic step in binary analysis/reverse engineering.

8. Conclusion

Introduced me to basic binary inspection techniques.
