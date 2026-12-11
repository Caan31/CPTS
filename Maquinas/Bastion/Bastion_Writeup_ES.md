# Bastion — Hack The Box (Writeup CPTS)

**Plataforma:** Hack The Box
**Dificultad:** Fácil
**SO:** Windows
**Autor de la máquina:** No confirmado en las capturas
**Fecha de resolución:** 11/12/2026
**Técnicas:** SMB anónimo · recursos compartidos de backup · montaje remoto de un VHD con 7-Zip · extracción de SAM/SYSTEM sin descargar el backup completo · `secretsdump` · cracking de NTLM con Hashcat · SSH · mRemoteNG (credenciales cifradas) · `mremoteng_decrypt` · WinRM

---

## 1. Reconocimiento

Ping inicial para confirmar conectividad y TTL:

![ping](./Imagenes/01-ping.png)

🛠️ `ping -c 2 <IP>`: envía 2 paquetes ICMP echo-request. El **TTL de respuesta (127)** es un indicio típico de un sistema **Windows** (Linux suele responder con TTL 64, Windows con 128 — tras los saltos de red se ve 127).

Escaneo completo de puertos con Nmap:

```
nmap -sS -Pn -vvv --min-rate 5000 --open -n -p- -oN AllPorts 10.129.136.29
```

![nmap todos los puertos](./Imagenes/02-nmap-allports.png)

🛠️ **Desglose del comando:**
- `-sS`: escaneo **SYN** (sigiloso, no completa el handshake TCP).
- `-Pn`: omite el descubrimiento de host por ping (asume que el host está vivo).
- `-vvv`: máxima verbosidad, muestra puertos según se descubren.
- `--min-rate 5000`: fuerza un envío mínimo de 5000 paquetes/seg para acelerar el escaneo.
- `--open`: solo muestra puertos abiertos.
- `-n`: sin resolución DNS.
- `-p-`: escanea los 65535 puertos.
- `-oN AllPorts`: guarda la salida en formato normal en el archivo `AllPorts`.

13 puertos abiertos: 22 (SSH), 135 (MSRPC), 139 (NetBIOS), 445 (SMB), 5985 (WinRM), 47001 (WinRM/HTTP), y un rango de puertos RPC dinámicos altos (49664-49670).

💡 **¿Qué es y por qué importa?** Un **puerto 22/SSH abierto en un host Windows** no es el valor por defecto de Windows (que no trae SSH integrado como servicio por defecto en esta versión) — indica que alguien instaló OpenSSH para Windows manualmente. Esto añade una vía de acceso adicional (además de SMB/WinRM) que conviene explorar en paralelo.

Script propio de enumeración (`enum-nmap`) para resumir el resultado en una tabla legible:

![enum-nmap](./Imagenes/03-enum-nmap-script.png)

---

## 2. Enumeración

Escaneo de versión de servicios y scripts NSE por defecto sobre los puertos detectados:

```
nmap -sS -Pn -sCV -T5 -n -p22,135,139,445,5985,47001,49664,49665,49666,49667,49668,49669,49670 -oN Ports 10.129.136.29
```

![nmap sCV](./Imagenes/04-nmap-sCV.png)

🛠️ `-sCV` combina `-sC` (scripts NSE por defecto) y `-sV` (detección de versión de servicio); `-T5` usa la plantilla de temporización más agresiva.

Datos clave obtenidos:
- **Windows Server 2016 Standard 14393**, nombre de equipo **BASTION**.
- Grupo de trabajo `WORKGROUP` — **no hay dominio Active Directory** en esta máquina.
- `smb-security-mode`: cuenta **`guest` habilitada** y **firma de mensajes SMBv1 deshabilitada**.

💡 **¿Qué es `smb-security-mode` y por qué importa?** Es un script NSE que reporta la configuración de seguridad de la negociación SMB del host. Que `guest` esté habilitada significa que el servidor **acepta sesiones sin credenciales válidas**; que la firma esté deshabilitada significa que, en teoría, un atacante podría intentar un ataque de relay SMB (aunque esa no es la vía que se explota en esta máquina).

Comprobación de acceso anónimo/`guest` a los recursos compartidos con NetExec:

```
netexec smb 10.129.136.29 -u 'guest' -p '' --shares
```

![netexec shares](./Imagenes/05-netexec-smb-guest-shares.png)

🛠️ **NetExec** (`netexec`, antes CrackMapExec) es una herramienta de post-explotación/enumeración para redes Windows/Active Directory. El módulo `smb` con `-u 'guest' -p ''` (usuario `guest`, contraseña vacía) y `--shares` intenta autenticar con una sesión **nula/invitado** y, si tiene éxito, lista los recursos compartidos visibles y sus permisos.

El recurso **`Backups`** aparece con permisos de **`READ,WRITE`** sin ninguna autenticación real — una configuración muy peligrosa.

Conexión al recurso con `smbclient`:

```
smbclient '//10.129.136.29/Backups' -U 'guest'
```

![smbclient backups](./Imagenes/06-smbclient-backups-share.png)

🛠️ `smbclient` abre un cliente interactivo tipo FTP contra un recurso SMB; `-U 'guest'` fuerza la autenticación como invitado (sin contraseña, se pulsa Enter cuando la pide).

Dentro del recurso hay un archivo `note.txt` y una carpeta `WindowsImageBackup`. Se descarga y se lee la nota con el comando `get` de `smbclient` y, después, `cat`:

![note.txt](./Imagenes/07-note-txt.png)

> *"Sysadmins: please don't transfer the entire backup file locally, the VPN to the subsidiary office is too slow."*

💡 **Esta nota es la pista central de la máquina.** El archivo de backup completo pesa varios gigabytes y la nota explícitamente dice que no se transfiera entero — en el contexto real (ficticio) de la máquina, por una VPN lenta; para el atacante, es una señal de que hay que encontrar una forma de **leer selectivamente** el contenido del backup sin descargarlo completo.

Explorando la estructura del backup se llega a dos archivos `.vhd` (Virtual Hard Disk — imagen de disco virtual) dentro de la ruta `WindowsImageBackup\L4mpje-PC\Backup 2019-02-22 124351\`:

![contenido WindowsImageBackup](./Imagenes/08-windowsimagebackup-contents.png)

Uno de los VHD pesa apenas 36 MB (probablemente la partición de arranque/EFI) y el otro, **~5 GB** — es casi con certeza la imagen completa del volumen `C:` del sistema (`Windows Server Backup` genera este tipo de estructura).

---

## 3. Acceso inicial

Conexión a la VPN de HTB confirmada (OpenVPN Connect):

![OpenVPN conectado](./Imagenes/09-openvpn-connected.png)

En vez de copiar el `.vhd` de 5 GB localmente —tal y como pedía explícitamente la nota que **no** se hiciera—, se accede directamente al recurso compartido por su ruta UNC desde el explorador de archivos de Windows:

![explorador en el recurso Backups](./Imagenes/10-explorer-backup-share.png)

```
\\10.129.136.29\Backups\WindowsImageBackup\L4mpje-PC\Backup 2019-02-22 124351\
```

Se abre el archivo `.vhd` más grande **directamente con 7-Zip sobre la ruta de red**, sin copiarlo previamente a disco local:

![7-Zip abriendo el VHD](./Imagenes/11-7zip-opening-vhd.png)

7-Zip trata el `.vhd` como un contenedor de archivos (igual que haría con un `.zip`) y monta virtualmente el sistema de archivos NTFS que contiene, permitiendo navegar por su estructura de carpetas como si fuera un disco normal:

![raíz del VHD en 7-Zip](./Imagenes/12-7zip-vhd-root.png)

### ¿Qué es un VHD y por qué se puede abrir con 7-Zip sin montarlo como disco?

Un archivo **`.vhd`** (Virtual Hard Disk) es un contenedor binario que almacena, bloque a bloque, el contenido completo de un disco duro virtual — incluyendo su tabla de particiones y su sistema de archivos NTFS interno. Normalmente se "monta" como una unidad más del sistema operativo (`Discmgmt.msc` o `Mount-VHD` en PowerShell), pero esto requiere permisos administrativos y, sobre todo, **descargar el archivo completo primero**.

**7-Zip**, al igual que con los `.zip`/`.iso`, sabe **parsear el formato VHD** y leer directamente su sistema de archivos interno sin necesidad de montarlo como unidad del sistema operativo ni de descargarlo entero: solo necesita leer los bloques que contienen la tabla de archivos (MFT) y, después, únicamente los bloques de los archivos concretos que se quieran extraer. Esto permite **navegar y extraer archivos individuales de un VHD de varios GB alojado en una ruta de red (UNC), leyendo solo unos pocos KB/MB** del total — resolviendo exactamente la restricción que imponía la nota de los sysadmins.

Se navega hasta `Windows\System32\config`, la carpeta donde Windows guarda las colmenas (*hives*) del registro, incluidas las credenciales locales:

![System32/config en 7-Zip](./Imagenes/13-7zip-system32-config.png)

Se extraen únicamente los archivos **`SAM`** y **`SYSTEM`** (apenas unos pocos MB en total, frente a los 5 GB del VHD completo) y se sirven desde una máquina Windows auxiliar mediante un servidor HTTP simple en Python, descargándolos después con `wget` desde la máquina atacante Linux:

![wget SAM y SYSTEM](./Imagenes/14-wget-sam-system.png)

Con ambos archivos de registro ya en local, se extraen los hashes de contraseña con Impacket:

```
secretsdump.py -sam SAM -system SYSTEM LOCAL
```

![secretsdump hashes locales](./Imagenes/15-secretsdump-local-hashes.png)

🛠️ **`secretsdump.py`** (parte de la suite **Impacket**) reconstruye y descifra la base de datos **SAM** (Security Account Manager, donde Windows guarda los hashes de las cuentas locales) usando la **bootKey**, una clave derivada de varios valores almacenados en la colmena **SYSTEM**. El flag `LOCAL` le indica que trabaje sobre archivos de registro extraídos localmente (en vez de conectarse en vivo a un host remoto por SMB/RPC).

Se obtienen los hashes NTLM locales de `Administrator`, `Guest` y, crucialmente, del usuario **`L4mpje`** — el nombre del perfil visto antes en la ruta del backup (`L4mpje-PC`).

### ¿Qué es NTLM y por qué se puede crackear offline?

El **hash NTLM** es el resultado de aplicar MD4 a la contraseña (en formato UTF-16LE), sin *salt*. Esto significa que, dado el hash, un atacante puede **probar offline** millones de contraseñas candidatas (de un diccionario como `rockyou.txt`) calculando su hash NTLM y comparándolo, sin necesidad de contactar con el servidor ni arriesgarse a un bloqueo de cuenta por intentos fallidos.

Se intenta crackear el hash de `L4mpje` con Hashcat, usando el modo **1000** (NTLM) contra el diccionario `rockyou.txt`:

```
hashcat -m 1000 hash /usr/share/wordlists/rockyou.txt
```

![hashcat iniciando](./Imagenes/16-hashcat-start.png)

![hashcat contraseña obtenida](./Imagenes/17-hashcat-cracked-password.png)

🔒 Contraseña en claro omitida a propósito.

Con esa contraseña, se conecta por **SSH** (recordando que el puerto 22 estaba abierto, un dato inusual anotado durante el reconocimiento):

```
ssh L4mpje@10.129.136.29
```

![ssh L4mpje](./Imagenes/18-ssh-l4mpje.png)

![shell como L4mpje](./Imagenes/19-shell-l4mpje.png)

Acceso confirmado como el usuario `L4mpje` en el host `BASTION`.

### Flag de usuario

![user.txt](./Imagenes/20-user-flag.png)

🔒 Contenido de la flag omitido a propósito.

---

## 4. Escalada de privilegios

Enumerando el software instalado en `Program Files (x86)` se localiza **mRemoteNG**:

![mRemoteNG instalado](./Imagenes/21-mremoteng-installed.png)

🛠️ **mRemoteNG** es un gestor de conexiones remotas de código abierto que permite administrar múltiples sesiones RDP, VNC, SSH, etc. desde una sola interfaz, guardando las credenciales de cada conexión en un archivo de configuración propio cifrado.

Se consulta HackTricks para el procedimiento exacto de extracción de credenciales de gestores de conexiones remotas:

![HackTricks mRemoteNG](./Imagenes/22-hacktricks-mremoteng.png)

Se localiza el archivo de configuración del usuario `L4mpje`:

![ubicación de confCons.xml](./Imagenes/23-confcons-xml-location.png)

```
C:\Users\L4mpje\AppData\Roaming\mRemoteNG\confCons.xml
```

Se vuelca su contenido con `type`:

![contenido de confCons.xml](./Imagenes/24-confcons-xml-content.png)

El XML contiene (al menos) dos conexiones guardadas: una con `Username="Administrator"` cuyo campo `Password` está **cifrado**, y otra hacia `192.168.1.75` con el usuario `L4mpje`.

### ¿Qué es el cifrado de mRemoteNG y por qué se puede revertir sin conocer la contraseña maestra?

mRemoteNG cifra el campo `Password` de cada conexión guardada con **AES** (en el modo configurado, típicamente GCM o CBC según la versión), derivando la clave de cifrado a partir de una **contraseña maestra**. Si el usuario **no configuró** una contraseña maestra personalizada, mRemoteNG usa una **cadena fija por defecto, conocida públicamente** (codificada en el propio binario de la aplicación).

Herramientas como **`mremoteng_decrypt.py`** implementan exactamente el mismo esquema de cifrado (algoritmo, modo, derivación de clave) que usa mRemoteNG, por lo que pueden **descifrar el campo `Password`** de cualquier `confCons.xml` que use la contraseña maestra por defecto, sin necesidad de conocerla ni de fuerza bruta — simplemente invirtiendo el cifrado documentado.

```
python3 mremoteng_decrypt.py -s <blob_cifrado_del_atributo_Password>
```

![mremoteng_decrypt](./Imagenes/25-mremoteng-decrypt.png)

🔒 Contraseña en claro de `Administrator` omitida a propósito.

Se valida la credencial descifrada contra el servicio WinRM con NetExec:

```
netexec winrm 10.129.136.29 -u 'administrator' -p '<contraseña_descifrada>'
```

![netexec winrm Pwn3d](./Imagenes/26-netexec-winrm-admin-pwned.png)

🛠️ **`Pwn3d!`** es la marca que usa NetExec cuando, además de validar la credencial, confirma que la cuenta tiene privilegios suficientes para una sesión administrativa remota (en este caso, a través de WinRM).

Shell interactiva con **`evil-winrm`**:

```
evil-winrm -u 'administrator' -p '<contraseña_descifrada>' -i 10.129.136.29
```

![evil-winrm Administrator](./Imagenes/27-evil-winrm-administrator-shell.png)

🛠️ **`evil-winrm`** es un cliente de **WinRM** (Windows Remote Management, el protocolo detrás de PowerShell Remoting) escrito en Ruby, que facilita obtener una shell de PowerShell interactiva remota autenticándose con usuario/contraseña o hash NTLM.

Acceso confirmado como `Administrator`.

---

## 5. Post-explotación y flags

- 🔒 **user.txt**: obtenida en el escritorio de `L4mpje` tras el acceso por SSH. Contenido omitido a propósito.
- 🔒 **root.txt**: obtenida en el escritorio de `Administrator` tras el acceso por `evil-winrm`. Contenido omitido a propósito.

![root.txt](./Imagenes/28-root-txt.png)

---

## 6. Lección aprendida y recomendaciones defensivas

Esta máquina demuestra cómo un recurso compartido de backup mal protegido puede comprometer completamente un sistema, **incluso cuando el atacante no puede (o no debería) transferir los archivos de backup completos** — la restricción de ancho de banda no es una mitigación de seguridad real si el contenido sigue siendo legible de forma selectiva.

**Recomendaciones:**
- Nunca exponer recursos SMB con acceso anónimo/`guest` de lectura **y escritura**, y mucho menos si contienen backups completos del sistema.
- Restringir el acceso a los recursos de backup únicamente a cuentas de servicio autenticadas y con el mínimo privilegio necesario (lectura, nunca escritura, para consumidores que no sean el propio proceso de backup).
- No reutilizar contraseñas entre cuentas de servicio/backup y cuentas de usuario reales, ni asumir que un backup "es solo para recuperación" y por tanto no necesita la misma protección que el sistema en producción.
- Evitar almacenar credenciales en gestores de conexiones remotas (mRemoteNG, RDCMan) sin configurar una **contraseña maestra robusta y personalizada** — nunca confiar en el valor por defecto de la aplicación.
- Forzar la firma de mensajes SMB y deshabilitar SMBv1 en todos los hosts, incluso si no es la vía de explotación en esta máquina concreta.
- Aplicar políticas de contraseñas robustas: la contraseña de `L4mpje` cayó ante un diccionario público (`rockyou.txt`) en segundos.

---

## 7. Glosario de herramientas y comandos

| Herramienta/Comando | Propósito |
|---|---|
| `ping` | Comprobar conectividad y estimar el sistema operativo remoto por el TTL de respuesta. |
| `nmap` | Escaneo de puertos y detección de servicios/versiones (`-sS`, `-Pn`, `-sCV`, `-p-`). |
| `netexec` (NetExec) | Enumeración y validación de credenciales contra SMB/WinRM en entornos Windows. |
| `smbclient` | Cliente interactivo para navegar y descargar archivos de un recurso compartido SMB. |
| `7-Zip` | Compresor/descompresor capaz de leer el contenido de un `.vhd` como un archivo contenedor, sin montarlo. |
| `secretsdump.py` (Impacket) | Extracción y descifrado de hashes de credenciales a partir de colmenas SAM/SYSTEM. |
| `hashcat` | Cracking de hashes por fuerza bruta/diccionario (modo `-m 1000` = NTLM). |
| `ssh` | Acceso remoto por línea de comandos cifrado; aquí, sobre un servicio OpenSSH para Windows. |
| `mRemoteNG` | Gestor de conexiones remotas (RDP/VNC/SSH) con almacén de credenciales cifrado propio. |
| `mremoteng_decrypt.py` | Script que replica el esquema de cifrado de mRemoteNG para descifrar contraseñas guardadas. |
| `evil-winrm` | Cliente de WinRM para obtener una shell interactiva de PowerShell remota. |

---

## 8. Flujo de ataque

```mermaid
flowchart TD
    A[Enumerar SMB con sesión guest/anónima] --> B{¿Recurso Backups<br/>accesible con lectura/escritura?}
    B -- No --> B1[Buscar otro vector]
    B -- Sí --> C[Leer note.txt:<br/>no descargar el backup completo]
    C --> D[Localizar archivos .vhd dentro de WindowsImageBackup]
    D --> E[Abrir el .vhd directamente con 7-Zip<br/>sobre la ruta UNC, sin copiarlo]
    E --> F[Extraer solo SAM y SYSTEM desde<br/>Windows/System32/config]
    F --> G[secretsdump.py -sam -system LOCAL<br/>→ hashes NTLM locales]
    G --> H[Hashcat -m 1000 + rockyou<br/>→ contraseña de L4mpje]
    H --> I[SSH como L4mpje → user.txt]
    I --> J{¿mRemoteNG instalado?}
    J -- No --> J1[Buscar otra vía de escalada]
    J -- Sí --> K[Leer confCons.xml:<br/>credencial cifrada de Administrator]
    K --> L[mremoteng_decrypt.py<br/>→ contraseña en claro]
    L --> M[netexec/evil-winrm como Administrator]
    M --> N[root.txt — Compromiso total]
```

---

*Escrito por [Arabot](https://github.com/Caan31) · Hack The Box · práctica CPTS · 2026*
