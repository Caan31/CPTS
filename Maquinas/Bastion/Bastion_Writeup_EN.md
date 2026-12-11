# Bastion — Hack The Box (CPTS Writeup)

**Platform:** Hack The Box
**Difficulty:** Easy
**OS:** Windows
**Machine author:** Not confirmed in the screenshots
**Date solved:** 2026-12-11
**Techniques:** Anonymous SMB · backup share · remote-mounting a VHD with 7-Zip · extracting SAM/SYSTEM without downloading the full backup · `secretsdump` · NTLM cracking with Hashcat · SSH · mRemoteNG (encrypted credentials) · `mremoteng_decrypt` · WinRM

---

## 1. Reconnaissance

Initial ping to confirm connectivity and TTL:

![ping](./Imagenes/01-ping.png)

🛠️ `ping -c 2 <IP>`: sends 2 ICMP echo-request packets. The **reply TTL (127)** is a typical hint of a **Windows** system (Linux usually replies with TTL 64, Windows with 128 — after network hops it shows up as 127).

Full port scan with Nmap:

```
nmap -sS -Pn -vvv --min-rate 5000 --open -n -p- -oN AllPorts 10.129.136.29
```

![nmap all ports](./Imagenes/02-nmap-allports.png)

🛠️ **Command breakdown:**
- `-sS`: **SYN** scan (stealthy, doesn't complete the TCP handshake).
- `-Pn`: skips host-discovery ping (assumes the host is up).
- `-vvv`: maximum verbosity, shows ports as they're found.
- `--min-rate 5000`: forces a minimum send rate of 5000 packets/sec to speed up the scan.
- `--open`: only shows open ports.
- `-n`: no DNS resolution.
- `-p-`: scans all 65535 ports.
- `-oN AllPorts`: saves output in normal format to the file `AllPorts`.

13 open ports: 22 (SSH), 135 (MSRPC), 139 (NetBIOS), 445 (SMB), 5985 (WinRM), 47001 (WinRM/HTTP), and a range of high dynamic RPC ports (49664-49670).

💡 **What is this and why does it matter?** An **open port 22/SSH on a Windows host** isn't Windows' default (this version doesn't ship SSH built in) — it indicates someone manually installed OpenSSH for Windows. That's an extra access path (besides SMB/WinRM) worth exploring in parallel.

Custom enumeration script (`enum-nmap`) summarizing the result in a readable table:

![enum-nmap](./Imagenes/03-enum-nmap-script.png)

---

## 2. Enumeration

Service version and default NSE script scan against the detected ports:

```
nmap -sS -Pn -sCV -T5 -n -p22,135,139,445,5985,47001,49664,49665,49666,49667,49668,49669,49670 -oN Ports 10.129.136.29
```

![nmap sCV](./Imagenes/04-nmap-sCV.png)

🛠️ `-sCV` combines `-sC` (default NSE scripts) and `-sV` (service version detection); `-T5` uses the most aggressive timing template.

Key findings:
- **Windows Server 2016 Standard 14393**, computer name **BASTION**.
- Workgroup `WORKGROUP` — **no Active Directory domain** on this box.
- `smb-security-mode`: **`guest` account enabled** and **SMBv1 message signing disabled**.

💡 **What is `smb-security-mode` and why does it matter?** It's an NSE script that reports the host's SMB negotiation security settings. `guest` being enabled means the server **accepts sessions without valid credentials**; signing being disabled means, in theory, an attacker could attempt an SMB relay attack (though that's not the path exploited on this box).

Checking anonymous/`guest` access to shares with NetExec:

```
netexec smb 10.129.136.29 -u 'guest' -p '' --shares
```

![netexec shares](./Imagenes/05-netexec-smb-guest-shares.png)

🛠️ **NetExec** (`netexec`, formerly CrackMapExec) is an enumeration/post-exploitation tool for Windows/Active Directory networks. The `smb` module with `-u 'guest' -p ''` (empty password) and `--shares` tries a **null/guest session** and, if successful, lists visible shares and their permissions.

The **`Backups`** share shows up with **`READ,WRITE`** permissions with no real authentication at all — a very dangerous configuration.

Connecting to the share with `smbclient`:

```
smbclient '//10.129.136.29/Backups' -U 'guest'
```

![smbclient backups](./Imagenes/06-smbclient-backups-share.png)

🛠️ `smbclient` opens an interactive FTP-like client against an SMB share; `-U 'guest'` forces guest authentication (no password, just press Enter when prompted).

Inside the share there's a `note.txt` file and a `WindowsImageBackup` folder. The note is downloaded and read with `smbclient`'s `get` command, then `cat`:

![note.txt](./Imagenes/07-note-txt.png)

> *"Sysadmins: please don't transfer the entire backup file locally, the VPN to the subsidiary office is too slow."*

💡 **This note is the box's central hint.** The full backup file weighs several gigabytes and the note explicitly says not to transfer it whole — in the machine's (fictional) real-world context, due to a slow VPN; for an attacker, it's a signal to find a way to **selectively read** the backup's content without downloading it in full.

Exploring the backup's structure leads to two `.vhd` (Virtual Hard Disk) files inside `WindowsImageBackup\L4mpje-PC\Backup 2019-02-22 124351\`:

![WindowsImageBackup contents](./Imagenes/08-windowsimagebackup-contents.png)

One VHD is only 36 MB (likely the boot/EFI partition) and the other is **~5 GB** — almost certainly the full image of the system's `C:` volume (this is the structure `Windows Server Backup` generates).

---

## 3. Initial access

HTB VPN connection confirmed (OpenVPN Connect):

![OpenVPN connected](./Imagenes/09-openvpn-connected.png)

Instead of copying the 5 GB `.vhd` locally — exactly what the note explicitly asked **not** to do — the share is accessed directly via its UNC path from Windows Explorer:

![Explorer on the Backups share](./Imagenes/10-explorer-backup-share.png)

```
\\10.129.136.29\Backups\WindowsImageBackup\L4mpje-PC\Backup 2019-02-22 124351\
```

The larger `.vhd` is opened **directly with 7-Zip over the network path**, without copying it to local disk first:

![7-Zip opening the VHD](./Imagenes/11-7zip-opening-vhd.png)

7-Zip treats the `.vhd` as a file container (just like it would a `.zip`) and virtually mounts the NTFS filesystem it contains, allowing navigation through its folder structure as if it were a normal disk:

![VHD root in 7-Zip](./Imagenes/12-7zip-vhd-root.png)

### What is a VHD, and why can 7-Zip open it without mounting it as a disk?

A **`.vhd`** (Virtual Hard Disk) file is a binary container that stores, block by block, the complete contents of a virtual hard drive — including its partition table and internal NTFS filesystem. It's normally "mounted" as another drive on the OS (`Discmgmt.msc` or `Mount-VHD` in PowerShell), but this requires administrative privileges and, above all, **downloading the entire file first**.

**7-Zip**, just like it does with `.zip`/`.iso` files, knows how to **parse the VHD format** and read its internal filesystem directly without mounting it as an OS drive or downloading it whole: it only needs to read the blocks containing the file table (MFT) and, afterward, only the blocks of the specific files to be extracted. This allows **browsing and extracting individual files from a multi-GB VHD hosted on a network (UNC) path, reading only a few KB/MB** of the total — solving exactly the constraint the sysadmins' note imposed.

Navigating to `Windows\System32\config`, the folder where Windows keeps its registry hives, including local credentials:

![System32/config in 7-Zip](./Imagenes/13-7zip-system32-config.png)

Only the **`SAM`** and **`SYSTEM`** files are extracted (just a few MB total, versus the 5 GB full VHD) and served from an auxiliary Windows machine via a simple Python HTTP server, then downloaded with `wget` from the Linux attacking machine:

![wget SAM and SYSTEM](./Imagenes/14-wget-sam-system.png)

With both registry files local, password hashes are extracted with Impacket:

```
secretsdump.py -sam SAM -system SYSTEM LOCAL
```

![secretsdump local hashes](./Imagenes/15-secretsdump-local-hashes.png)

🛠️ **`secretsdump.py`** (part of the **Impacket** suite) reconstructs and decrypts the **SAM** database (Security Account Manager, where Windows stores local account hashes) using the **bootKey**, a key derived from several values stored in the **SYSTEM** hive. The `LOCAL` flag tells it to work on locally-extracted registry files (instead of connecting live to a remote host over SMB/RPC).

Local NTLM hashes are obtained for `Administrator`, `Guest`, and — crucially — the user **`L4mpje`** — the profile name seen earlier in the backup path (`L4mpje-PC`).

### What is NTLM, and why can it be cracked offline?

An **NTLM hash** is the result of applying MD4 to the password (in UTF-16LE), with no salt. This means that, given the hash, an attacker can **try offline** millions of candidate passwords (from a wordlist like `rockyou.txt`), computing their NTLM hash and comparing it, without ever contacting the server or risking an account lockout from failed attempts.

The `L4mpje` hash is cracked with Hashcat, using mode **1000** (NTLM) against `rockyou.txt`:

```
hashcat -m 1000 hash /usr/share/wordlists/rockyou.txt
```

![hashcat starting](./Imagenes/16-hashcat-start.png)

![hashcat cracked password](./Imagenes/17-hashcat-cracked-password.png)

🔒 Plaintext password intentionally omitted.

With that password, a connection is made via **SSH** (recalling that port 22 was open, an unusual finding noted during reconnaissance):

```
ssh L4mpje@10.129.136.29
```

![ssh L4mpje](./Imagenes/18-ssh-l4mpje.png)

![shell as L4mpje](./Imagenes/19-shell-l4mpje.png)

Access confirmed as the user `L4mpje` on the host `BASTION`.

### User flag

![user.txt](./Imagenes/20-user-flag.png)

🔒 Flag content intentionally omitted.

---

## 4. Privilege escalation

Enumerating installed software in `Program Files (x86)` reveals **mRemoteNG**:

![mRemoteNG installed](./Imagenes/21-mremoteng-installed.png)

🛠️ **mRemoteNG** is an open-source remote connections manager that lets you administer multiple RDP, VNC, SSH, etc. sessions from a single interface, storing each connection's credentials in its own encrypted configuration file.

HackTricks is consulted for the exact procedure to extract credentials from remote-connection managers:

![HackTricks mRemoteNG](./Imagenes/22-hacktricks-mremoteng.png)

The `L4mpje` user's configuration file is located:

![confCons.xml location](./Imagenes/23-confcons-xml-location.png)

```
C:\Users\L4mpje\AppData\Roaming\mRemoteNG\confCons.xml
```

Its content is dumped with `type`:

![confCons.xml content](./Imagenes/24-confcons-xml-content.png)

The XML contains (at least) two saved connections: one with `Username="Administrator"` whose `Password` field is **encrypted**, and another to `192.168.1.75` with the user `L4mpje`.

### What is mRemoteNG's encryption, and why can it be reversed without knowing the master password?

mRemoteNG encrypts each saved connection's `Password` field with **AES** (in whichever mode is configured, typically GCM or CBC depending on the version), deriving the encryption key from a **master password**. If the user **didn't configure** a custom master password, mRemoteNG uses a **fixed, publicly known default string** (hardcoded into the application's own binary).

Tools like **`mremoteng_decrypt.py`** implement the exact same encryption scheme (algorithm, mode, key derivation) that mRemoteNG uses, so they can **decrypt the `Password` field** of any `confCons.xml` that uses the default master password, without needing to know it or brute-force it — simply by reversing the documented encryption.

```
python3 mremoteng_decrypt.py -s <encrypted_Password_blob>
```

![mremoteng_decrypt](./Imagenes/25-mremoteng-decrypt.png)

🔒 `Administrator`'s plaintext password intentionally omitted.

The decrypted credential is validated against the WinRM service with NetExec:

```
netexec winrm 10.129.136.29 -u 'administrator' -p '<decrypted_password>'
```

![netexec winrm Pwn3d](./Imagenes/26-netexec-winrm-admin-pwned.png)

🛠️ **`Pwn3d!`** is the marker NetExec uses when, besides validating the credential, it confirms the account has sufficient privileges for a remote administrative session (here, over WinRM).

Interactive shell with **`evil-winrm`**:

```
evil-winrm -u 'administrator' -p '<decrypted_password>' -i 10.129.136.29
```

![evil-winrm Administrator](./Imagenes/27-evil-winrm-administrator-shell.png)

🛠️ **`evil-winrm`** is a Ruby-based **WinRM** (Windows Remote Management, the protocol behind PowerShell Remoting) client that makes it easy to get an interactive remote PowerShell shell by authenticating with a username/password or an NTLM hash.

Access confirmed as `Administrator`.

---

## 5. Post-exploitation and flags

- 🔒 **user.txt**: obtained on `L4mpje`'s desktop after SSH access. Content intentionally omitted.
- 🔒 **root.txt**: obtained on `Administrator`'s desktop after `evil-winrm` access. Content intentionally omitted.

![root.txt](./Imagenes/28-root-txt.png)

---

## 6. Lesson learned and defensive recommendations

This box demonstrates how a poorly protected backup share can completely compromise a system, **even when the attacker can't (or shouldn't) transfer the full backup files** — a bandwidth restriction is not a real security mitigation if the content can still be read selectively.

**Recommendations:**
- Never expose SMB shares with anonymous/`guest` **read-and-write** access, much less if they contain full system backups.
- Restrict access to backup shares to authenticated service accounts with least privilege (read-only, never write, for anything other than the backup process itself).
- Don't reuse passwords between service/backup accounts and real user accounts, and don't assume a backup "is just for recovery" and therefore doesn't need the same protection as the production system.
- Avoid storing credentials in remote-connection managers (mRemoteNG, RDCMan) without configuring a **strong, custom master password** — never rely on the application's default.
- Enforce SMB message signing and disable SMBv1 on all hosts, even if it isn't the exploitation path on this particular box.
- Apply strong password policies: `L4mpje`'s password fell to a public wordlist (`rockyou.txt`) in seconds.

---

## 7. Tool and command glossary

| Tool/Command | Purpose |
|---|---|
| `ping` | Check connectivity and estimate the remote OS from the reply TTL. |
| `nmap` | Port scanning and service/version detection (`-sS`, `-Pn`, `-sCV`, `-p-`). |
| `netexec` (NetExec) | Enumeration and credential validation against SMB/WinRM in Windows environments. |
| `smbclient` | Interactive client to browse and download files from an SMB share. |
| `7-Zip` | Archiver/extractor able to read a `.vhd`'s contents as a container file, without mounting it. |
| `secretsdump.py` (Impacket) | Extracts and decrypts credential hashes from SAM/SYSTEM hives. |
| `hashcat` | Hash cracking via dictionary/brute force (mode `-m 1000` = NTLM). |
| `ssh` | Encrypted remote command-line access; here, over an OpenSSH-for-Windows service. |
| `mRemoteNG` | Remote connections manager (RDP/VNC/SSH) with its own encrypted credential store. |
| `mremoteng_decrypt.py` | Script that replicates mRemoteNG's encryption scheme to decrypt saved passwords. |
| `evil-winrm` | WinRM client for obtaining an interactive remote PowerShell shell. |

---

## 8. Attack flow

```mermaid
flowchart TD
    A[Enumerate SMB with a guest/anonymous session] --> B{Is the Backups share<br/>readable/writable?}
    B -- No --> B1[Look for another vector]
    B -- Yes --> C[Read note.txt:<br/>don't download the full backup]
    C --> D[Locate .vhd files inside WindowsImageBackup]
    D --> E[Open the .vhd directly with 7-Zip<br/>over the UNC path, without copying it]
    E --> F[Extract only SAM and SYSTEM from<br/>Windows/System32/config]
    F --> G[secretsdump.py -sam -system LOCAL<br/>→ local NTLM hashes]
    G --> H[Hashcat -m 1000 + rockyou<br/>→ L4mpje's password]
    H --> I[SSH as L4mpje → user.txt]
    I --> J{Is mRemoteNG installed?}
    J -- No --> J1[Look for another escalation path]
    J -- Yes --> K[Read confCons.xml:<br/>Administrator's encrypted credential]
    K --> L[mremoteng_decrypt.py<br/>→ plaintext password]
    L --> M[netexec/evil-winrm as Administrator]
    M --> N[root.txt — Full compromise]
```

---

*Written by [Arabot](https://github.com/Caan31) · Hack The Box · CPTS practice · 2026*
