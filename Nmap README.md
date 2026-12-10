TryHackMe: Nmap Basic Port Scans
This repository documents my walkthrough and notes for the Nmap Basic Port Scans room on TryHackMe (part of the Introduction to Network Security module).
Summary of Tasks Covered
1. Task 1 — Introduction: Set up the AttackBox and target Lab Machine environment and reviewed where port scanning fits within Nmap's 9-step reconnaissance workflow.
2. Task 2 — TCP and UDP Ports: Explored default service ports (⁠DNS⁠ on UDP 53, ⁠SSH⁠ on TCP 22) and the six Nmap port states (⁠open⁠, ⁠closed⁠, ⁠filtered⁠, ⁠unfiltered⁠, ⁠open|filtered⁠, ⁠closed|filtered⁠).
3. Task 3 — TCP Flags: Reviewed the 24-byte RFC 793 TCP header and the six control flags (⁠URG⁠, ⁠ACK⁠, ⁠PSH⁠, ⁠RST⁠, ⁠SYN⁠, ⁠FIN⁠) used to initiate and reset connections.
4. Task 4 — TCP Connect Scan (⁠-sT⁠): Examined full TCP 3-way handshake scanning (⁠SYN⁠ → ⁠SYN/ACK⁠ → ⁠ACK⁠ → ⁠RST/ACK⁠) in Wireshark and scanned ⁠MACHINE_IP⁠ to identify open ports (⁠21/ftp⁠, ⁠22/ssh⁠, ⁠53/domain⁠, ⁠80/http⁠).
5. Task 5 — TCP SYN Scan (⁠-sS⁠): Compared half-open stealth scanning against ⁠-sT⁠ packet captures and confirmed open services without completing full TCP sessions.
6. Task 6 — UDP Scan (⁠-sU⁠): Analyzed connectionless UDP probing (⁠nmap -sU --top-ports 10⁠) and observed ⁠ICMP Type 3, Code 3⁠ (Port Unreachable) responses for closed ports (such as ⁠161/snmp⁠).
7. Task 7 — Fine-Tuning Scope and Performance: Practiced customizing port ranges (⁠-p5000-5500⁠), timing templates (⁠-T0⁠ through ⁠-T5⁠), packet rates (⁠--min-rate⁠ / ⁠--max-rate⁠), and probe parallelization (⁠--min-parallelism=64⁠).
8. Task 8 — Summary: Compiled a command-line cheat sheet covering TCP Connect, TCP SYN, and UDP scan options for network reconnaissance.
Files in This Repository
￼ ⁠Nmap_Basic_Port_Scans_Documentation.pdf⁠ — Complete structured lab documentation with task explanations, terminal outputs, reference tables, and embedded screenshots from Tasks 1–8.
