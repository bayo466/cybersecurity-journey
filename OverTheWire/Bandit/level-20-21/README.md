OverTheWire Bandit – Level 20 → Level 21
1. Objective

The objective was to use a setuid binary that connects outward to a specified port and validates a password sent to it.

2. Reconnaissance

The binary suconnect was present, setuid, and described as connecting to a port on localhost.

3. Analysis and Discovery

I reasoned that something needed to be listening on that port to receive the connection and supply the password.

4. Investigation
# Terminal 1:
nc -lvp <chosen_port>
# Terminal 2:
./suconnect <chosen_port>

In Terminal 1, once suconnect connected, I typed the current level's password and pressed enter, receiving the next password back.

5. Tools Used
Kali Linux
nc, setuid binary, tmux
6. Key Concepts Learned
Client-server relationships over TCP.
Using nc as a listener, not just a client.
Running two processes simultaneously (via tmux/multiple terminals).
7. Security Takeaway

Software that reaches out to arbitrary, attacker-controlled ports/services can be manipulated if the "server" side isn't authenticated or verified.

8. Conclusion

Deepened my understanding of netcat's dual role as both client and listener.
