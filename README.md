# Microsoft Defender and Windows Firewall Home Lab

## What this project is
I checked and tested the free security tools already built into Windows in my Windows 10 home-lab VM: Microsoft Defender Antivirus and Windows Defender Firewall. No paid tools were used.

Plain English: Defender is the guard that watches for bad files. The firewall is the gate that controls what programs can talk to the network.

## What I did
1. Checked Virus & threat protection showed no current threats.
2. Confirmed Real-time protection, Cloud-delivered protection, and Tamper Protection were ON.
3. Ran a Quick scan: 31,611 files scanned, 0 threats found.
4. Tested detection safely with the EICAR test file — a harmless fake test file made for antivirus testing — and checked Defender blocked it in Protection history.
5. Checked the firewall profiles: Domain, Private, and Public were ON.
6. Created a test inbound block rule for TCP port 4444 (Lab Test - Block Port 4444, all profiles) and confirmed it in the Inbound Rules list.

## Screenshots

### 1. Defender status — no current threats
![Defender status](01-defender-status.png)

### 2. Protection settings ON
![Defender settings](02-defender-settings.png)

### 3. Quick scan result — 0 threats found
![Quick scan result](03-quick-scan-results.png)

### 4. EICAR test file blocked
![EICAR blocked](04-eicar-blocked.png)

### 5. Firewall profiles ON
![Firewall status](05-firewall-status.png)

### 6. Test block rule for port 4444
![Firewall block rule](06-firewall-block-rule.png)

## Skills shown
- Endpoint protection checks
- Safe malware-detection testing with EICAR
- Windows Firewall profile and rule review
- Reading Protection history to confirm what was blocked
- Documenting security work clearly for a SOC portfolio

## Interview answer (short, in my own words)
“I tested Defender and the Windows Firewall in my Windows 10 home-lab VM. I checked the protection settings were on, ran a quick scan, used the safe EICAR test file to prove Defender blocks a threat, checked all three firewall profiles, and made a test block rule. Then I documented it with screenshots, with no private information showing.”
