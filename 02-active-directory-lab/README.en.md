# 🏛️ Active Directory Pentest — Home lab

[🇪🇸 Español](README.md) · 🇬🇧 English

After the [Metasploitable2 pentest](../01-pentest-metasploitable2), I wanted to take the lab into the territory that really dominates corporate networks: **Windows and Active Directory**. I built my own domain from scratch, configured it with the misconfigurations you see most often in the real world, and compromised it end to end, placing myself in the position of an attacker who has already gained a foothold inside the internal network. This work is part of my **eJPTv2** preparation and my portfolio.

> ⚠️ **Controlled, authorized environment.** Everything was done on a lab of my own, isolated from the internet. The domain and its accounts are fictitious and were deliberately configured as vulnerable, for learning purposes. None of these techniques should be used against systems you don't own.

> 🔒 **Confidentiality.** The server's real administrative credentials (domain administrator account and DSRM password) do not appear in this document. The compromised accounts' passwords are not shown in clear either: they are described by the type of weakness, which is what matters for the analysis.

> **Executive report (PDF).** This writeup is the technical version. The executive report, with professional layout, document control, severity levels and mitigations, is here (in Spanish): **[Informe-ejecutivo-AD.pdf](Informe-ejecutivo-AD.pdf)**.

---

## 📑 Table of contents

- [1. Scope](#1-scope)
- [2. Methodology](#2-methodology)
- [3. Lab environment](#3-lab-environment)
- [4. Building the domain](#4-building-the-domain)
- [5. Vulnerable domain configuration](#5-vulnerable-domain-configuration)
- [6. Reconnaissance and enumeration](#6-reconnaissance-and-enumeration)
- [7. Issues and resolution](#7-issues-and-resolution)
- [8. Executive summary](#8-executive-summary)
- [9. Findings and attacks](#9-findings-and-attacks)
- [10. Recommendations and mitigations](#10-recommendations-and-mitigations)
- [11. Conclusions](#11-conclusions)
- [12. Tools](#12-tools)

---

## 1. Scope

- **Target:** a domain controller (DC) of the `Lab.local` domain, on an isolated host-only network.
- **Target IP:** `192.168.56.10` (private lab address).
- **Attacker:** a Kali machine on that same network (`192.168.56.x`).
- **Starting point:** access to the internal network, but **no credentials** of any kind. This is the classic internal Active Directory pentest scenario.
- **Authorization:** the lab is mine and is isolated from the internet.

## 2. Methodology

I followed the usual Active Directory attack chain, from start to finish:

1. Build the domain: install Windows Server, promote it to domain controller and give it a static IP.
2. Introduce misconfigurations representative of the real world.
3. Recon and enumerate the target from Kali.
4. Attack without credentials: AS-REP Roasting.
5. Attack with a foothold: Kerberoasting and password spraying.
6. Document the findings, their impact and their mitigations.

## 3. Lab environment

- **Virtualization:** VirtualBox, with the machines' disks on an external drive to avoid overloading the host.
- **Host:** Windows laptop, Intel i7-9750H with 8 GB of RAM.
- **Network:** isolated host-only network (`192.168.56.0/24`), no internet access.

| Machine | Role | System | RAM | IP |
|---|---|---|---|---|
| Server | Domain controller (`Lab.local`) | Windows Server 2022 Standard (Desktop Experience), 180-day evaluation | 2048 MB *(3072 initially)* | `192.168.56.10` (static) |
| Kali | Attack machine | Kali Linux | 3072 MB | `192.168.56.x` |

![Domain controller configuration in VirtualBox: Windows Server 2022 on a host-only adapter](img/entorno-dc-vm.png)

> 💡 The memory split (2 GB for the server and 3 GB for Kali) is deliberately tight. With 8 GB on the host, you have to reserve about 3 GB for the Windows host itself, or the system runs out of memory with both machines powered on at once.

## 4. Building the domain

The domain controller was set up in four steps:

1. Clean install of **Windows Server 2022** on a new machine.
2. Installation of the **AD DS** role (Active Directory Domain Services) from Server Manager.
3. Promotion to domain controller, creating a new forest: **`Lab.local`**.
4. Network configuration: **static IP** `192.168.56.10`, netmask `255.255.255.0` and DNS pointing to itself (`127.0.0.1`). A domain controller must always have a static IP and act as its own DNS server.

Once finished, the server is operational as a DC, with the **AD DS** and **DNS** roles active.

## 5. Vulnerable domain configuration

To have realistic targets, I used PowerShell to create several accounts that reproduce the bad practices most common in real domains.

### 5.1. User without Kerberos pre-authentication (AS-REP Roasting)

- **Account:** `alopez`.
- **Flaw:** **Kerberos pre-authentication** was disabled (`DoesNotRequirePreAuth`).
- **Why it's exploitable:** normally, to request a Kerberos ticket you first have to prove you know the password. If an account doesn't require that pre-authentication, anyone can request its ticket with no credentials, and the response comes encrypted with a derivative of the user's password, which can then be cracked *offline*.

### 5.2. Service account with an SPN (Kerberoasting)

- **Account:** `svc_sql`, with the SPN `MSSQL/sql.Lab.local:1433`.
- **Flaw:** a service account with an SPN and a weak password, the kind found in any public wordlist.
- **Why it's exploitable:** any authenticated domain user can request the service ticket (TGS) of an account that has an SPN. That ticket travels encrypted with a derivative of the account's password, so a weak password eventually falls to a dictionary attack.

### 5.3. Users with a shared weak password (password spraying)

- **Accounts:** `mgarcia`, `jrodriguez` and `cfernandez`.
- **Flaw:** they share a weak, predictable password built on the *season + year* pattern.
- **Why it's exploitable:** password spraying means trying a single very common password against many users, so the account lockout isn't triggered. A pattern like season + year is among the first things an attacker tries at a Spanish company.

## 6. Reconnaissance and enumeration

With Kali now on the same network as the domain controller, the first step is recon: finding out what the target exposes before touching it.

**Port and service scan:**

```bash
sudo nmap -Pn -n -sV 192.168.56.10
```

![nmap scan of the domain controller: the ports characteristic of Active Directory](img/nmap-dc.jpg)

| Port | Service | What it tells us |
|---|---|---|
| 53 | DNS | The DC is also the domain's DNS server |
| 88 | Kerberos | Domain authentication |
| 135 | RPC | Endpoint mapper |
| 139 / 445 | NetBIOS / SMB | Shares and enumeration |
| 389 / 636 | LDAP / LDAPS | The directory itself |
| 464 | kpasswd | Kerberos password changes |
| 593 | RPC over HTTP | |
| 3268 / 3269 | Global catalog (LDAP/LDAPS) | |
| 5985 | WinRM | Remote access, if credentials are obtained |

> 🎯 A handy tip: seeing **88 (Kerberos), 389/636 (LDAP), 3268/3269 (global catalog) and 53 (DNS)** together is enough to recognize a domain controller at a glance.

**SMB enumeration** (with `netexec`) confirms the domain (`Lab.local`), the system (Windows Server 2022) and two security details that work in the server's favor: SMB signing is required (which closes off *SMB relay* attacks) and SMBv1 is disabled (no legacy protocol for EternalBlue to exploit).

I also tried to list the users with an anonymous session. The server allows the connection but doesn't hand over the user list, which is exactly how a well-configured DC should behave. So for the next phases I worked from a list of likely names; in a real engagement, those names come from OSINT (corporate emails, LinkedIn, the company's username format).

## 7. Issues and resolution

The build had its hiccups. I document them because solving them was, for me, the most instructive part of the project.

**Not enough memory on the host.** With 8 GB of RAM, keeping the DC and Kali powered on at once pushed the limit. I solved it by lowering the server to 2 GB and Kali to 3 GB, leaving about 3 GB for the Windows host. A DC at rest runs fine on 2 GB.

**The server booted without a valid IP (169.254.x.x).** `ipconfig` showed an "automatic configuration" address (APIPA), the one Windows assigns itself when it can't find a network. The DC had ended up on a different network than Kali, so they couldn't see each other. The fix was to assign it a static IP from the command line, since the GUI wouldn't save the change:

```powershell
netsh interface ip set address name="Ethernet" static 192.168.56.10 255.255.255.0
netsh interface ip set dns name="Ethernet" static 127.0.0.1
```

> 🔧 The underlying lesson: a domain controller must never rely on DHCP. It needs a static IP and must point to itself as DNS; otherwise the domain doesn't work properly.

**nmap aborted while scanning.** The scan died with an `Assertion 'new_reqs.empty()' failed` in its DNS resolver, a known bug in version 7.991. It's avoided with the **`-n`** flag, which tells nmap not to resolve names; as a bonus, the scan runs faster.

## 8. Executive summary

Starting from access to the internal network with no credentials at all, valid credentials for several domain users were obtained by chaining three classic Active Directory attacks:

| Attack | Compromised account | Cause |
|---|---|---|
| AS-REP Roasting | `alopez` | Account without Kerberos pre-authentication |
| Kerberoasting | `svc_sql` | Service account with an SPN and a weak password |
| Password spraying | `mgarcia`, `jrodriguez`, `cfernandez` | Shared weak password (season + year) |

The revealing part is that none of the three attacks needs a system vulnerability: they all rely on weak configurations and weak passwords. With that combination, an attacker goes from having nothing to controlling several domain accounts in a few minutes, and quietly, because Kerberos passwords are cracked *offline*, off the server and without leaving a trace on it.

## 9. Findings and attacks

Each attack is documented with its technique, the command used, the result and its impact.

| # | Attack | Affected account | Result | Severity |
|----|--------|-----------------|-----------|-----------|
| 1 | AS-REP Roasting | `alopez` | ✅ Credentials obtained | 🔴 High |
| 2 | Kerberoasting | `svc_sql` | ✅ Credentials obtained | 🔴 High |
| 3 | Password spraying | `mgarcia`, `jrodriguez`, `cfernandez` | ✅ 3 valid accounts | 🟠 Medium |

### 9.1. AS-REP Roasting — `alopez` 🔴 High

This attack requests the AS-REP ticket of a user that doesn't require pre-authentication and cracks the resulting hash offline. No starting credentials are needed.

Using a list of likely names, I requested the tickets from the controller:

```bash
impacket-GetNPUsers Lab.local/ -usersfile users.txt -no-pass -dc-ip 192.168.56.10 -outputfile asrep.txt
```

The DC returned a `$krb5asrep$` hash for `alopez`, the only account without pre-authentication. The rest responded with *"doesn't have UF_DONT_REQUIRE_PREAUTH set"*: they are protected.

![AS-REP Roasting: alopez's ticket is obtained with no credentials, while the other accounts show as protected](img/asrep-hash.jpg)

Then I prepared a small wordlist with patterns typical of a Spanish company (season + year) and cracked the hash with John:

```bash
john --wordlist=seasons.txt asrep.txt
```

**Result:** `alopez`'s password fell in seconds. It was, indeed, a season + year pattern.

**Impact:** from anonymous access we obtain valid credentials for a domain user. That turns an unprivileged entry point into a real foothold: from here you can already enumerate the directory as an authenticated user and launch Kerberoasting.

### 9.2. Kerberoasting — `svc_sql` 🔴 High

Now authenticated as any domain user (I used `alopez`), I requested the service ticket (TGS) of the accounts with an SPN to crack it offline:

```bash
impacket-GetUserSPNs 'Lab.local/alopez:<password>' -dc-ip 192.168.56.10 -request -outputfile kerberoast.txt
```

The server handed over `svc_sql`'s SPN and its ticket, a `$krb5tgs$` hash:

![Kerberoasting: the svc_sql service account exposes its SPN and its ticket (TGS), ready to be cracked offline](img/kerberoast-spn.jpg)

The hash was cracked with John and the rockyou wordlist:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt kerberoast.txt
```

**Result:** `svc_sql`'s password was recovered instantly; it was among the most common ones in public wordlists.

> ⚠️ `GetNPUsers` (AS-REP Roasting) and `GetUserSPNs` (Kerberoasting) look very similar in name, but they do different things. It's easy to mix them up.

**Impact:** a service account with an SPN and a weak password is a priority target. They usually have more privileges than a regular user, so compromising them brings an attacker much closer to full control of the domain.

### 9.3. Password spraying — `mgarcia`, `jrodriguez`, `cfernandez` 🟠 Medium

Password spraying tries a single common password against every user on the list, the opposite of brute force, so accounts don't get locked out. I sprayed a candidate password (the typical season + year pattern) across the whole user list:

```bash
netexec smb 192.168.56.10 -u users.txt -p '<candidate-password>' --continue-on-success
```

**Result:** three valid accounts in a single pass: `mgarcia`, `jrodriguez` and `cfernandez`, all with the same weak password. The remaining attempts failed with `STATUS_LOGON_FAILURE`.

**Impact:** when several users share a predictable password, a single controlled attempt is enough to take over multiple accounts at once, and very discreetly: one attempt per user doesn't trigger lockouts.

## 10. Recommendations and mitigations

Defenses for each finding:

- **AS-REP Roasting:** don't disable Kerberos pre-authentication unless genuinely necessary; if an account does require it, protect it with a long, strong password. Monitor requests for tickets without pre-authentication.
- **Kerberoasting:** use managed service accounts (**gMSA**), with long passwords (25+ characters) and automatic rotation; avoid SPNs on normal user accounts. Watch for bulk service-ticket requests.
- **Password spraying:** a strong password policy, account lockout after several attempts, multi-factor authentication (**MFA**) where possible, and eliminating predictable patterns. It's also worth reviewing passwords reused across users.

## 11. Conclusions

This lab walks, end to end, through how an attacker who reaches the internal network with no credentials can take over several domain accounts by chaining three very common Active Directory flaws. None of them requires sophisticated exploits: they all rely on weak configurations and weak passwords, which is precisely what is most common in practice.

The lessons I take away:

- The build phase teaches as much as the attack phase. Fighting with the network and the DC's static IP was, in essence, learning systems administration.
- Recognizing a DC by its ports and understanding why each attack works is worth more than memorizing commands.
- Defense almost always comes down to the same things: strong passwords, well-managed service accounts and Kerberos monitoring.

## 12. Tools

- **VirtualBox** — lab virtualization.
- **Windows Server 2022** — domain controller.
- **Kali Linux** — attack machine.
- **nmap** — port and service reconnaissance.
- **netexec** — SMB/LDAP enumeration and password spraying.
- **impacket** — `GetNPUsers` (AS-REP Roasting) and `GetUserSPNs` (Kerberoasting).
- **John the Ripper** — cracking the Kerberos hashes.
