OverTheWire Bandit -- Level 0 → Level 1
1. Objective
The objective of this level was to establish a basic SSH connection to a
remote Linux server and begin interacting with its filesystem.
2. Reconnaissance
I connected to the server using the credentials provided on the
OverTheWire website.
ssh bandit0@bandit.labs.overthewire.org -p 2220
3. Analysis and Discovery
Once logged in, I listed the contents of the home directory to see what
was available.
ls
cat readme
The readme file contained the password for the next level.
4. Investigation
I confirmed the file was plain text and readable without any special
permissions, so a direct cat was sufficient.
5. Tools Used
- Kali Linux
- SSH
6. Key Concepts Learned
1. SSH: A protocol for securely connecting to and controlling a remote
   machine.
2. Non-default ports: Servers can run SSH on ports other than 22 for
   obscurity/practice purposes.
3. Basic file reading commands (ls, cat).
7. Security Takeaway
Running services on non-standard ports doesn't provide real security, it
only reduces automated scan noise. Genuine security still depends on
strong credentials and proper access control.
8. Conclusion
This level introduced the basic workflow I'd repeat for the rest of the
wargame: connect, explore, read.
