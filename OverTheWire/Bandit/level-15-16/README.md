OverTheWire Bandit – Level 15 → Level 16
1. Objective

The objective was to submit the password to a port that required SSL/TLS encryption.

2. Reconnaissance

Port 30001 was specified, and plain nc connections failed/behaved unexpectedly.

3. Analysis and Discovery

I used openssl s_client to establish an encrypted connection instead.

openssl s_client -connect localhost:30001 -quiet
4. Investigation

Once connected, I typed the current password and received the next one in response.

5. Tools Used
Kali Linux
openssl
6. Key Concepts Learned
Difference between plaintext and SSL/TLS-secured connections.
Using openssl s_client as a manual TLS client.
7. Security Takeaway

Encrypting credential transmission prevents simple network sniffing from exposing sensitive data in transit.

8. Conclusion

Built directly on the previous level's networking concept, adding the encryption layer.
