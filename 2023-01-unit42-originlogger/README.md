🕵️‍♂️ Anatomy of an Infostealer Attack: Analyzing Malicious Network Traffic in Wireshark
I recently completed the Palo Alto Networks Unit 42 Wireshark Quiz, investigating an OriginLogger (Agent Tesla variant) infostealer infection from start to finish.
Here is a step-by-step breakdown of how I traced the attack lifecycle through the packet capture:

1️⃣ Initial Access & Masquerading (HTTP)
The infection began with a GET request to savory[.]com[.]bd/sav/Ztvfo.png. Although the HTTP header claimed Content-Type: image/png, inspecting the TCP stream showed it lacked the universal PNG magic bytes (89 50 4E 47 / ‰PNG). 
Instead, it contained repeating obfuscated ASCII strings—a classic sign of an XOR-encoded payload hiding behind a fake image extension.

2️⃣ Host Profiling (ARP & NBNS/Browser)
By pivoting to the Ethernet layer and filtering for nbns or smb or smb2, I mapped the compromised internal host:
🔹 Private IP: 192.168.1.27
🔹 MAC Address: bc:ea:fa:22:74:fb
🔹 Host Name: DESKTOP-WIN11PC

3️⃣ Data Exfiltration (Unencrypted SMTP)
Following the subsequent SMTP stream (tcp.stream eq 2) revealed the malware actively exfiltrating stolen data to zaritkt@arhitektondizajn[.]com. Because the traffic was unencrypted, the full payload was visible in plain text:
🔹 System Reconnaissance: Windows user (windows11user), OS build (Windows 11 Pro), hardware specs (i5-13600K, 32 GB RAM), and public IP (173.66.46.112).
🔹 Credential Harvesting: Saved email credentials from Thunderbird and stored website logins from Microsoft Edge (Chromium).

3️⃣ quiz answers:
Victim’s IP address?
-192.168.1.27
Victim’s MAC address?
-bc:ea:fa:22:74:fb
Victim’s Windows host name?
- DESKTOP-WIN11PC
Victim’s Windows user account name?
-windows11user
When did the malicious traffic start in UTC?
-5 Jan 2023 22:51:31
What is the public IP address of the victim’s host?
-173.66.46.112
How much RAM does the victim’s host have?
-32GB
What type of CPU is used by the victim’s host?
-Intel(R) Core(TM) i5-13600K
What type of account login data was stolen by the malware?
-login credentials and browser data

💡 Key Takeaway: Never rely solely on file extensions or MIME types to verify traffic safety—always inspect file signatures (magic bytes) and monitor outbound protocols like SMTP for unexpected data exfiltration.


#CyberSecurity #ThreatHunting #Wireshark #SOC #MalwareAnalysis #NetworkSecurity #IncidentResponse #BlueTeam #InfoSec