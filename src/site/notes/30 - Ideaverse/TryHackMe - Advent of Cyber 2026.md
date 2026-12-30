---
{"dg-publish":true,"permalink":"/30-ideaverse/try-hack-me-advent-of-cyber-2026/","tags":["area/personal-development","area/career","keyword/cybersecurity"],"noteIcon":"","created":"2026-12-02T21:14:46.287-08:00","updated":"2026-12-18T00:00:22.799-08:00","ctime":"2026-12-02T21:14:46.287-08:00","mtime":"2026-12-18T00:00:22.799-08:00","dg-note-properties":{"created":"2026-12-02","type":["reference","project"],"tags":["area/personal-development","area/career","keyword/cybersecurity"],"up":["[[60 - Utilities/65 - Maps/Cybersecurity Map]]"],"growth":"seedling"}}
---

i did AoC 2022 & 2023 (& 17% of 2024)
# Prologue - Snowtrail
[room link](https://tryhackme.com/room/snowtrail) 
- repair 4k footage --> powerful computer that can process it quickly w/o slowing down = workstation
- search network log --> computer that manages the office network & is always on = server
- analyze damaged SSD --> pc that runs on its own battery = laptop
- restore image --> handle heavy processing w/o overheating = desktop
- IoT devices (smart speaker) do one specific job and connect to wi-fi; embedded devices (digital clock) don't need a connection

---

# Day 1 - User Accounts, Windows
[room link](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) 
- The **operating system** (or **OS**) sits between the user and the hardware. It translates hardware interaction--for example, typing on the keyboard--into a language the computer can understand, called binary.
- Your **user account** is your digital ID badge. This is how a computer knows who you are.
	- Your password is you swiping your digital ID badge. This is how a computer knows that you are who you say you are (***[[authentication\|authentication]]***). Learn more about this in [[30 - Ideaverse/TryHackMe - Advent of Cyber 2026#Day 2\|#Day 2]].
## Windows user architecture
- Windows OS has **groups** that determine user permissions. There are two main groups:
	- *Administrators*, with full access to the device, and
	- *Users*, with permission to use the computer and not much else.
- There are two user accounts built-in in Windows:
	- *Administrator* for setup and recovery, and
	- *Guest* for visitors.
- We're using two built-in tools:
	- *Local Users and Groups*, where you can review accounts & permissions, and
	- *Event Viewer*, where you can see every process on the machine.
- Two important event IDs:
	- 4720 - account created
	- 4624 - account logged in

# Day 2 - Password Security
[room link](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) 
**weak password** - one that an attacker can guess, crack, or find with minimal effort.
- The weak password habit you should change first? Sharing passwords. ==Especially== if the password is the same for something important, like your bank account or your email[^1].
**password manager** - secure password vault that generates a unique, random password for every account and stores them all
**master password** - password you use to login to your pwd manager
## password attacks
- **brute force:** trying every possible character combination systematically
	- defeat by having long pwds with diverse characters
- **dictionary attack:** testing a pre-built list of common words, phrases, and leaked passwords
	- defeat by not having dictionary words, common substitutions, or predictable patterns
- **credential stuffing:** reusing stolen username/password pairs across multiple services
	- defeat by not repeating passwords
## MFA
**Multi-Factor Authentication (MFA)** asks you to prove who you are with two or more **factors** from different categories:
1. *Something you know:* your password or PIN. can be stolen
2. *Something you have:* your phone, an authenticator app, or a hardware key. can be stolen
3. *Something you are:* your fingerprint or face. cannot be stolen, but can be replicated.

[^1]: If an attacker got access to your email, they can reset the passwords for all the other accounts they want access to. Make sure this password is strong, along with your master password.

# Day 3 - 

# Day 4 - Linux Command Basics
[room link]([TryHackMe | /home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)) 
- `pwd`, `ls`, `whoami`, `hostname` 
	- `ls -la` for hidden files

>[!info]- `uptime` tells you how long the system has been running since it last booted
> plus how many users are logged in and how busy it is.
>- add `-p` ("pretty") for a plain-English version.

# Day 10 - SQL injection
tk

# Day 11 - Prompt Injection


# Day 12 - Race Condition
[room link]([TryHackMe | Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)) 
knock knock! race condition.
"who's there?"
[Advent of Cyber learning recap](https://tryhackme.com/adventofcyber26/recap/shared?ref=19d44707f8cb) 

# Day 13 - SOC Fundamentals
[room link](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1) 
the difference between what you can prove (with evidence) and what you have concluded.
- jumping to conclusions is not helpful

# Day 14 - Malware
[room link]([TryHackMe | The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31)) 
- See how an **info stealer** lifts the passwords saved in your web browser
- Learn the everyday habits that stop it: a password manager, MFA, and careful downloads
- Watch a safe stand-in info stealer at work, and see a password manager shut it down
## malware
malicious software = a program written to do something harmful
### malware myths
- **"I'd know if my computer was infected."** Usually not. The most successful malware is designed to stay hidden and keep your computer working normally, so you have no reason to suspect anything.
- **"It only happens if you visit dodgy websites."** Ordinary, trustworthy-looking downloads, email attachments, and even ads on normal websites can carry it.
- **"Antivirus means I'm completely safe."** Antivirus is genuinely helpful and worth having, but it's a safety net, not a force field. New malware is created faster than any single tool can catch all of it. Your habits matter just as much.
- **"It's only a problem for big companies."** Everyday people are targeted constantly, precisely because their passwords, bank logins, and accounts are valuable and often less protected.
### malware types
| Type                       | In plain English                                           | Everyday analogy                                             |
| -------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| **Virus**                  | Hides inside a file or program and spreads when you run it | A cold that spreads when people share things                 |
| **Worm**                   | Spreads by itself across a network, no clicking needed     | A weed that spreads on its own                               |
| **Trojan**                 | Pretends to be something safe so you'll open it            | A gift box with something nasty inside                       |
| **Ransomware**             | Locks your files and demands payment to unlock them        | A burglar who changes your locks and charges you for the key |
| **Spyware / info stealer** | Quietly watches and steals your data                       | A pickpocket going through your pockets unnoticed            |
| **Adware**                 | Buries you in ads and tracks what you do                   | Junk mail that never stops                                   |

# Day 15 - Packet Analysis
[room link]([TryHackMe | Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)) 
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
- Spot an attacker's signature repeated across many packets

network traffic = devices sending each other messages
## packet
- an Internet envelope
- the messages devices send to each other over a network
### what does a packet have in it?
- from: source IP address
- to: destination IP address
- protocol tag
- message content
### PCAP
packet capture file = record of every packet that crossed a network during a set time
## protocols
shared language between devices

| protocol | used for                                                       |
| -------- | -------------------------------------------------------------- |
| HTTP     | loading web pages and using web-based control panels           |
| DNS      | turning domain name into IP address                            |
| TCP      | connection tunnel that carries HTTP from one device to another |

## using Wireshark
### screen sections
- **The packet list** (top), one row per packet
- **The packet details** (bottom-left), everything Wireshark knows about whichever packet we have selected in the list
- **The packet bytes** (bottom-right), the raw data behind that packet
### reading the packet list
| Column      | What it tells us                                              |
| ----------- | ------------------------------------------------------------- |
| No.         | The packet's position in the capture                          |
| Time        | When it was captured, relative to the start                   |
| Source      | The IP address that sent the packet                           |
| Destination | The IP address the packet was sent to                         |
| Protocol    | What language the packet is speaking, for example HTTP or DNS |
| Info        | A short, human-readable summary of what the packet is doing   |
### filters
`http`: all http-tagged packets
`http.request.uri == "/login"`: requests going to `/login` 
### follow a convo
right-click any request in the list and choose **Follow > HTTP Stream**.

# Day 16 - 
room link

# Day 17 - Log Analysis
room link

- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file

## 