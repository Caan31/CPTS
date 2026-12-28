# Shoppy — Hack The Box (Writeup CPTS)

**Plataforma:** Hack The Box
**Dificultad:** Fácil
**SO:** Linux
**Autor de la máquina:** No confirmado en las capturas
**Fecha de resolución:** 28/12/2026
**Técnicas:** NoSQL Injection (bypass de login y de búsqueda) · Cracking de hash MD5 · Fuzzing de vhosts · Mattermost (credenciales filtradas en chat interno) · Extracción de cadenas de un binario (`strings -e l`) · Abuso de `sudo` acotado · Abuso del grupo `docker` (montaje de `/` + `chroot`)

---

## 1. Reconocimiento

Ping inicial para confirmar conectividad y TTL:

![ping](./Imagenes/01-ping.png)

🛠️ `ping -c 2 <IP>`: envía 2 paquetes ICMP echo-request. El **TTL de respuesta (63)** es indicio típico de un sistema **Linux** (suelen responder con TTL 64, y 63 corresponde a un salto de red de diferencia).

Escaneo completo de puertos con Nmap:

```
nmap -sS -Pn -vvv --min-rate 5000 --open -n -p- -oN AllPorts 10.129.227.233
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

3 puertos abiertos: **22** (SSH), **80** (HTTP) y **9093** (HTTP, servicio identificado como `copycat`).

Script propio de enumeración (`enum-nmap`) para resumir el resultado en una tabla legible:

![enum-nmap](./Imagenes/03-enum-nmap-script.png)

---

## 2. Enumeración

Escaneo de versión de servicios y scripts NSE por defecto sobre los puertos detectados:

```
nmap -sS -Pn -sCV -T5 -n -p22,80,9093 -oN Ports 10.129.227.233
```

![nmap sCV](./Imagenes/04-nmap-sCV.png)

Datos clave obtenidos:
- **OpenSSH 8.4p1 Debian** en el puerto 22.
- **nginx 1.23.1** en el puerto 80, con una redirección HTTP a `http://shoppy.htb` (indicio de **virtual hosting** por cabecera `Host`).
- En el puerto 9093, un servidor **Golang `net/http`** que expone métricas internas estilo Prometheus en `/evox/about`.

💡 **¿Qué importa de la redirección a `shoppy.htb`?** El servidor nginx no responde a peticiones por IP directa en el puerto 80 — exige la cabecera `Host: shoppy.htb` para servir el contenido real. Esto es una señal clara de que hay que resolver ese nombre localmente antes de seguir enumerando.

Se añade el dominio al `/etc/hosts` local:

![etc/hosts](./Imagenes/05-etc-hosts-shoppy.png)

```
10.129.227.233  shoppy.htb
```

Visitando `http://shoppy.htb` se encuentra una página de tipo "coming soon", sin funcionalidad aparente:

![Shoppy coming soon](./Imagenes/06-shoppy-coming-soon.png)

Fuzzing de directorios con Gobuster:

```
sudo gobuster dir -u http://shoppy.htb -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-medium.txt -t 200
```

![gobuster dir](./Imagenes/07-gobuster-dir.png)

🛠️ `gobuster dir` fuerza bruta rutas del servidor web contra un diccionario (`-w`), usando `-t 200` hilos concurrentes para acelerar el escaneo.

Se descubren `/admin` (redirige con 302 a `/login`) y `/login` (200 OK). Visitando `/login` aparece un panel de autenticación propio de la aplicación, **"Shoppy Admin"**:

![Shoppy Admin login](./Imagenes/08-shoppy-admin-login.png)

---

## 3. Acceso inicial

### Interceptando y manipulando el login con Burp Suite

Se activa la intercepción de peticiones con Burp Suite:

![Burp intercept on](./Imagenes/09-burp-intercept-on.png)

La petición original de login envía `username=admin&password=admin`, y el servidor responde con una redirección a `/login?error=WrongCredentials` — las credenciales por defecto no funcionan, pero el formato de la respuesta (una redirección con un parámetro de error específico) es informativo:

![petición de login capturada](./Imagenes/10-burp-login-request-captured.png)

💡 **¿Qué pistas apuntan a una base de datos NoSQL?** La cookie de sesión usa un esquema de cifrado con el prefijo `RudderEncrypt`, propio de ciertos *stacks* de aplicaciones web basados en Node.js/Express. Combinado con el hecho de que el backend distingue explícitamente el error `WrongCredentials`, es razonable sospechar de un backend **MongoDB**, una base de datos NoSQL con una sintaxis de consulta basada en operadores (`$or`, `$ne`, `$where`...) — un terreno clásico para la inyección **NoSQL**.

Se consulta una referencia de payloads típicos de inyección en MongoDB:

![payloads de MongoDB](./Imagenes/11-nosql-payloads-reference.png)

### ¿Qué es la inyección NoSQL (MongoDB) y por qué funciona aquí?

A diferencia de SQL, MongoDB construye sus consultas como **documentos JSON/BSON**. Cuando una aplicación web concatena directamente el valor recibido del usuario dentro de la condición de búsqueda sin sanear ni tipar el dato, un atacante puede inyectar **operadores de comparación de MongoDB** en lugar de un simple valor de cadena. Por ejemplo, el payload:

```
' || '1'=='1
```

Si el backend interpreta este valor dentro de una expresión `$where` evaluada como JavaScript (una práctica insegura, pero habitual en implementaciones antiguas), la condición `'1'=='1'` es **siempre verdadera**, independientemente de las credenciales reales almacenadas — logrando así un **bypass de autenticación** sin conocer ninguna contraseña.

Se modifica el campo `username` con este payload:

```
username=admin' || '1'=='1&password=admin
```

![bypass de login con NoSQLi](./Imagenes/12-burp-nosqli-bypass-admin.png)

El servidor responde ahora con una redirección a `/admin` — **el login se ha evadido completamente**.

### Panel de administración

![panel de productos de Shoppy](./Imagenes/13-admin-products-page.png)

El panel `/admin` muestra un listado de productos de la tienda y un botón **"Search for users"**, una segunda superficie de ataque a explorar.

En el buscador de usuarios se repite la misma técnica de inyección en el parámetro `username` de la URL:

```
http://shoppy.htb/admin/search-users?username='||'1'=='1
```

![búsqueda de usuarios con NoSQLi](./Imagenes/14-search-users-nosqli.png)

Al forzar de nuevo una condición siempre verdadera, la búsqueda devuelve **todos los usuarios** de la base de datos en lugar de ninguno, y habilita un botón de exportación de los resultados. Descargando el fichero generado:

```
http://shoppy.htb/exports/export-search.json
```

![JSON de usuarios con hashes](./Imagenes/15-export-search-json-hashes.png)

El export contiene dos usuarios, `admin` y `josh`, cada uno con su **hash de contraseña** almacenado (formato MD5, 32 caracteres hexadecimales).

### ¿Por qué se puede crackear un hash MD5 de contraseña?

MD5 es un algoritmo de *hashing* **rápido y sin *salt*** cuando se usa de forma ingenua para almacenar contraseñas (su diseño original ni siquiera es para ese propósito). Esto permite a un atacante calcular offline el hash de millones de contraseñas candidatas de un diccionario y compararlas directamente contra el hash filtrado, sin interactuar con el servidor ni arriesgar un bloqueo de cuenta.

Se intenta crackear el hash de `josh` con Hashcat, usando el modo **0** (MD5 puro) contra `rockyou.txt`:

```
hashcat -m 0 6ebcea65320589ca4f2f1ce039975995 /usr/share/wordlists/rockyou.txt
```

![hashcat iniciando](./Imagenes/16-hashcat-start.png)

![hashcat contraseña obtenida](./Imagenes/17-hashcat-cracked-password.png)

Contraseña en claro obtenida: `remembermethisway`.

### Descubrimiento de un segundo vhost

Al igual que el servidor exigía la cabecera `Host: shoppy.htb`, es razonable sospechar que existan **otros vhosts** configurados en el mismo servidor nginx. Se realiza fuzzing de vhosts:

```
gobuster vhost -u http://shoppy.htb -w /usr/share/seclists/Discovery/DNS/bitquark-subdomains-top100000.txt --append-domain
```

![gobuster vhost mattermost](./Imagenes/18-gobuster-vhost-mattermost.png)

🛠️ `gobuster vhost` prueba, uno a uno, los subdominios del diccionario como cabecera `Host` en la petición HTTP, y compara el tamaño/código de respuesta frente al comportamiento por defecto para detectar vhosts "ocultos" que no son visibles vía DNS normal.

Se descubre el vhost **`mattermost.shoppy.htb`**, que se añade al `/etc/hosts`:

![etc/hosts mattermost](./Imagenes/19-etc-hosts-mattermost.png)

Al visitarlo aparece una instancia de **Mattermost** (plataforma de chat interno de código abierto, similar a Slack):

![login de Mattermost](./Imagenes/20-mattermost-login.png)

🛠️ **Mattermost** es una plataforma de mensajería de equipo autoalojada. Encontrar una instancia interna de este tipo es significativo: suele contener comunicación real entre empleados, incluyendo —con demasiada frecuencia— credenciales compartidas de forma informal.

Con las credenciales obtenidas antes (`josh` / `remembermethisway`) se accede a la plataforma. En el canal público **"Coffee Break"** se encuentran mensajes informales entre empleados (sin relevancia para la explotación):

![canal Coffee Break](./Imagenes/21-mattermost-coffee-break-channel.png)

Pero en el canal privado **"Deploy Machine"**, al que el usuario `josh` también pertenece, aparece una conversación entre `jaeger` y `josh` con credenciales **en texto plano** para una máquina de despliegue:

![credenciales filtradas en Deploy Machine](./Imagenes/22-mattermost-deploy-machine-credentials.png)

> *"Hey @josh, For the deploy machine, you can create an account with these creds: username: jaeger / password: Sh0ppyBest@pp! And deploy on it."*

💡 **¿Por qué importa esto?** Independientemente de para qué se crease originalmente esa cuenta (una "máquina de despliegue" ficticia dentro del contexto de la máquina), la credencial es perfectamente válida para autenticarse en el propio host por SSH — un ejemplo real y muy común de cómo las conversaciones internas de equipo filtran secretos que deberían vivir en un gestor de contraseñas, no en un chat.

Con esa credencial se conecta por **SSH**:

```
ssh jaeger@10.129.227.233
```

![shell SSH como jaeger](./Imagenes/23-ssh-jaeger-user-flag.png)

Acceso confirmado como `jaeger`.

### Flag de usuario

🔒 **user.txt**: encontrada en el directorio personal de `jaeger` tras el acceso por SSH. Contenido omitido a propósito.

---

## 4. Escalada de privilegios

Se comprueban los privilegios `sudo` del usuario `jaeger`:

```
sudo -l
```

![sudo -l](./Imagenes/24-sudo-l-password-manager.png)

🛠️ `sudo -l` lista los comandos que el usuario actual puede ejecutar con privilegios elevados (u otro usuario), según la configuración de `/etc/sudoers`. Aquí se revela que `jaeger` puede ejecutar, como el usuario **`deploy`**, el binario `/home/deploy/password-manager` sin restricción de argumentos.

Se analiza el binario con `strings`, para buscar cadenas de texto legibles embebidas en el ejecutable:

```
strings /home/deploy/password-manager
```

![strings sobre el binario](./Imagenes/25-strings-password-manager.png)

El binario resulta ser un "gestor de contraseñas" casero (de Josh) que, al ejecutarse, pide una **contraseña maestra** antes de revelar cualquier credencial almacenada. No se observa la contraseña maestra entre las cadenas ASCII estándar.

### ¿Qué es `strings -e l` y por qué revela algo que `strings` normal no muestra?

Por defecto, `strings` busca únicamente secuencias de caracteres **ASCII de 8 bits** imprimibles dentro de un binario. Si el desarrollador del programa incluyó algún literal de cadena codificado en **UTF-16 little-endian** (por ejemplo, por cómo el compilador o una biblioteca concreta maneja ciertas cadenas internamente, intencionadamente o no), esos bytes aparecerán como ruido ilegible en un `strings` normal — cada carácter real queda intercalado con un byte `0x00`, lo que rompe la detección de cadenas ASCII contiguas.

La flag `-e l` (*encoding*: little-endian de 16 bits) le indica a `strings` que reinterprete el binario agrupando los bytes de dos en dos, en ese orden, revelando el texto oculto:

```
strings -e l /home/deploy/password-manager
```

![strings -e l revela Sample](./Imagenes/26-strings-e-l-sample.png)

Aparece la cadena **`Sample`** — candidata evidente a ser la contraseña maestra (posiblemente un valor de prueba que el desarrollador olvidó cambiar).

Se ejecuta el binario con `sudo` como el usuario `deploy`, usando `Sample` como contraseña maestra:

```
sudo -u deploy /home/deploy/password-manager
```

![ejecución con sudo como deploy](./Imagenes/27-sudo-password-manager-deploy-creds.png)

El programa revela las credenciales reales del usuario `deploy`:

```
username: deploy
password: Deploying@pp!
```

Con esa contraseña se cambia de usuario:

```
su deploy
```

![shell como deploy](./Imagenes/28-su-deploy-shell.png)

Acceso confirmado como `deploy`.

### Escalada final vía el grupo `docker`

Se comprueban los grupos del usuario `deploy`:

```
id
```

![grupo docker e imágenes disponibles](./Imagenes/29-docker-group-images.png)

`deploy` pertenece al grupo **`docker`**, y hay una imagen `alpine` disponible localmente (`docker images`).

### ¿Por qué pertenecer al grupo `docker` equivale a ser root?

El demonio de Docker (`dockerd`) se ejecuta como **root** en el host, y el socket de control (`/var/run/docker.sock`) solo exige pertenecer al grupo `docker` para poder usarlo — no exige privilegios de root explícitos del usuario que lo invoca. Esto significa que **cualquier usuario del grupo `docker` puede pedirle al demonio que lance un contenedor con cualquier configuración**, incluyendo montar volúmenes del host con permisos de lectura/escritura total. Es, en la práctica, una vía de escalada a root equivalente a tener la contraseña de root.

Se consulta GTFOBins para la técnica exacta de escalada vía Docker:

![GTFOBins docker](./Imagenes/30-gtfobins-docker.png)

```
docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh
```

🛠️ **Desglose del comando:**
- `-v /:/mnt`: monta la **raíz completa del sistema de archivos del host** (`/`) dentro del contenedor, en la ruta `/mnt`.
- `--rm`: elimina el contenedor automáticamente al salir (no deja rastro persistente).
- `-it`: modo interactivo con terminal (TTY) asignado.
- `alpine`: imagen base mínima, ya disponible localmente.
- `chroot /mnt /bin/sh`: cambia la raíz efectiva del propio proceso del contenedor a `/mnt` (el sistema de archivos del host montado) y lanza una shell.

Tras el `chroot`, cualquier acción dentro de esa shell opera directamente sobre los archivos reales del host, con los permisos que Docker/el proceso tenga (root, al ejecutarse el demonio como tal).

![chroot y acceso a root.txt](./Imagenes/31-docker-chroot-root-txt.png)

Dentro del `chroot`, navegando a `/root/`, se encuentra `root.txt`. Para dejar una vía de acceso persistente como root **fuera** del contenedor (en la sesión normal de `deploy` en el host), se asigna el bit **SUID** al binario `/bin/bash`:

```
chmod u+s /bin/bash
```

💡 **¿Por qué `chmod u+s` sobre `/bin/bash`?** El bit SUID (*Set User ID*) hace que, al ejecutar ese binario, el proceso adquiera los permisos del **propietario del archivo** (root, en este caso) en lugar de los del usuario que lo invoca. Al hacer esto dentro del `chroot` —que apunta al sistema de archivos real del host—, el cambio persiste también fuera del contenedor, en el `/bin/bash` real del sistema.

Al salir del contenedor y ejecutar `bash` con el flag que preserva privilegios efectivos (`-p`, necesario porque Bash por defecto *descarta* el SUID si detecta que el UID real y el efectivo no coinciden):

```
exit
bash -p
```

![shell de root tras SUID en bash](./Imagenes/32-suid-bash-root-shell.png)

Acceso confirmado como `root`.

---

## 5. Post-explotación y flags

- 🔒 **user.txt**: obtenida en el directorio personal de `jaeger` tras el acceso por SSH. Contenido omitido a propósito.
- 🔒 **root.txt**: obtenida en `/root/` tras el abuso del grupo `docker` (visible dentro del `chroot`). Contenido omitido a propósito.

---

## 6. Lección aprendida y recomendaciones defensivas

Esta máquina demuestra cómo una cadena de fallos pequeños e **independientes entre sí** —una inyección NoSQL por falta de saneamiento de entrada, credenciales compartidas en texto plano en un chat interno, y un binario "de seguridad" con un secreto hardcodeado y mal ofuscado— puede escalar, paso a paso, hasta el compromiso total del host, culminando en el clásico (y muy peligroso) escenario de pertenencia al grupo `docker`.

**Recomendaciones:**
- Nunca construir consultas a MongoDB (u otras bases NoSQL) concatenando directamente la entrada del usuario; usar siempre operadores parametrizados de los drivers oficiales y validar/tipar estrictamente los campos esperados (por ejemplo, rechazar objetos JSON donde se espera una cadena simple).
- No almacenar contraseñas con hashes rápidos y sin *salt* (MD5); usar algoritmos diseñados específicamente para contraseñas como `bcrypt`, `scrypt` o `Argon2`.
- Nunca compartir credenciales en texto plano por chat interno (Slack, Mattermost, Teams...), ni siquiera entre compañeros de confianza — usar un gestor de secretos dedicado con control de acceso.
- No depender de la "ofuscación" (como esconder un secreto en una codificación de caracteres poco habitual) como mecanismo de seguridad real: cualquier secreto embebido en un binario es, por definición, extraíble por quien tenga acceso de lectura a ese binario.
- Evitar añadir usuarios al grupo `docker` salvo que sea estrictamente necesario — equivale, en la práctica, a darles privilegios de root sobre el host; considerar alternativas como *rootless Docker* o Podman en entornos multiusuario.
- Restringir los binarios ejecutables vía `sudo` al mínimo indispensable y auditar regularmente la configuración de `sudoers`, prestando especial atención a binarios propios (no estándar del sistema) que puedan abrir rutas de escalada inesperadas.

---

## 7. Glosario de herramientas y comandos

| Herramienta/Comando | Propósito |
|---|---|
| `ping` | Comprobar conectividad y estimar el sistema operativo remoto por el TTL de respuesta. |
| `nmap` | Escaneo de puertos y detección de servicios/versiones (`-sS`, `-Pn`, `-sCV`, `-p-`). |
| `gobuster dir` | Fuzzing de directorios/archivos de un servidor web contra un diccionario. |
| `gobuster vhost` | Fuzzing de vhosts (subdominios servidos por cabecera `Host`) en un mismo servidor web. |
| `Burp Suite` | Proxy de intercepción para capturar y manipular peticiones HTTP antes de enviarlas. |
| Inyección NoSQL (MongoDB) | Manipulación de operadores de consulta (`$or`, `$where`, `||`) para alterar la lógica de autenticación/búsqueda. |
| `hashcat` | Cracking de hashes por fuerza bruta/diccionario (modo `-m 0` = MD5). |
| `ssh` | Acceso remoto por línea de comandos cifrado. |
| `sudo -l` | Listar los comandos que el usuario actual puede ejecutar con privilegios elevados. |
| `strings` / `strings -e l` | Extraer cadenas de texto legibles de un binario; `-e l` las busca en codificación UTF-16LE. |
| `su` | Cambiar de usuario dentro de una sesión activa, tras introducir su contraseña. |
| `docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh` | Técnica de GTFOBins para escalar a root abusando de la pertenencia al grupo `docker`. |
| `chmod u+s` | Asignar el bit SUID a un binario, para que se ejecute con los permisos de su propietario. |
| `bash -p` | Ejecutar Bash preservando el UID/GID efectivos (necesario tras explotar un SUID en el propio bash). |

---

## 8. Flujo de ataque

```mermaid
flowchart TD
    A[Enumerar puertos: 22, 80, 9093] --> B[Añadir shoppy.htb al /etc/hosts]
    B --> C[Gobuster dir → /login, /admin]
    C --> D{¿Login vulnerable a NoSQL Injection?}
    D -- No --> D1[Buscar otro vector]
    D -- Sí --> E["admin' || '1'=='1" → bypass de login]
    E --> F[Panel /admin → Search for users]
    F --> G[NoSQLi en búsqueda → exportar JSON con hashes MD5]
    G --> H[Hashcat -m 0 + rockyou → contraseña de josh]
    H --> I[Gobuster vhost → mattermost.shoppy.htb]
    I --> J[Login en Mattermost como josh]
    J --> K[Canal privado Deploy Machine → credenciales de jaeger]
    K --> L[SSH como jaeger → user.txt]
    L --> M[sudo -l → password-manager como deploy]
    M --> N["strings -e l → contraseña maestra 'Sample'"]
    N --> O[sudo password-manager → credenciales de deploy]
    O --> P[su deploy]
    P --> Q{¿deploy en el grupo docker?}
    Q -- No --> Q1[Buscar otra vía de escalada]
    Q -- Sí --> R[docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh]
    R --> S[chmod u+s /bin/bash dentro del chroot]
    S --> T[bash -p → root.txt — Compromiso total]
```

---

*Escrito por [Arabot](https://github.com/Caan31) · Hack The Box · práctica CPTS · 2026*
