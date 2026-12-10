# Writeup — RootMe (TryHackMe)

[🇪🇸 Español](README.md) · 🇬🇧 English

After the labs I built myself (the [homelab](../00-homelab), [Metasploitable2](../01-pentest-metasploitable2) and [Active Directory](../02-active-directory-lab)) and the [DC-1 web pentest](../03-dc1-vulnhub), I wanted to solve a guided **TryHackMe** room to keep practising the full chain of a web attack: **RootMe**. It's a beginner-friendly Linux machine with the tagline "Can you root me?", and it covers exactly what I want to nail down for the **eJPTv2**: web enumeration, getting a shell through a badly protected file upload, and escalating to root.

> **Authorised environment.** RootMe is an official TryHackMe room, meant for practice. The attack runs against the machine the platform deploys, over its VPN. None of these techniques should be used against systems you don't own.

> **About the flags.** TryHackMe asks people not to publish room answers, so in this writeup I explain the method and where each flag lives, but I don't include its value.

> **Note on the IP.** TryHackMe assigns a new IP every time you deploy the machine, so the one in the commands and screenshots will differ from yours. I'm using the one I got.

> **Executive report (PDF).** This writeup is the technical version. The executive report, with professional layout, document control, severity levels and mitigations, is here (in Spanish): **[Informe-ejecutivo-RootMe.pdf](Informe-ejecutivo-RootMe.pdf)**.

---

## Table of contents

- [1. Summary](#1-summary)
- [2. Reconnaissance](#2-reconnaissance)
- [3. Web enumeration](#3-web-enumeration)
- [4. Access: file upload bypass + reverse shell](#4-access-file-upload-bypass--reverse-shell)
- [5. Privilege escalation: SUID on python](#5-privilege-escalation-suid-on-python)
- [6. Lessons learned](#6-lessons-learned)
- [7. Tools](#7-tools)

---

## 1. Summary

| Phase | What I did | Result |
|---|---|---|
| Reconnaissance | nmap + whatweb | Apache on Ubuntu, web on port 80 |
| Web enumeration | gobuster | Found `/panel` (upload form) and `/uploads` |
| Access | File upload with extension bypass (`.phtml`) + PHP reverse shell | Shell as `www-data` |
| Escalation | `python` binary with the SUID bit | Shell as `root` |

The machine falls through a **badly filtered file upload** (it blocks `.php` but not `.phtml`) that lets you drop a webshell, and once inside, through a **misconfigured SUID binary** (`python`) that turns the web user into root.

## 2. Reconnaissance

Port and service scan with nmap:

```bash
nmap -sC -sV <IP>
```

Two ports show up: **22 (SSH)** and **80 (HTTP)**. Port 80 is the obvious way in, so I fingerprinted the web with whatweb:

```bash
whatweb http://<IP>
```

An **Apache 2.4.41 on Ubuntu**, with the title "HackIT - Home". Nothing to exploit in the server itself, so it's time to enumerate the application.

## 3. Web enumeration

I ran gobuster to discover paths, first with a small wordlist and then with a bigger one, also trying file extensions:

```bash
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -x php,html,txt
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt
```

The interesting part shows up quickly: a **`/panel`** directory and an **`/uploads`** one.

![gobuster discovers the /panel and /uploads directories](img/web-enum-gobuster.png)

`/panel` turned out to be a **file upload form**, and `/uploads` the folder where the files land. "I can upload a file" plus "I know where it's stored and I can open it" is the classic recipe for dropping a webshell.

## 4. Access: file upload bypass + reverse shell

The plan is to upload a **PHP shell** and open it from `/uploads` so it runs on the server. I generated a PHP reverse shell (the classic PentestMonkey one) with [revshells.com](https://www.revshells.com), setting my VPN IP and port 4444, and saved it as `shell.php`.

The catch: the panel **blocks `.php` files**. But the filter is weak and only looks at that one extension, so I got around it by renaming the file to an alternative extension that Apache also runs as PHP:

```bash
mv shell.php shell.phtml
```

I uploaded `shell.phtml` through the panel and the site confirmed the file had been uploaded successfully. Before opening it, I set a listener on Kali:

```bash
nc -lvnp 4444
```

And triggered the shell by visiting the uploaded file:

```
http://<IP>/uploads/shell.phtml
```

The listener caught the connection: I was in as **`www-data`**, the web server user.

![Shell received as www-data and enumeration of /home](img/shell-www-data.png)

From there I enumerated the system and found the first flag (**user.txt**) in the user's home directory.

> **Why the bypass works.** The server decides whether to run a file as PHP based on its extension, and Apache is configured to treat `.phtml` (and others like `.php5`) as PHP too. If the upload filter only forbids `.php` but the server executes more extensions, a simple rename defeats the control.

## 5. Privilege escalation: SUID on python

As `www-data`, I looked for a way up. First, binaries with the **SUID** bit (they run with their owner's privileges, usually root):

```bash
find / -perm -4000 -type f 2>/dev/null
```

Among the normal binaries, one stands out where it shouldn't: **`/usr/bin/python`**. An interpreter with SUID is a straight path to escalation, because it can run arbitrary code with the owner's privileges.

Following [GTFOBins](https://gtfobins.github.io/gtfobins/python/#suid), I used python to spawn a root shell. This is where I hit an important detail: my first attempt fell short.

```bash
# First attempt: stays as www-data
/usr/bin/python -c 'import os; os.execl("/bin/sh","sh")'
```

Spawning the shell on its own **drops the privileges** back to `www-data` (`/bin/sh` discards the elevated euid). The way that actually works is to **force the uid to 0 first**:

```bash
/usr/bin/python -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

![Escalation to root abusing the SUID on python with os.setuid(0)](img/privesc-python-suid.png)

With `os.setuid(0)` the shell opens as **root**, and from there I read the final flag (**root.txt**) in `/root`. Room complete.

## 6. Lessons learned

What I take away from this room:

- **Blocking `.php` isn't filtering uploads.** If the server also runs `.phtml` or `.php5`, forbidding a single extension is worthless. What actually protects you is allowing only a closed list of types, checking the file's real content, and storing uploads outside the web root or without execute permission.
- **One stray SUID can cost you the whole machine.** An interpreter like `python` with the SUID bit set is, flat out, handing over root. That's why it's worth reviewing every so often which binaries have it and keeping only the ones that truly need it.
- **It didn't work on the first try, and I'm glad.** Spawning the shell from python on its own kept dropping me back to `www-data`, because the system discards the privileges if you don't set the uid first. Having to stop and work out why it failed, and landing on `os.setuid(0)`, taught me a lot more than if the first command had just worked.

## 7. Tools

- **nmap** — port and service reconnaissance.
- **whatweb** — web technology fingerprinting.
- **gobuster** — path and directory discovery.
- **revshells.com** — generating the PHP reverse shell.
- **netcat (nc)** — listener to catch the shell.
- **GTFOBins** — reference for abusing the SUID binary.

---

**Room:** [RootMe](https://tryhackme.com/room/rrootme) (TryHackMe) · Difficulty: easy.
