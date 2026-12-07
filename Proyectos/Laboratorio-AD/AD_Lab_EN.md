# Active Directory Security Lab — arabot.local

> Building, attacking and hardening a Windows domain environment from scratch.

**Author:** Carlos Aragón (Arabot) · **Date:** December 2026 · **Domain:** arabot.local

📄 Full report in Word/PDF (ES/EN): [`Laboratorio_AD_Informe_ES.docx`](Laboratorio_AD_Informe_ES.docx) · [`Laboratorio_AD_Informe_ES.pdf`](Laboratorio_AD_Informe_ES.pdf) · [`AD_Lab_Report_EN.docx`](AD_Lab_Report_EN.docx) · [`AD_Lab_Report_EN.pdf`](AD_Lab_Report_EN.pdf)

---

## Executive summary

This project documents the design, deployment and full attack lifecycle of a self-built Active Directory lab (domain `arabot.local`), set up from scratch on Windows Server 2016 with two Windows 10 client workstations, in order to practice and demonstrate real-world internal Windows/AD penetration testing techniques in a legal, isolated environment.

The lab reproduces common insecure configurations found in real corporate environments (active broadcast name resolution, disabled SMB signing, credentials leaked in AD attributes, service accounts with SPNs, and misconfigured Kerberos settings), and on that basis nine distinct attack techniques were chained together, culminating in full domain compromise (Golden Ticket) and persistence via pass-the-ticket.

## Project objective

- Design and deploy a functional Active Directory domain (forest, DC, domain-joined clients).
- Practice the full internal pentest lifecycle: reconnaissance, name-resolution protocol exploitation, lateral movement, privilege escalation and full domain compromise.
- Document every technique with a clear methodology, real evidence and root-cause references.
- Produce defensive recommendations applicable to real corporate environments.

## Lab architecture

| Host | Role | Operating system | IP |
|---|---|---|---|
| DC-Arabot | Domain controller (arabot.local) | Windows Server 2016 | 192.168.181.144 |
| PC-Gelder | Client workstation (user: gelder) | Windows 10 | 192.168.181.145 |
| PC-Bilo | Client workstation (user: bilo) | Windows 10 | 192.168.181.146 |
| Kali Linux | Attacker machine | Kali Linux (rolling) | 192.168.181.129 |

![Lab architecture](Imagenes/00-arquitectura-laboratorio.png)

Domain user accounts and lab passwords used during testing (isolated environment, no internet access, educational purposes only):

| User | Lab password | Role |
|---|---|---|
| Administrator | Password1! | Domain administrator |
| gelder | Password2! | Standard user |
| bilo | Password3! | Standard user |
| test | Password4! | Test account |
| guest | Password5! | Guest account |

## Methodology

A typical incremental Active Directory compromise methodology was followed: starting from an attacker with no credentials on the internal network, privileges were progressively escalated until full domain control was achieved, chaining each technique with the information gathered in the previous one.

🛠️ Tools: Responder, Impacket (`ntlmrelayx.py`, `GetUserSPNs.py`, `GetNPUsers.py`, `ticketer.py`, `psexec.py`), CrackMapExec, John the Ripper, `rpcclient`, Mimikatz, `setspn`.

---

## Attack phases

### Phase 1 — Domain deployment and initial setup

**Objective:** Install Windows Server 2016 and deploy the Active Directory Domain Services (AD DS) role, creating the `arabot.local` forest.

**Procedure:** Windows Server 2016 was installed on DC-Arabot, the 🛠️ `Active Directory Domain Services` role was installed via Server Manager, and the server was promoted to domain controller. PC-Gelder and PC-Bilo were then joined to the domain.

**Outcome:** Fully operational `arabot.local` domain with one DC and two correctly joined clients.

![Windows Server 2016 install](Imagenes/01-instalacion-windows-server-2016.png)
![AD DS role install](Imagenes/02-instalacion-rol-ad-ds.png)
![arabot.local forest creation](Imagenes/03-creacion-bosque-arabot-local.png)
![Clients joined to domain](Imagenes/04-equipos-unidos-al-dominio.png)

### Phase 2 — LLMNR/NBT-NS/mDNS poisoning with Responder

**Objective:** Exploit broadcast name resolution (LLMNR, NBT-NS, mDNS), enabled by default on Windows, to capture NTLMv2 hashes in transit.

**Procedure:** 🛠️ `Responder` was launched on the attacker's interface (Kali). On a failed name-resolution request from PC-Gelder, Responder impersonated the requested host, forcing authentication and capturing the NTLMv2 hash of user `gelder`.

**Outcome:** NTLMv2 hash for `gelder` captured, ready for offline cracking.

![Responder LLMNR/NBT-NS active](Imagenes/05-responder-llmnr-nbtns-activo.png)
![Responder captures gelder NTLMv2](Imagenes/06-responder-captura-ntlmv2-gelder.png)

### Phase 3 — Credential cracking with John the Ripper

**Objective:** Recover the plaintext password from the captured NTLMv2 hash.

**Procedure:** The hash was processed with 🛠️ `John the Ripper` using a dictionary, recovering `gelder`'s plaintext password in seconds.

**Outcome:** Valid plaintext credentials for `gelder`.

![John cracks gelder's hash](Imagenes/07-john-crackea-hash-gelder.png)

### Phase 4 — SMB signing audit and NTLM Relay

**Objective:** Identify hosts without mandatory SMB signing and relay the captured NTLM authentication instead of merely cracking it.

**Procedure:** 🛠️ `CrackMapExec` audited SMB signing, confirming `SMB signing: False` on several hosts. 🛠️ `ntlmrelayx.py` (Impacket) relayed the NTLM authentication captured by Responder in real time to one of those hosts.

**Outcome:** Authenticated relay session confirmed with CrackMapExec (`Pwn3d!`).

![CrackMapExec SMB signing False](Imagenes/08-crackmapexec-smb-signing-false.png)
![CrackMapExec Pwn3d confirmation](Imagenes/09-crackmapexec-pwn3d-validacion.png)
![ntlmrelayx relay active](Imagenes/10-ntlmrelayx-relay-activo.png)

### Phase 5 — Post-relay exploitation: SAM dump and RCE

**Objective:** Leverage the relay session to extract local SAM hashes and execute arbitrary commands.

**Procedure:** 🛠️ `ntlmrelayx.py`'s SAM-dump module (via RemoteRegistry) extracted local hashes. The `-c` option executed a remote command, obtaining a SYSTEM reverse shell via a 🛠️ `Nishang` payload (`Invoke-PowerShellTcp`) served with `python3 -m http.server`.

**Outcome:** Local SAM hashes extracted and a SYSTEM reverse shell obtained without using any password.

![Relay dump SAM hashes](Imagenes/11-relay-dump-sam-hashes.png)
![ntlmrelayx command execution](Imagenes/12-ntlmrelayx-ejecucion-comando.png)
![SYSTEM reverse shell via relay](Imagenes/13-reverse-shell-system-via-relay.png)

### Phase 6 — NTDS.dit extraction (VSS)

**Objective:** Extract the hashes of every domain account from the DC.

**Procedure:** With domain admin credentials, 🛠️ `CrackMapExec --ntds vss` invoked the Volume Shadow Copy Service on the DC to extract `NTDS.dit`.

**Outcome:** Full NTLM hash dump for the entire domain.

![CrackMapExec NTDS vss](Imagenes/14-crackmapexec-ntds-vss.png)

### Phase 7 — RPC enumeration and AD credential leakage

**Objective:** Enumerate users via low-privilege RPC and detect credentials leaked in AD attributes.

**Procedure:** 🛠️ `rpcclient` enumerated users (`enumdomusers`) and queried account details (`queryuser`), revealing a plaintext password in the `Description` field.

**Outcome:** Additional credentials obtained with no exploit, purely due to poor admin practice.

![rpcclient enumdomusers](Imagenes/15-rpcclient-enumdomusers.png)
![Password in Description field](Imagenes/16-rpcclient-password-en-descripcion.png)

### Phase 8 — Kerberoasting and AS-REP Roasting

**Objective:** Obtain credentials for service accounts and accounts without Kerberos pre-authentication.

**Procedure:** An SPN was assigned with 🛠️ `setspn`. 🛠️ `GetUserSPNs.py` requested a TGS, cracked with John the Ripper. Separately, an account with pre-authentication disabled allowed 🛠️ `GetNPUsers.py` to capture an AS-REP hash with no prior credentials.

**Outcome:** Service-account and AS-REP-Roastable credentials obtained, both validated with CrackMapExec.

![setspn SPN assignment](Imagenes/17-setspn-asignacion-spn.png)
![GetUserSPNs TGS captured](Imagenes/18-getuserspns-tgs-capturado.png)
![John cracks TGS Kerberoasting](Imagenes/19-john-crackea-tgs-kerberoasting.png)
![CrackMapExec Pwn3d Kerberoasting](Imagenes/20-crackmapexec-pwn3d-kerberoasting.png)

### Phase 9 — Golden Ticket and Pass-the-Ticket persistence

**Objective:** Achieve total, stealthy domain persistence by forging a valid TGT with no passwords required.

**Procedure:** With domain admin privileges, 🛠️ `Mimikatz` (`lsadump::lsa /inject /name:krbtgt`) extracted the `krbtgt` hash. 🛠️ `ticketer.py` forged a Golden Ticket, `KRB5CCNAME` was set, and 🛠️ `psexec.py -n -k` obtained a SYSTEM shell on the DC without any real password.

**Outcome:** SYSTEM shell on DC-Arabot via a fully forged Kerberos ticket — full domain compromise.

![Account without Kerberos preauth](Imagenes/21-cuenta-sin-preauth-kerberos.png)
![AS-REP hash captured](Imagenes/22-asrep-hash-capturado.png)
![Mimikatz dump krbtgt](Imagenes/23-mimikatz-dump-krbtgt.png)
![ticketer forges Golden Ticket](Imagenes/24-ticketer-forja-golden-ticket.png)
![Pass-the-ticket SYSTEM shell on DC](Imagenes/25-pass-the-ticket-shell-system-dc.png)

### Bonus technique — SMB share .scf icon-file abuse

**Objective:** Force NTLM authentication from any user, including an administrator, just by browsing a folder.

**Procedure:** A `.scf` file was dropped into bilo's share, pointing its icon to a UNC path controlled by the attacker (a technique from [pentestlab.blog](https://pentestlab.blog/)). Browsing the folder triggers SMB authentication from any user — including the Administrator — captured with Responder.

**Outcome:** Administrator's NTLMv2 hash captured purely from listing a shared folder.

![SMB share permissions for bilo](Imagenes/26-permisos-share-smb-bilo.png)
![Malicious .scf file](Imagenes/27-fichero-scf-malicioso.png)
![Responder captures Administrator hash via scf](Imagenes/28-responder-captura-hash-administrador-scf.png)

---

## Global attack flow

```mermaid
flowchart TD
    A["1. Network reconnaissance\nLLMNR/NBT-NS/mDNS enabled, SMB signing disabled"] --> B["2. LLMNR/NBT-NS poisoning\nResponder captures gelder's NTLMv2 hash"]
    B --> C["3. Hash cracking\nJohn recovers plaintext password"]
    C --> D["4. NTLM Relay\nntlmrelayx.py relays auth -> SAM dump / RCE"]
    D --> E["5. NTDS.dit extraction\nCrackMapExec + VSS dumps domain hashes"]
    E --> F["6. RPC enumeration\nrpcclient: credentials in Description"]
    F --> G["7. Kerberoasting / AS-REP Roasting\nGetUserSPNs/GetNPUsers + John"]
    G --> H["8. Golden Ticket\nMimikatz krbtgt -> ticketer.py -> pass-the-ticket"]
    H --> I["9. SMB .scf abuse\nForces Administrator NTLM authentication"]
```

## Findings and results

| Vulnerability | Impact | Mitigation |
|---|---|---|
| LLMNR/NBT-NS/mDNS enabled | NTLMv2 credential capture via poisoning | Disable via GPO; disable mDNS |
| SMB signing disabled | NTLM Relay without ever knowing passwords | Enforce mandatory SMB signing |
| Weak passwords | Hashes crackable in seconds | Strong password policy + MFA |
| Credentials in Description attribute | Leakage via low-privilege RPC | Periodic AD attribute audits |
| Poorly managed SPNs | Offline Kerberoasting | Long/random passwords (gMSA) |
| Kerberos pre-auth disabled | AS-REP Roasting without credentials | Keep pre-authentication enabled |
| krbtgt hash exposure | Golden Ticket: total persistence | Rotate krbtgt (twice) after compromise |
| Writable SMB shares for standard users | .scf abuse forces admin auth | Restrict write permissions |

## Defensive recommendations

- Disable LLMNR, NBT-NS and mDNS domain-wide via GPO.
- Enforce mandatory SMB signing on every machine.
- Strong password policy + MFA.
- Periodically audit free-text AD attributes (Description, Notes).
- Use gMSA with long, automatically rotated passwords.
- Keep Kerberos pre-authentication enabled unless justified.
- Rotate the krbtgt password twice after any suspected compromise.
- Restrict write permissions on SMB shares to the minimum necessary.
- Deploy monitoring (SIEM/EDR) for NTLM relaying, Kerberoasting and anomalous tickets.

## Tools and technologies used

| Category | Tools |
|---|---|
| Infrastructure | Windows Server 2016, Windows 10, AD DS |
| Network poisoning | Responder |
| Lateral movement / Relay | Impacket (`ntlmrelayx.py`, `psexec.py`) |
| Enumeration | CrackMapExec, `rpcclient` |
| Kerberos | Impacket (`GetUserSPNs.py`, `GetNPUsers.py`, `ticketer.py`), `setspn` |
| Post-exploitation | Mimikatz, Nishang (`Invoke-PowerShellTcp`) |
| Hash cracking | John the Ripper |
| Attacker OS | Kali Linux |

## Conclusion and skills demonstrated

This project demonstrates, in a practical and chained manner, the full lifecycle of an internal Active Directory penetration test: from exploiting network-level protocol weaknesses (LLMNR/NBT-NS), through lateral movement via NTLM Relay, sensitive-information enumeration via RPC, Kerberos abuse (Kerberoasting and AS-REP Roasting), up to total and persistent domain compromise via a Golden Ticket. The lab was designed and deployed entirely from scratch, with every phase documented with real evidence, demonstrating both offensive pentesting technical skill and a deep understanding of root cause analysis and the defensive mitigations required in corporate Windows/Active Directory environments.

---

*Written by [Carlos Aragón (Arabot)](https://github.com/Caan31) · Self-built Active Directory lab · 2026*

⭐ If you found this project useful, consider starring the repository.
