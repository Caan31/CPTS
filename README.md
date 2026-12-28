
<div align="center">

```
 ██████╗██████╗ ████████╗███████╗
██╔════╝██╔══██╗╚══██╔══╝██╔════╝
██║     ██████╔╝   ██║   ███████╗
██║     ██╔═══╝    ██║   ╚════██║
╚██████╗██║        ██║   ███████║
 ╚═════╝╚═╝        ╚═╝   ╚══════╝
```

**`Certified Penetration Testing Specialist · Cheatsheets & Notas`**

[![Cert](https://img.shields.io/badge/Certificaci%C3%B3n-CPTS-ff6b35?style=flat-square&logo=hackthebox&logoColor=white)](https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist)
[![Academy](https://img.shields.io/badge/HTB-Academy-9fef00?style=flat-square&logo=hackthebox&logoColor=black)](https://academy.hackthebox.com/)
[![Estado](https://img.shields.io/badge/Estado-En%20progreso-00ff88?style=flat-square)](#)
[![Idioma](https://img.shields.io/badge/Idioma-ES%20%7C%20EN-9fef00?style=flat-square)](#)

</div>

---

## `$ whoami`

```bash
> Repo      :  CPTS — Cheatsheets, laboratorios y máquinas de práctica
> Autor     :  Arabot
> Objetivo  :  Preparar y aprobar el HTB Certified Penetration Testing Specialist (CPTS)
> Formato   :  Notas Obsidian → Markdown limpio para GitHub + writeups con capturas
> Idioma    :  Español 🇪🇸 + English 🇬🇧 (cada documento, en dos ficheros separados)
> Estado    :  [ Aprendiendo en público · Siempre en progreso ]
```

> Notas, laboratorios de HTB Academy y máquinas de práctica adicionales, pensados para:
> - **Repaso rápido** antes y durante la práctica de cada módulo — y durante el propio examen.
> - **Material público** para cualquiera preparando el CPTS, en español o en inglés.
> - **Referencia personal** — documentando la metodología completa y el *porqué* de cada comando/herramienta, no solo el *qué*.

---

## `$ cat sobre_el_cpts.txt`

El **HTB Certified Penetration Testing Specialist (CPTS)** de Hack The Box Academy es una certificación práctica centrada en pentesting de infraestructura y aplicaciones web. Se prepara siguiendo el *job-role path* "Penetration Tester" de HTB Academy, módulo a módulo, cada uno con sus propios laboratorios guiados y un *Skills Assessment* final sin pistas — complementado con la resolución de máquinas reales de HTB para coger soltura fuera del entorno guiado de Academy.

```
🎯  Modalidad   →  100% práctico (examen de 10 días + informe profesional)
🧰  Entorno     →  Kali Linux + labs de HTB Academy (Pwnbox o VPN propia)
📚  Temario     →  Redes, enumeración, web, AD, pivoting, informática forense básica
🏆  Aprobado    →  Compromiso completo del entorno de examen + informe aceptado
```

---

## `$ ls modulos/`

> Cada módulo completado incluye su carpeta con el writeup del *Skills Assessment* **en español e inglés** (documentos separados), con capturas, metodología paso a paso y una breve explicación de para qué sirve cada comando/herramienta usado — pensado tanto para repasar antes del examen como para ayudar a otras personas cursando el path. Marcados con `✅` los terminados y `⏳` los pendientes.

| Módulo | Estado | Contenido | ES | EN |
|--------|:-:|-----------|:--:|:--:|
| Footprinting | ✅ | 3 laboratorios (Fácil/Medio/Difícil): DNS/FTP/SSH · NFS/RDP/MSSQL · SNMP/IMAP/MySQL | [📄 Ver](./Footprinting/Footprinting_Writeup_ES.md) | [📄 View](./Footprinting/Footprinting_Writeup_EN.md) |
| Shells & Payloads | ✅ | Foothold + 3 hosts: Tomcat WAR upload (Windows) · RCE autenticado en blog PHP (Linux, Metasploit) · EternalBlue/MS17-010 · pivoting con Chisel | [📄 Ver](./Shells%20%26%20Payloads/Shells_and_Payloads_Writeup_ES.md) | [📄 View](./Shells%20%26%20Payloads/Shells_and_Payloads_Writeup_EN.md) |

> 📌 El resto de módulos del path (Network Enumeration with Nmap, Information Gathering, Vulnerability Assessment, Web Attacks, Active Directory, Pivoting...) se irán añadiendo aquí conforme los vaya completando — prefiero no listar módulos que aún no he hecho para no prometer un temario que no he verificado yo mismo.
>
> 📌 Cada pregunta oficial del *Skills Assessment* se documenta junto a su sección correspondiente, pero las respuestas de tipo "flag" (contraseñas o contenidos de ficheros a enviar como prueba) se omiten a propósito — se indica siempre dónde encontrarlas, pero no el valor exacto, para no darle la respuesta hecha a quien esté cursando el módulo.

---

## `$ ls cheatsheets/`

> A diferencia de `$ ls modulos/` (writeups completos de un laboratorio o Skills Assessment resuelto, con capturas y narrativa paso a paso), esto es **material de referencia rápida**: los cheatsheets de comandos, tablas, callouts y metodología que mantengo en mis apuntes de Obsidian mientras curso cada módulo, exportados tal cual a Markdown — sin capturas ni relato de "qué hice en qué máquina". Útil para repasar un módulo entero en dos minutos antes de atacarlo en el examen.
>
> Por ahora solo en español; la versión en inglés se añadirá más adelante.

| Módulo | Contenido | Cheatsheet |
|--------|-----------|:--:|
| Network Enumeration with Nmap | Descubrimiento de hosts, técnicas de escaneo, scripts NSE | [📄 Ver](./Cheatsheets/Network%20Enumeration%20with%20Nmap/Nmap_Cheatsheet_ES.md) |
| Footprinting | Enumeración por servicio: FTP, SMB, DNS, bases de datos, correo, gestión remota | [📄 Ver](./Cheatsheets/Footprinting/Footprinting_Cheatsheet_ES.md) |
| Attacking Common Services | Explotación de lo enumerado: FTP/SMB/SQL/RDP/DNS/correo — malas configuraciones, fuerza bruta, RCE | [📄 Ver](./Cheatsheets/Attacking%20Common%20Services/Attacking_Common_Services_Cheatsheet_ES.md) |
| Information Gathering - Web Edition | WHOIS, DNS/subdominios, fingerprinting, crawling, VHosts | [📄 Ver](./Cheatsheets/Information%20Gathering%20Web%20Edition/Information_Gathering_Web_Cheatsheet_ES.md) |
| File Transfers | Transferencia de ficheros Linux/Windows, cifrado, evasión de detección | [📄 Ver](./Cheatsheets/File%20Transfers/File_Transfers_Cheatsheet_ES.md) |
| Shells & Payloads | Reverse/bind shells, MSFvenom, web/NIX shells, vulnerabilidades clásicas de Windows | [📄 Ver](./Cheatsheets/Shells%20%26%20Payloads/Shells_and_Payloads_Cheatsheet_ES.md) |
| Using the Metasploit Framework | Módulos, payloads/encoders, Meterpreter, pivoting con Metasploit | [📄 Ver](./Cheatsheets/Metasploit/Metasploit_Cheatsheet_ES.md) |
| Password Attacks | Crackeo (John/Hashcat), ataques remotos, extracción de credenciales, movimiento lateral (PtH/PtT/PtC) | [📄 Ver](./Cheatsheets/Password%20Attacks/Password_Attacks_Cheatsheet_ES.md) |
| Pivoting, Tunneling, and Port Forwarding | SSH (-L/-D/-R), sshuttle, pivoting con Metasploit, Chisel/Socat, pivoting desde Windows, túneles de último recurso | [📄 Ver](./Cheatsheets/Pivoting%2C%20Tunneling%2C%20and%20Port%20Forwarding/Pivoting_Tunneling_Cheatsheet_ES.md) |

---

## `$ ls maquinas/`

> Máquinas reales de HTB resueltas como práctica adicional al margen de los módulos guiados de Academy — mismo formato de writeup (capturas, explicación de cada comando/herramienta, glosario), en español e inglés. Estas mismas máquinas también se publican, en versión solo-español y con el formato estándar de writeup, en el repositorio [HackTheBox-Writeups-by-Arabot](https://github.com/Caan31/-HackTheBox-Writeups-by-Arabot).

| Máquina | SO | Dificultad | Técnicas principales | ES | EN |
|---------|:--:|:----------:|-----------------------|:--:|:--:|
| Access | 🪟 | Fácil | FTP anónimo · BD Access (`mdbtools`) · ZIP con contraseña reutilizada · PST (`readpst`) · Telnet · `runas /savecred` cacheado → Administrator | [📄 Ver](./Maquinas/Access/Access_Writeup_ES.md) | [📄 View](./Maquinas/Access/Access_Writeup_EN.md) |
| Active | 🪟 | Fácil | SMB anónimo (share `Replication`) · **GPP cpassword** (`Groups.xml` + `gpp-decrypt`) · **Kerberoasting** (`GetUserSPNs`) sobre el SPN de Administrator · John · Pass-the-password (`psexec`) → SYSTEM | [📄 Ver](./Maquinas/Active/Active_Writeup_ES.md) | [📄 View](./Maquinas/Active/Active_Writeup_EN.md) |
| Administrator | 🪟 | Media | `kerbrute` · BloodHound (abuso de ACLs encadenado: `GenericAll`/`ForceChangePassword`/`GenericWrite`) · FTP → base de datos **Password Safe** crackeada · **Kerberoasting dirigido** (`targetedKerberoast.py`) · **DCSync** (`secretsdump`) → SYSTEM | [📄 Ver](./Maquinas/Administrator/Administrator_Writeup_ES.md) | [📄 View](./Maquinas/Administrator/Administrator_Writeup_EN.md) |
| Baby | 🪟 | Fácil | Enumeración LDAP anónima · Contraseña inicial filtrada en `description` de un grupo · Password spraying (`crackmapexec`) · Reset de contraseña caducada (`smbpasswd`) · Evil-WinRM · Abuso de **`SeBackupPrivilege`** (Backup Operators) · **Volume Shadow Copy** (`diskshadow`) → `ntds.dit` · `secretsdump` → pass-the-hash → SYSTEM | [📄 Ver](./Maquinas/Baby/Baby_Writeup_ES.md) | [📄 View](./Maquinas/Baby/Baby_Writeup_EN.md) |
| Bastion | 🪟 | Fácil | SMB `guest` (recurso `Backups` R/W) · Montaje remoto de `.vhd` con 7-Zip sin descargarlo · Extracción de SAM/SYSTEM · `secretsdump` · Hashcat (NTLM) → SSH · mRemoteNG (credenciales cifradas) · `mremoteng_decrypt` → Administrator | [📄 Ver](./Maquinas/Bastion/Bastion_Writeup_ES.md) | [📄 View](./Maquinas/Bastion/Bastion_Writeup_EN.md) |
| Cicada | 🪟 | Fácil | SMB anónimo (`guest`) · Contraseña por defecto filtrada en recurso `HR` · `--rid-brute` para enumerar usuarios sin wordlist · Password spraying (`netexec`) · Contraseña filtrada en `description` (`rpcclient querydispinfo`) · Script de backup con credencial en claro · Abuso de **`SeBackupPrivilege`** (Backup Operators) · `secretsdump` (SAM/SYSTEM) → pass-the-hash → Administrator | [📄 Ver](./Maquinas/Cicada/Cicada_Writeup_ES.md) | [📄 View](./Maquinas/Cicada/Cicada_Writeup_EN.md) |
| Craft | 🐧 | Media | Subdominios (`api`/`gogs.craft.htb`) · Minería de historial de commits en Gogs → credenciales filtradas + **inyección `eval()`** en API REST · Pivote a MySQL vía script en base64 · Clave SSH filtrada en repo privado · **HashiCorp Vault** (rol SSH OTP `root_otp`) → root | [📄 Ver](./Maquinas/Craft/Craft_Writeup_ES.md) | [📄 View](./Maquinas/Craft/Craft_Writeup_EN.md) |
| Delivery | 🐧 | Fácil | osTicket · Mattermost · Verificación de email vía ticket de soporte (buzón cruzado) · Credenciales filtradas en chat interno · LinPEAS · `config.json` de Mattermost · MySQL · Hashcat (`best66`) + John → root | [📄 Ver](./Maquinas/Delivery/Delivery_Writeup_ES.md) | [📄 View](./Maquinas/Delivery/Delivery_Writeup_EN.md) |
| Driver | 🪟 | Fácil | Credenciales por defecto · Fichero `.scf` → captura de hash NTLMv2 con Responder · John · Evil-WinRM · WinPEAS · **PrintNightmare (CVE-2021-1675)** → Administrator | [📄 Ver](./Maquinas/Driver/Driver_Writeup_ES.md) | [📄 View](./Maquinas/Driver/Driver_Writeup_EN.md) |
| EscapeTwo | 🪟 | Fácil | Active Directory (`sequel.htb`) · Credenciales filtradas en `.xlsx` (recurso `Accounting Department`) · MSSQL (`sa`) · `xp_cmdshell` → reverse shell · `sql-Configuration.INI` filtrado · Password spraying · BloodHound (`WriteOwner`) · PowerView (`ResetPassword`) · **ADCS ESC4** (`certipy-ad`) → Administrator | [📄 Ver](./Maquinas/EscapeTwo/EscapeTwo_Writeup_ES.md) | [📄 View](./Maquinas/EscapeTwo/EscapeTwo_Writeup_EN.md) |
| Fluffy | 🪟 | Fácil | Active Directory (`fluffy.htb`) · **CVE-2025-24071** (fuga NTLM vía `.library-ms`) · Responder · Hashcat · Abuso de ACLs (`bloodyAD`) · **Shadow Credentials** (`certipy-ad`) · Evil-WinRM · **ESC16** (ADCS) → Administrator | [📄 Ver](./Maquinas/Fluffy/Fluffy_Writeup_ES.md) | [📄 View](./Maquinas/Fluffy/Fluffy_Writeup_EN.md) |
| Remote | 🪟 | Fácil | **NFS anónimo** (`/site_backups`) · Base de datos **Umbraco CMS** (`Umbraco.sdf`) filtrada · John sobre hash SHA1 · **Umbraco 7.12.4 Authenticated RCE** (XSLT/C#) · Reverse shell (Nishang) · **TeamViewer** — descifrado AES con clave hardcodeada → Administrator | [📄 Ver](./Maquinas/Remote/Remote_Writeup_ES.md) | [📄 View](./Maquinas/Remote/Remote_Writeup_EN.md) |
| Return | 🪟 | Fácil | Active Directory (`return.local`) · Panel web de impresora con LDAP manipulable · Captura de credenciales en claro con `nc` · Evil-WinRM · Grupo **Server Operators** · **Service hijacking** (`VGAuthService`) → SYSTEM | [📄 Ver](./Maquinas/Return/Return_Writeup_ES.md) | [📄 View](./Maquinas/Return/Return_Writeup_EN.md) |
| Sauna | 🪟 | Fácil | Active Directory (`EGOTISTICAL-BANK.LOCAL`) · Enumeración LDAP anónima · OSINT web · `kerbrute` · **AS-REP Roasting** (`GetNPUsers`) · AutoLogon (WinPEAS) · BloodHound · **DCSync** (`secretsdump`) → SYSTEM | [📄 Ver](./Maquinas/Sauna/Sauna_Writeup_ES.md) | [📄 View](./Maquinas/Sauna/Sauna_Writeup_EN.md) |
| Shoppy | 🐧 | Fácil | **NoSQL Injection** (bypass de login y de búsqueda) · Hashcat (MD5) · Mattermost (credenciales filtradas en chat) · `strings -e l` sobre binario → contraseña maestra · `sudo` acotado · Abuso del grupo `docker` (`chroot` + SUID) → root | [📄 Ver](./Maquinas/Shoppy/Shoppy_Writeup_ES.md) | [📄 View](./Maquinas/Shoppy/Shoppy_Writeup_EN.md) |
| Timelapse | 🪟 | Fácil | Active Directory (`timelapse.htb`) · SMB anónimo (`guest`) · ZIP + certificado `.pfx` crackeados en cadena (John) · Autenticación por certificado en WinRM · Historial de PowerShell filtrado · BloodHound (`ReadLAPSPassword`) · **LAPS** → Administrator | [📄 Ver](./Maquinas/Timelapse/Timelapse_Writeup_ES.md) | [📄 View](./Maquinas/Timelapse/Timelapse_Writeup_EN.md) |
| Trick | 🐧 | Fácil | Transferencia de zona DNS (AXFR) · **SQL Injection** en login · Credencial expuesta vía DevTools · Fuzzing de subdominios (`wfuzz`) · **LFI** (traversal `....//`) → clave SSH · Abuso de `sudo` sobre `fail2ban` → root | [📄 Ver](./Maquinas/Trick/Trick_Writeup_ES.md) | [📄 View](./Maquinas/Trick/Trick_Writeup_EN.md) |

> 📌 Igual que en los módulos, las respuestas de tipo flag (`user.txt`/`root.txt`) se omiten a propósito.

---

## `$ ls proyectos/`

> A diferencia de `$ ls modulos/` y `$ ls maquinas/` (práctica guiada dentro de HTB Academy/HTB), esto son **proyectos propios de principio a fin**: laboratorios diseñados, desplegados y atacados por mí mismo desde cero, fuera de cualquier entorno guiado — pensados como piezas de portfolio profesional (CV incluido). Cada proyecto incluye informe completo en Markdown (para lectura en GitHub), Word y PDF, en español e inglés.

| Proyecto | Entorno | Técnicas principales | Informe |
|----------|---------|-----------------------|:--:|
| Laboratorio de Active Directory | Windows Server 2016 + 2x Windows 10 (dominio `arabot.local`) | Responder (LLMNR/NBT-NS/mDNS) · John the Ripper · **NTLM Relay** (`ntlmrelayx.py`) · dump SAM/NTDS.dit (VSS) · Enumeración RPC (`rpcclient`) · **Kerberoasting** y **AS-REP Roasting** · **Golden Ticket** (Mimikatz + `ticketer.py`) + pass-the-ticket · Abuso de `.scf` en recurso SMB | [📄 Ver (ES)](./Proyectos/Laboratorio-AD/Laboratorio_AD_ES.md) · [📄 View (EN)](./Proyectos/Laboratorio-AD/AD_Lab_EN.md) |

> 📌 Los informes en Word (`.docx`) y PDF, en ambos idiomas, están disponibles en la misma carpeta del proyecto para descarga directa.

---

## `$ tree .`

```
CPTS/
├── README.md                                    ← este índice
├── Cheatsheets/                                 ← cheatsheets de referencia (sin capturas, ES por ahora)
│   ├── Network Enumeration with Nmap/
│   │   └── Nmap_Cheatsheet_ES.md
│   ├── Footprinting/
│   │   └── Footprinting_Cheatsheet_ES.md
│   ├── Attacking Common Services/
│   │   └── Attacking_Common_Services_Cheatsheet_ES.md
│   ├── Information Gathering Web Edition/
│   │   └── Information_Gathering_Web_Cheatsheet_ES.md
│   ├── File Transfers/
│   │   └── File_Transfers_Cheatsheet_ES.md
│   ├── Shells & Payloads/
│   │   └── Shells_and_Payloads_Cheatsheet_ES.md
│   ├── Metasploit/
│   │   └── Metasploit_Cheatsheet_ES.md
│   ├── Password Attacks/
│   │   └── Password_Attacks_Cheatsheet_ES.md
│   └── Pivoting, Tunneling, and Port Forwarding/
│       └── Pivoting_Tunneling_Cheatsheet_ES.md
├── Footprinting/
│   ├── Footprinting_Writeup_ES.md                 ← los 3 laboratorios del módulo (español)
│   ├── Footprinting_Writeup_EN.md                 ← los 3 laboratorios del módulo (English)
│   └── Imagenes/                                 ← capturas compartidas por ambas versiones
├── Shells & Payloads/
│   ├── Shells_and_Payloads_Writeup_ES.md          ← foothold + 3 hosts (español)
│   ├── Shells_and_Payloads_Writeup_EN.md          ← foothold + 3 hosts (English)
│   └── Imagenes/                                 ← capturas compartidas por ambas versiones
├── Maquinas/
│   ├── Access/
│   │   ├── Access_Writeup_ES.md                   ← máquina Access (español)
│   │   ├── Access_Writeup_EN.md                   ← máquina Access (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Active/
│   │   ├── Active_Writeup_ES.md                   ← máquina Active (español)
│   │   ├── Active_Writeup_EN.md                   ← máquina Active (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Administrator/
│   │   ├── Administrator_Writeup_ES.md            ← máquina Administrator (español)
│   │   ├── Administrator_Writeup_EN.md            ← máquina Administrator (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Baby/
│   │   ├── Baby_Writeup_ES.md                     ← máquina Baby (español)
│   │   ├── Baby_Writeup_EN.md                     ← máquina Baby (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Bastion/
│   │   ├── Bastion_Writeup_ES.md                  ← máquina Bastion (español)
│   │   ├── Bastion_Writeup_EN.md                  ← máquina Bastion (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Cicada/
│   │   ├── Cicada_Writeup_ES.md                   ← máquina Cicada (español)
│   │   ├── Cicada_Writeup_EN.md                   ← máquina Cicada (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Craft/
│   │   ├── Craft_Writeup_ES.md                    ← máquina Craft (español)
│   │   ├── Craft_Writeup_EN.md                    ← máquina Craft (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Delivery/
│   │   ├── Delivery_Writeup_ES.md                 ← máquina Delivery (español)
│   │   ├── Delivery_Writeup_EN.md                 ← máquina Delivery (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Driver/
│   │   ├── Driver_Writeup_ES.md                   ← máquina Driver (español)
│   │   ├── Driver_Writeup_EN.md                   ← máquina Driver (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── EscapeTwo/
│   │   ├── EscapeTwo_Writeup_ES.md                ← máquina EscapeTwo (español)
│   │   ├── EscapeTwo_Writeup_EN.md                ← máquina EscapeTwo (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Fluffy/
│   │   ├── Fluffy_Writeup_ES.md                   ← máquina Fluffy (español)
│   │   ├── Fluffy_Writeup_EN.md                   ← máquina Fluffy (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Remote/
│   │   ├── Remote_Writeup_ES.md                   ← máquina Remote (español)
│   │   ├── Remote_Writeup_EN.md                   ← máquina Remote (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Return/
│   │   ├── Return_Writeup_ES.md                   ← máquina Return (español)
│   │   ├── Return_Writeup_EN.md                   ← máquina Return (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Sauna/
│   │   ├── Sauna_Writeup_ES.md                    ← máquina Sauna (español)
│   │   ├── Sauna_Writeup_EN.md                    ← máquina Sauna (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Shoppy/
│   │   ├── Shoppy_Writeup_ES.md                   ← máquina Shoppy (español)
│   │   ├── Shoppy_Writeup_EN.md                   ← máquina Shoppy (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   ├── Timelapse/
│   │   ├── Timelapse_Writeup_ES.md                ← máquina Timelapse (español)
│   │   ├── Timelapse_Writeup_EN.md                ← máquina Timelapse (English)
│   │   └── Imagenes/                              ← capturas compartidas por ambas versiones
│   └── Trick/
│       ├── Trick_Writeup_ES.md                    ← máquina Trick (español)
│       ├── Trick_Writeup_EN.md                    ← máquina Trick (English)
│       └── Imagenes/                              ← capturas compartidas por ambas versiones
└── Proyectos/
    └── Laboratorio-AD/
        ├── Laboratorio_AD_ES.md                   ← informe del proyecto (español)
        ├── AD_Lab_EN.md                           ← informe del proyecto (English)
        ├── Laboratorio_AD_Informe_ES.docx / .pdf  ← informe Word/PDF (español)
        ├── AD_Lab_Report_EN.docx / .pdf           ← informe Word/PDF (English)
        └── Imagenes/                              ← capturas y diagramas del laboratorio
```

---

## `$ cat metodologia.txt`

Cada writeup (módulo o máquina) sigue la misma estructura, con dos extras pensados específicamente para el estudio del CPTS:

- **Cada comando y cada herramienta llevan una breve explicación de para qué sirven**, con el símbolo 🛠️, para que el documento funcione también como cheatsheet de repaso y no solo como registro de lo que se hizo.
- **Todas las máquinas cierran con un diagrama de flujo de la metodología** (bloque Mermaid, renderizable tanto en GitHub como en Obsidian) que explica el árbol de decisión de la técnica central — no solo los comandos ejecutados, sino el *por qué* de cada comprobación.

```
1.  📡  Reconocimiento     →  Nmap (TCP completo + versión/scripts, UDP si aplica)
2.  🔬  Enumeración        →  por servicio expuesto (FTP, NFS, SMB, SNMP, IMAP, HTTP...)
3.  🔑  Correlación        →  cruzar credenciales/pistas encontradas entre servicios
4.  🪜  Acceso              →  con las credenciales, exploit o payload correspondiente
5.  🎒  Post-explotación   →  localizar y acreditar la prueba pedida (flag/credencial)
6.  📋  Lección aprendida  →  qué falló y cómo se mitigaría en un entorno real
7.  🛠️  Glosario           →  tabla resumen de herramientas/comandos usados, para repaso rápido
8.  🧭  Flujo de ataque    →  diagrama de decisión de la técnica central de la máquina
```

> ⚠️ Algunos módulos de HTB Academy (como Footprinting) exigen explícitamente **no explotar agresivamente** los servicios — el objetivo es enumerar y correlacionar información. Otros, como Shells & Payloads o las máquinas reales de HTB, sí requieren explotación activa (esa distinción se indica en cada writeup).

---

## `$ cat aviso.txt`

> ⚠️ **Material de estudio personal.** Las técnicas descritas solo deben usarse contra los laboratorios oficiales de **HTB Academy**, máquinas **retiradas** de Hack The Box, o sistemas para los que se tenga autorización explícita por escrito. El uso contra sistemas de terceros sin permiso es **ilegal**.

---

## `$ cat contacto.txt`

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Caan31-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Caan31)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/carlos-andres-aragon-nacimba)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-Perfil-9fef00?style=for-the-badge&logo=hackthebox&logoColor=black)](https://profile.hackthebox.com/profile/019d926f-f2ef-7360-bbab-d3551b8aa9b5)

</div>

---

<div align="center">

```
[ Aprendiendo en público · Cheatsheet viva · Se actualiza tras cada módulo ]
```

*Si te sirve para preparar tu CPTS, dale una ⭐ al repo — significa mucho.*

</div>
