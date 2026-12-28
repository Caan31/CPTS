# Shoppy — Hack The Box (CPTS Writeup)

**Platform:** Hack The Box
**Difficulty:** Easy
**OS:** Linux
**Machine author:** Not confirmed in the screenshots
**Date solved:** 2026-12-28
**Techniques:** NoSQL Injection (login and search bypass) · MD5 hash cracking · vhost fuzzing · Mattermost (credentials leaked in internal chat) · Binary string extraction (`strings -e l`) · Scoped `sudo` abuse · `docker` group abuse (mounting `/` + `chroot`)

---

## 1. Reconnaissance

Initial ping to confirm connectivity and TTL:

![ping](./Imagenes/01-ping.png)

🛠️ `ping -c 2 <IP>`: sends 2 ICMP echo-request packets. The **reply TTL (63)** is a typical hint of a **Linux** system (usually replies with TTL 64, and 63 reflects one network hop difference).

Full port scan with Nmap:

```
nmap -sS -Pn -vvv --min-rate 5000 --open -n -p- -oN AllPorts 10.129.227.233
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

3 open ports: **22** (SSH), **80** (HTTP), and **9093** (HTTP, identified as the `copycat` service).

Custom enumeration script (`enum-nmap`) summarizing the result in a readable table:

![enum-nmap](./Imagenes/03-enum-nmap-script.png)

---

## 2. Enumeration

Service version and default NSE script scan against the detected ports:

```
nmap -sS -Pn -sCV -T5 -n -p22,80,9093 -oN Ports 10.129.227.233
```

![nmap sCV](./Imagenes/04-nmap-sCV.png)

Key findings:
- **OpenSSH 8.4p1 Debian** on port 22.
- **nginx 1.23.1** on port 80, with an HTTP redirect to `http://shoppy.htb` (a hint of **virtual hosting** based on the `Host` header).
- On port 9093, a **Golang `net/http`** server exposing Prometheus-style internal metrics at `/evox/about`.

💡 **Why does the redirect to `shoppy.htb` matter?** The nginx server doesn't respond to requests made directly by IP on port 80 — it requires the `Host: shoppy.htb` header to serve the real content. This is a clear sign that the hostname needs to be resolved locally before continuing enumeration.

The domain is added to the local `/etc/hosts`:

![etc/hosts](./Imagenes/05-etc-hosts-shoppy.png)

```
10.129.227.233  shoppy.htb
```

Visiting `http://shoppy.htb` reveals a "coming soon" page, with no apparent functionality:

![Shoppy coming soon](./Imagenes/06-shoppy-coming-soon.png)

Directory fuzzing with Gobuster:

```
sudo gobuster dir -u http://shoppy.htb -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-medium.txt -t 200
```

![gobuster dir](./Imagenes/07-gobuster-dir.png)

🛠️ `gobuster dir` brute-forces web server paths against a wordlist (`-w`), using `-t 200` concurrent threads to speed up the scan.

`/admin` (redirects with a 302 to `/login`) and `/login` (200 OK) are discovered. Visiting `/login` reveals the application's own authentication panel, **"Shoppy Admin"**:

![Shoppy Admin login](./Imagenes/08-shoppy-admin-login.png)

---

## 3. Initial access

### Intercepting and tampering with the login via Burp Suite

Request interception is enabled with Burp Suite:

![Burp intercept on](./Imagenes/09-burp-intercept-on.png)

The original login request sends `username=admin&password=admin`, and the server responds with a redirect to `/login?error=WrongCredentials` — the default credentials don't work, but the response's shape (a redirect with a specific error parameter) is informative:

![captured login request](./Imagenes/10-burp-login-request-captured.png)

💡 **What hints point to a NoSQL database?** The session cookie uses an encryption scheme prefixed `RudderEncrypt`, typical of certain Node.js/Express-based web app stacks. Combined with the fact that the backend explicitly distinguishes the `WrongCredentials` error, it's reasonable to suspect a **MongoDB** backend — a NoSQL database with an operator-based query syntax (`$or`, `$ne`, `$where`...) — classic ground for **NoSQL injection**.

A reference of typical MongoDB injection payloads is consulted:

![MongoDB payloads](./Imagenes/11-nosql-payloads-reference.png)

### What is NoSQL (MongoDB) injection, and why does it work here?

Unlike SQL, MongoDB builds its queries as **JSON/BSON documents**. When a web application directly concatenates user-supplied input into a search condition without sanitizing or type-checking the value, an attacker can inject **MongoDB comparison operators** instead of a plain string value. For example, the payload:

```
' || '1'=='1
```

If the backend interprets this value inside a `$where` expression evaluated as JavaScript (an insecure practice, but common in older implementations), the condition `'1'=='1'` is **always true**, regardless of the real stored credentials — achieving an **authentication bypass** without knowing any password.

The `username` field is modified with this payload:

```
username=admin' || '1'=='1&password=admin
```

![login bypass via NoSQLi](./Imagenes/12-burp-nosqli-bypass-admin.png)

The server now responds with a redirect to `/admin` — **the login has been completely bypassed**.

### Admin panel

![Shoppy products panel](./Imagenes/13-admin-products-page.png)

The `/admin` panel shows a list of store products and a **"Search for users"** button — a second attack surface to explore.

The same injection technique is repeated in the user search's `username` URL parameter:

```
http://shoppy.htb/admin/search-users?username='||'1'=='1
```

![user search with NoSQLi](./Imagenes/14-search-users-nosqli.png)

By again forcing an always-true condition, the search returns **every user** in the database instead of none, and enables a results-export button. Downloading the generated file:

```
http://shoppy.htb/exports/export-search.json
```

![user JSON with hashes](./Imagenes/15-export-search-json-hashes.png)

The export contains two users, `admin` and `josh`, each with their stored **password hash** (MD5 format, 32 hex characters).

### Why can an MD5 password hash be cracked?

MD5 is a **fast, unsalted** hashing algorithm when naively used to store passwords (its original design wasn't even intended for that purpose). This lets an attacker compute offline the hash of millions of candidate passwords from a wordlist and compare them directly against the leaked hash, without ever interacting with the server or risking an account lockout.

The `josh` hash is cracked with Hashcat, using mode **0** (raw MD5) against `rockyou.txt`:

```
hashcat -m 0 6ebcea65320589ca4f2f1ce039975995 /usr/share/wordlists/rockyou.txt
```

![hashcat starting](./Imagenes/16-hashcat-start.png)

![hashcat cracked password](./Imagenes/17-hashcat-cracked-password.png)

Plaintext password obtained: `remembermethisway`.

### Discovering a second vhost

Since the server required the `Host: shoppy.htb` header, it's reasonable to suspect **other vhosts** are configured on the same nginx server. Vhost fuzzing is performed:

```
gobuster vhost -u http://shoppy.htb -w /usr/share/seclists/Discovery/DNS/bitquark-subdomains-top100000.txt --append-domain
```

![gobuster vhost mattermost](./Imagenes/18-gobuster-vhost-mattermost.png)

🛠️ `gobuster vhost` tries each subdomain from the wordlist, one by one, as the `Host` header in an HTTP request, and compares the response size/code against the default behavior to detect "hidden" vhosts that aren't visible via normal DNS.

The vhost **`mattermost.shoppy.htb`** is discovered and added to `/etc/hosts`:

![etc/hosts mattermost](./Imagenes/19-etc-hosts-mattermost.png)

Visiting it reveals a **Mattermost** instance (an open-source team chat platform, similar to Slack):

![Mattermost login](./Imagenes/20-mattermost-login.png)

🛠️ **Mattermost** is a self-hosted team messaging platform. Finding an internal instance like this is significant: it usually contains real employee communication, including — all too often — informally shared credentials.

With the credentials obtained earlier (`josh` / `remembermethisway`), the platform is accessed. In the public channel **"Coffee Break"**, casual messages between employees are found (not relevant to exploitation):

![Coffee Break channel](./Imagenes/21-mattermost-coffee-break-channel.png)

But in the private channel **"Deploy Machine"**, which the `josh` user also belongs to, there's a conversation between `jaeger` and `josh` containing **plaintext credentials** for a deployment machine:

![leaked credentials in Deploy Machine](./Imagenes/22-mattermost-deploy-machine-credentials.png)

> *"Hey @josh, For the deploy machine, you can create an account with these creds: username: jaeger / password: Sh0ppyBest@pp! And deploy on it."*

💡 **Why does this matter?** Regardless of what that "deploy machine" account was originally intended for (a fictional scenario within the machine's context), the credential is perfectly valid for authenticating to the host itself over SSH — a real and very common example of how internal team conversations leak secrets that should live in a secrets manager, not a chat.

That credential is used to connect over **SSH**:

```
ssh jaeger@10.129.227.233
```

![SSH shell as jaeger](./Imagenes/23-ssh-jaeger-user-flag.png)

Access confirmed as `jaeger`.

### User flag

🔒 **user.txt**: found in `jaeger`'s home directory after SSH access. Content intentionally omitted.

---

## 4. Privilege escalation

The `jaeger` user's `sudo` privileges are checked:

```
sudo -l
```

![sudo -l](./Imagenes/24-sudo-l-password-manager.png)

🛠️ `sudo -l` lists the commands the current user is allowed to run with elevated privileges (or as another user), per the `/etc/sudoers` configuration. Here it reveals that `jaeger` can run, as the user **`deploy`**, the `/home/deploy/password-manager` binary with no argument restriction.

The binary is analyzed with `strings`, looking for readable text strings embedded in the executable:

```
strings /home/deploy/password-manager
```

![strings on the binary](./Imagenes/25-strings-password-manager.png)

The binary turns out to be a homemade "password manager" (Josh's) that, when run, asks for a **master password** before revealing any stored credential. The master password isn't visible among the standard ASCII strings.

### What is `strings -e l`, and why does it reveal something a normal `strings` doesn't?

By default, `strings` only looks for printable **8-bit ASCII** character sequences within a binary. If the program's developer included a string literal encoded in **UTF-16 little-endian** (for example, due to how the compiler or a specific library handles certain strings internally, intentionally or not), those bytes will show up as unreadable noise in a normal `strings` run — each real character gets interleaved with a `0x00` byte, which breaks contiguous ASCII string detection.

The `-e l` flag (*encoding*: 16-bit little-endian) tells `strings` to reinterpret the binary by grouping bytes two at a time, in that order, revealing the hidden text:

```
strings -e l /home/deploy/password-manager
```

![strings -e l reveals Sample](./Imagenes/26-strings-e-l-sample.png)

The string **`Sample`** appears — an obvious candidate for the master password (possibly a test value the developer forgot to change).

The binary is run with `sudo` as the user `deploy`, using `Sample` as the master password:

```
sudo -u deploy /home/deploy/password-manager
```

![running with sudo as deploy](./Imagenes/27-sudo-password-manager-deploy-creds.png)

The program reveals the `deploy` user's real credentials:

```
username: deploy
password: Deploying@pp!
```

That password is used to switch users:

```
su deploy
```

![shell as deploy](./Imagenes/28-su-deploy-shell.png)

Access confirmed as `deploy`.

### Final escalation via the `docker` group

The `deploy` user's groups are checked:

```
id
```

![docker group and available images](./Imagenes/29-docker-group-images.png)

`deploy` belongs to the **`docker`** group, and an `alpine` image is available locally (`docker images`).

### Why does belonging to the `docker` group amount to being root?

The Docker daemon (`dockerd`) runs as **root** on the host, and its control socket (`/var/run/docker.sock`) only requires membership in the `docker` group to use it — it doesn't require the invoking user to have explicit root privileges. This means **any user in the `docker` group can ask the daemon to launch a container with any configuration**, including mounting host volumes with full read/write permissions. In practice, this is a path to root escalation equivalent to having the root password.

GTFOBins is consulted for the exact Docker escalation technique:

![GTFOBins docker](./Imagenes/30-gtfobins-docker.png)

```
docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh
```

🛠️ **Command breakdown:**
- `-v /:/mnt`: mounts the host's **entire root filesystem** (`/`) inside the container, at the path `/mnt`.
- `--rm`: automatically removes the container on exit (leaves no persistent trace).
- `-it`: interactive mode with an assigned TTY.
- `alpine`: minimal base image, already available locally.
- `chroot /mnt /bin/sh`: changes the container process's effective root to `/mnt` (the mounted host filesystem) and launches a shell.

After the `chroot`, any action inside that shell operates directly on the host's real files, with whatever permissions Docker/the process has (root, since the daemon runs as such).

![chroot and access to root.txt](./Imagenes/31-docker-chroot-root-txt.png)

Inside the `chroot`, navigating to `/root/` reveals `root.txt`. To leave a persistent root access path **outside** the container (in `deploy`'s normal session on the host), the **SUID** bit is set on the `/bin/bash` binary:

```
chmod u+s /bin/bash
```

💡 **Why `chmod u+s` on `/bin/bash`?** The SUID (*Set User ID*) bit makes the process, when running that binary, acquire the permissions of the **file's owner** (root, in this case) instead of the invoking user's. Doing this inside the `chroot` — which points at the host's real filesystem — makes the change persist outside the container too, on the system's real `/bin/bash`.

Exiting the container and running bash with the flag that preserves effective privileges (`-p`, needed because Bash by default *drops* SUID privileges when it detects the real and effective UIDs don't match):

```
exit
bash -p
```

![root shell after SUID bash](./Imagenes/32-suid-bash-root-shell.png)

Access confirmed as `root`.

---

## 5. Post-exploitation and flags

- 🔒 **user.txt**: obtained in `jaeger`'s home directory after SSH access. Content intentionally omitted.
- 🔒 **root.txt**: obtained in `/root/` after abusing the `docker` group (visible inside the `chroot`). Content intentionally omitted.

---

## 6. Lesson learned and defensive recommendations

This box demonstrates how a chain of small, **mutually independent** failures — a NoSQL injection from missing input sanitization, plaintext credentials shared in an internal chat, and a "security" binary with a hardcoded, poorly obfuscated secret — can escalate, step by step, into full host compromise, culminating in the classic (and very dangerous) `docker` group membership scenario.

**Recommendations:**
- Never build MongoDB (or other NoSQL database) queries by directly concatenating user input; always use the official drivers' parameterized operators and strictly validate/type-check expected fields (for example, reject JSON objects where a plain string is expected).
- Don't store passwords with fast, unsalted hashes (MD5); use algorithms specifically designed for passwords, such as `bcrypt`, `scrypt`, or `Argon2`.
- Never share plaintext credentials over internal chat (Slack, Mattermost, Teams...), not even between trusted coworkers — use a dedicated secrets manager with access control.
- Don't rely on "obfuscation" (such as hiding a secret in an unusual character encoding) as a real security mechanism: any secret embedded in a binary is, by definition, extractable by anyone with read access to that binary.
- Avoid adding users to the `docker` group unless strictly necessary — it amounts, in practice, to granting them root privileges over the host; consider alternatives like rootless Docker or Podman in multi-user environments.
- Restrict `sudo`-executable binaries to the bare minimum and regularly audit the `sudoers` configuration, paying special attention to custom (non-standard-system) binaries that might open unexpected escalation paths.

---

## 7. Tool and command glossary

| Tool/Command | Purpose |
|---|---|
| `ping` | Check connectivity and estimate the remote OS from the reply TTL. |
| `nmap` | Port scanning and service/version detection (`-sS`, `-Pn`, `-sCV`, `-p-`). |
| `gobuster dir` | Brute-force a web server's directories/files against a wordlist. |
| `gobuster vhost` | Brute-force vhosts (subdomains served via the `Host` header) on a single web server. |
| `Burp Suite` | Intercepting proxy to capture and tamper with HTTP requests before they're sent. |
| NoSQL injection (MongoDB) | Manipulating query operators (`$or`, `$where`, `||`) to alter authentication/search logic. |
| `hashcat` | Hash cracking via dictionary/brute force (mode `-m 0` = MD5). |
| `ssh` | Encrypted remote command-line access. |
| `sudo -l` | List the commands the current user can run with elevated privileges. |
| `strings` / `strings -e l` | Extract readable text strings from a binary; `-e l` searches in UTF-16LE encoding. |
| `su` | Switch users within an active session, after entering their password. |
| `docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh` | GTFOBins technique to escalate to root by abusing `docker` group membership. |
| `chmod u+s` | Set the SUID bit on a binary, so it runs with its owner's permissions. |
| `bash -p` | Run Bash while preserving effective UID/GID (needed after exploiting a SUID bit on bash itself). |

---

## 8. Attack flow

```mermaid
flowchart TD
    A[Enumerate ports: 22, 80, 9093] --> B[Add shoppy.htb to /etc/hosts]
    B --> C[Gobuster dir → /login, /admin]
    C --> D{Is the login vulnerable to NoSQL Injection?}
    D -- No --> D1[Look for another vector]
    D -- Yes --> E["admin' || '1'=='1" → login bypass]
    E --> F[/admin panel → Search for users]
    F --> G[NoSQLi in search → export JSON with MD5 hashes]
    G --> H[Hashcat -m 0 + rockyou → josh's password]
    H --> I[Gobuster vhost → mattermost.shoppy.htb]
    I --> J[Log in to Mattermost as josh]
    J --> K[Private Deploy Machine channel → jaeger's credentials]
    K --> L[SSH as jaeger → user.txt]
    L --> M[sudo -l → password-manager as deploy]
    M --> N["strings -e l → master password 'Sample'"]
    N --> O[sudo password-manager → deploy's credentials]
    O --> P[su deploy]
    P --> Q{Is deploy in the docker group?}
    Q -- No --> Q1[Look for another escalation path]
    Q -- Yes --> R[docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh]
    R --> S[chmod u+s /bin/bash inside the chroot]
    S --> T[bash -p → root.txt — Full compromise]
```

---

*Written by [Arabot](https://github.com/Caan31) · Hack The Box · CPTS practice · 2026*
