#  OverTheWire: Bandit — Complete Write-ups

My documented walkthrough of the **OverTheWire Bandit** wargame, completed level by level from Level 0 → Level 33.

Each write-up follows the same structure: **Objective → Reconnaissance → Analysis → Investigation → Tools → Key Concepts → Security Takeaway → Conclusion.**

##  Levels

| Level | Focus | Write-up |
|---|---|---|
| 0 → 1 | Basic SSH connection | [level-00-01](./level-00-01) |
| 1 → 2 | Filenames starting with `-` | [level-01-02](./level-01-02) |
| 2 → 3 | Filenames with spaces | [level-02-03](./level-02-03) |
| 3 → 4 | Hidden files | [level-03-04](./level-03-04) |
| 4 → 5 | Identifying file types | [level-04-05](./level-04-05) |
| 5 → 6 | `find` by size/permissions | [level-05-06](./level-05-06) |
| 6 → 7 | System-wide `find` by owner | [level-06-07](./level-06-07) |
| 7 → 8 | `grep` in large files | [level-07-08](./level-07-08) |
| 8 → 9 | `sort` + `uniq` | [level-08-09](./level-08-09) |
| 9 → 10 | `strings` on binary data | [level-09-10](./level-09-10) |
| 10 → 11 | Base64 decoding | [level-10-11](./level-10-11) |
| 11 → 12 | ROT13 with `tr` | [level-11-12](./level-11-12) |
| 12 → 13 | Hexdump + nested compression | [level-12-13](./level-12-13) |
| 13 → 14 | SSH private key auth | [level-13-14](./level-13-14) |
| 14 → 15 | Netcat to a TCP port | [level-14-15](./level-14-15) |
| 15 → 16 | SSL/TLS with `openssl` | [level-15-16](./level-15-16) |
| 16 → 17 | Port scanning with `nmap` | [level-16-17](./level-16-17) |
| 17 → 18 | `diff` between files | [level-17-18](./level-17-18) |
| 18 → 19 | Bypassing `.bashrc` disconnect | [level-18-19](./level-18-19) |
| 19 → 20 | setuid binary | [level-19-20](./level-19-20) |
| 20 → 21 | Netcat listener + setuid | [level-20-21](./level-20-21) |
| 21 → 22 | Cron job recon | [level-21-22](./level-21-22) |
| 22 → 23 | Hash-computed filenames | [level-22-23](./level-22-23) |
| 23 → 24 | Exploiting a writable cron dir | [level-23-24](./level-23-24) |
| 24 → 25 | Brute-forcing a 4-digit PIN | [level-24-25](./level-24-25) |
| 25 → 26 | Escaping `more` via `vi` | [level-25-26](./level-25-26) |
| 26 → 27 | setuid after shell escape | [level-26-27](./level-26-27) |
| 27 → 28 | Cloning a Git repo | [level-27-28](./level-27-28) |
| 28 → 29 | Git history (`git log -p`) | [level-28-29](./level-28-29) |
| 29 → 30 | Git branches | [level-29-30](./level-29-30) |
| 30 → 31 | Git tags & metadata | [level-30-31](./level-30-31) |
| 31 → 32 | Force-adding past `.gitignore` | [level-31-32](./level-31-32) |
| 32 → 33 | Bypassing uppercase shell | [level-32-33](./level-32-33) |
| 33 (Final) | Completion recap | [level-33-final](./level-33-final) |
