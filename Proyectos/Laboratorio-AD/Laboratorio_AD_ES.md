# Laboratorio de Active Directory — arabot.local

> Despliegue, ataque y mitigación de un entorno de dominio Windows construido desde cero.

**Autor:** Carlos Aragón (Arabot) · **Fecha:** Diciembre 2026 · **Dominio:** arabot.local

📄 Informe completo en Word/PDF (ES/EN): [`Laboratorio_AD_Informe_ES.docx`](Laboratorio_AD_Informe_ES.docx) · [`Laboratorio_AD_Informe_ES.pdf`](Laboratorio_AD_Informe_ES.pdf) · [`AD_Lab_Report_EN.docx`](AD_Lab_Report_EN.docx) · [`AD_Lab_Report_EN.pdf`](AD_Lab_Report_EN.pdf)

---

## Resumen ejecutivo

Este proyecto documenta el diseño, despliegue y ataque completo de un laboratorio de Active Directory propio (dominio `arabot.local`), construido desde cero sobre Windows Server 2016 y dos estaciones cliente Windows 10, con el objetivo de practicar y demostrar técnicas reales de pentesting interno de Windows/AD de forma legal y controlada.

El laboratorio reproduce configuraciones inseguras habituales en entornos corporativos reales (resolución de nombres por difusión activa, SMB signing deshabilitado, credenciales expuestas en atributos de AD, cuentas de servicio con SPN, delegación Kerberos mal configurada) y, sobre esa base, se ejecutaron de forma encadenada nueve técnicas de ataque distintas, culminando con compromiso total del dominio (Golden Ticket) y persistencia mediante pass-the-ticket.

## Objetivo del proyecto

- Diseñar y desplegar un dominio de Active Directory funcional (bosque, DC, clientes unidos al dominio).
- Practicar el ciclo completo de un pentest interno: reconocimiento, explotación de protocolos de resolución de nombres, movimiento lateral, escalada de privilegios y compromiso total del dominio.
- Documentar cada técnica con metodología clara, evidencias reales y referencias a la causa raíz.
- Producir recomendaciones defensivas aplicables a entornos corporativos reales.

## Arquitectura del laboratorio

| Equipo | Rol | Sistema operativo | IP |
|---|---|---|---|
| DC-Arabot | Controlador de dominio (arabot.local) | Windows Server 2016 | 192.168.181.144 |
| PC-Gelder | Estación cliente (usuario: gelder) | Windows 10 | 192.168.181.145 |
| PC-Bilo | Estación cliente (usuario: bilo) | Windows 10 | 192.168.181.146 |
| Kali Linux | Equipo atacante | Kali Linux (rolling) | 192.168.181.129 |

![Arquitectura del laboratorio](Imagenes/00-arquitectura-laboratorio.png)

Cuentas de usuario y contraseñas de laboratorio (entorno aislado, sin acceso a Internet, solo fines educativos):

| Usuario | Contraseña de laboratorio | Rol |
|---|---|---|
| Administrador | Password1! | Administrador de dominio |
| gelder | Password2! | Usuario estándar |
| bilo | Password3! | Usuario estándar |
| test | Password4! | Cuenta de pruebas |
| guest | Password5! | Cuenta invitado |

## Metodología

Se siguió una metodología incremental típica de un compromiso de Active Directory: partiendo de un atacante sin credenciales en la red interna, se escaló progresivamente hasta obtener control total del dominio, encadenando cada técnica con la información obtenida en la anterior.

🛠️ Herramientas: Responder, Impacket (`ntlmrelayx.py`, `GetUserSPNs.py`, `GetNPUsers.py`, `ticketer.py`, `psexec.py`), CrackMapExec, John the Ripper, `rpcclient`, Mimikatz, `setspn`.

---

## Fases de ataque

### Fase 1 — Despliegue del dominio y configuración inicial

**Objetivo:** Instalar Windows Server 2016 y desplegar el rol de Dominio de Active Directory (AD DS), creando el bosque `arabot.local`.

**Procedimiento:** Instalación de Windows Server 2016 sobre DC-Arabot, instalación del rol 🛠️ `Active Directory Domain Services` mediante el Administrador del servidor, y promoción del servidor a controlador de dominio creando un nuevo bosque. Posteriormente se unieron al dominio PC-Gelder y PC-Bilo.

**Resultado:** Dominio `arabot.local` operativo con un DC y dos clientes unidos correctamente.

![Instalación Windows Server 2016](Imagenes/01-instalacion-windows-server-2016.png)
![Instalación rol AD DS](Imagenes/02-instalacion-rol-ad-ds.png)
![Creación del bosque arabot.local](Imagenes/03-creacion-bosque-arabot-local.png)
![Equipos unidos al dominio](Imagenes/04-equipos-unidos-al-dominio.png)

### Fase 2 — Envenenamiento LLMNR/NBT-NS/mDNS con Responder

**Objetivo:** Explotar la resolución de nombres por difusión (LLMNR, NBT-NS, mDNS), habilitada por defecto en Windows, para capturar hashes NTLMv2 en tránsito.

**Procedimiento:** Se lanzó 🛠️ `Responder` en la interfaz de red del atacante (Kali). Ante una petición de resolución fallida desde PC-Gelder, Responder suplantó el host solicitado, forzando al cliente a autenticarse y capturando el hash NTLMv2 del usuario `gelder`.

**Resultado:** Hash NTLMv2 de `gelder` capturado, listo para cracking offline.

![Responder LLMNR/NBT-NS activo](Imagenes/05-responder-llmnr-nbtns-activo.png)
![Responder captura NTLMv2 gelder](Imagenes/06-responder-captura-ntlmv2-gelder.png)

### Fase 3 — Cracking de credenciales con John the Ripper

**Objetivo:** Obtener la contraseña en claro a partir del hash NTLMv2 capturado.

**Procedimiento:** El hash se procesó con 🛠️ `John the Ripper` usando un diccionario, obteniendo la contraseña en claro de `gelder` en segundos.

**Resultado:** Credenciales válidas de `gelder` en texto claro.

![John crackea hash de gelder](Imagenes/07-john-crackea-hash-gelder.png)

### Fase 4 — Auditoría de SMB signing y NTLM Relay

**Objetivo:** Identificar hosts sin firma SMB obligatoria y reenviar (relay) la autenticación NTLM en lugar de limitarse a crackearla.

**Procedimiento:** Con 🛠️ `CrackMapExec` se auditó el SMB signing, confirmando `SMB signing: False` en varios equipos. Se lanzó 🛠️ `ntlmrelayx.py` (Impacket) para reenviar la autenticación NTLM capturada por Responder en tiempo real hacia uno de esos hosts.

**Resultado:** Sesión autenticada por relay NTLM confirmada con CrackMapExec (`Pwn3d!`).

![CrackMapExec SMB signing False](Imagenes/08-crackmapexec-smb-signing-false.png)
![CrackMapExec Pwn3d validación](Imagenes/09-crackmapexec-pwn3d-validacion.png)
![ntlmrelayx relay activo](Imagenes/10-ntlmrelayx-relay-activo.png)

### Fase 5 — Explotación vía relay: dump de SAM y RCE

**Objetivo:** Aprovechar la sesión de relay para extraer hashes SAM locales y ejecutar comandos arbitrarios.

**Procedimiento:** Con el módulo de dump de SAM de 🛠️ `ntlmrelayx.py` (vía RemoteRegistry) se extrajeron los hashes locales. Con la opción `-c` se ejecutó un comando remoto, obteniendo reverse shell SYSTEM mediante un payload de 🛠️ `Nishang` (`Invoke-PowerShellTcp`) servido con `python3 -m http.server`.

**Resultado:** Hashes SAM extraídos y reverse shell SYSTEM sin usar ninguna contraseña.

![Relay dump SAM hashes](Imagenes/11-relay-dump-sam-hashes.png)
![ntlmrelayx ejecución de comando](Imagenes/12-ntlmrelayx-ejecucion-comando.png)
![Reverse shell SYSTEM vía relay](Imagenes/13-reverse-shell-system-via-relay.png)

### Fase 6 — Extracción de NTDS.dit (VSS)

**Objetivo:** Extraer los hashes de todas las cuentas del dominio desde el DC.

**Procedimiento:** Con credenciales de administrador de dominio, 🛠️ `CrackMapExec --ntds vss` invocó el Volume Shadow Copy Service en el DC para extraer `NTDS.dit`.

**Resultado:** Volcado completo de hashes NTLM de todo el dominio.

![CrackMapExec NTDS vss](Imagenes/14-crackmapexec-ntds-vss.png)

### Fase 7 — Enumeración RPC y fuga de credenciales en AD

**Objetivo:** Enumerar usuarios vía RPC de bajo privilegio y detectar credenciales filtradas en atributos de AD.

**Procedimiento:** Con 🛠️ `rpcclient` se enumeraron usuarios (`enumdomusers`) y se consultó el detalle de cada cuenta (`queryuser`), hallando una contraseña en claro en el campo `Description`.

**Resultado:** Credenciales adicionales obtenidas sin exploit, solo por mala praxis administrativa.

![rpcclient enumdomusers](Imagenes/15-rpcclient-enumdomusers.png)
![Password en campo Description](Imagenes/16-rpcclient-password-en-descripcion.png)

### Fase 8 — Kerberoasting y AS-REP Roasting

**Objetivo:** Obtener credenciales de cuentas de servicio y de cuentas sin preautenticación Kerberos.

**Procedimiento:** Se asignó un SPN con 🛠️ `setspn`. Con 🛠️ `GetUserSPNs.py` se solicitó un TGS, crackeado con John the Ripper. Por separado, una cuenta con preautenticación deshabilitada permitió, con 🛠️ `GetNPUsers.py`, capturar un hash AS-REP sin credenciales previas.

**Resultado:** Credenciales de servicio y de cuenta AS-REP-Roasteable, ambas validadas con CrackMapExec.

![setspn asignación SPN](Imagenes/17-setspn-asignacion-spn.png)
![GetUserSPNs TGS capturado](Imagenes/18-getuserspns-tgs-capturado.png)
![John crackea TGS Kerberoasting](Imagenes/19-john-crackea-tgs-kerberoasting.png)
![CrackMapExec Pwn3d Kerberoasting](Imagenes/20-crackmapexec-pwn3d-kerberoasting.png)

### Fase 9 — Golden Ticket y persistencia Pass-the-Ticket

**Objetivo:** Lograr persistencia total e indetectable forjando un TGT válido sin contraseñas.

**Procedimiento:** Con privilegios de administrador de dominio, 🛠️ `Mimikatz` (`lsadump::lsa /inject /name:krbtgt`) extrajo el hash de `krbtgt`. Con 🛠️ `ticketer.py` se forjó un Golden Ticket, se configuró `KRB5CCNAME`, y con 🛠️ `psexec.py -n -k` se obtuvo shell SYSTEM en el DC sin usar ninguna contraseña real.

**Resultado:** Shell SYSTEM en DC-Arabot mediante un ticket Kerberos completamente forjado — compromiso total del dominio.

![Cuenta sin preauth Kerberos](Imagenes/21-cuenta-sin-preauth-kerberos.png)
![AS-REP hash capturado](Imagenes/22-asrep-hash-capturado.png)
![Mimikatz dump krbtgt](Imagenes/23-mimikatz-dump-krbtgt.png)
![ticketer forja Golden Ticket](Imagenes/24-ticketer-forja-golden-ticket.png)
![Pass-the-ticket shell SYSTEM DC](Imagenes/25-pass-the-ticket-shell-system-dc.png)

### Técnica adicional — Abuso de icono .scf en recurso SMB

**Objetivo:** Forzar la autenticación NTLM de cualquier usuario, incluido un administrador, con solo explorar una carpeta.

**Procedimiento:** Se depositó en el recurso compartido de `bilo` un fichero `.scf` apuntando su icono a una ruta UNC del atacante (técnica de [pentestlab.blog](https://pentestlab.blog/)). Al explorar la carpeta, cualquier usuario —incluido el Administrador— dispara autenticación SMB hacia el atacante, capturada con Responder.

**Resultado:** Hash NTLMv2 del Administrador capturado solo por listar una carpeta compartida.

![Permisos share SMB bilo](Imagenes/26-permisos-share-smb-bilo.png)
![Fichero scf malicioso](Imagenes/27-fichero-scf-malicioso.png)
![Responder captura hash Administrador scf](Imagenes/28-responder-captura-hash-administrador-scf.png)

---

## Flujo de ataque global

```mermaid
flowchart TD
    A["1. Reconocimiento de red\nLLMNR/NBT-NS/mDNS activos, SMB signing deshabilitado"] --> B["2. Envenenamiento LLMNR/NBT-NS\nResponder captura hash NTLMv2 de gelder"]
    B --> C["3. Cracking de hash\nJohn obtiene contraseña en claro"]
    C --> D["4. NTLM Relay\nntlmrelayx.py reenvía autenticación -> dump SAM / RCE"]
    D --> E["5. Extracción NTDS.dit\nCrackMapExec + VSS vuelca hashes del dominio"]
    E --> F["6. Enumeración RPC\nrpcclient: credenciales en Description"]
    F --> G["7. Kerberoasting / AS-REP Roasting\nGetUserSPNs/GetNPUsers + John"]
    G --> H["8. Golden Ticket\nMimikatz krbtgt -> ticketer.py -> pass-the-ticket"]
    H --> I["9. Abuso .scf en SMB\nFuerza autenticación NTLM del Administrador"]
```

## Resultados y hallazgos

| Vulnerabilidad | Impacto | Mitigación |
|---|---|---|
| LLMNR/NBT-NS/mDNS habilitados | Captura de credenciales NTLMv2 por envenenamiento | Deshabilitar vía GPO; desactivar mDNS |
| SMB signing deshabilitado | NTLM Relay sin conocer contraseñas | Forzar SMB signing obligatorio |
| Contraseñas débiles | Hashes crackeables en segundos | Política de contraseñas robusta + MFA |
| Credenciales en atributo Description | Fuga accesible con RPC de bajo privilegio | Auditoría periódica de atributos AD |
| SPN mal gestionados | Kerberoasting offline | Contraseñas largas/aleatorias (gMSA) |
| Preautenticación Kerberos deshabilitada | AS-REP Roasting sin credenciales | Mantener preautenticación habilitada |
| Exposición del hash krbtgt | Golden Ticket: persistencia total | Rotar krbtgt (x2) tras cualquier compromiso |
| Recursos SMB con escritura para estándar | Abuso .scf fuerza auth de admins | Restringir permisos de escritura |

## Recomendaciones defensivas

- Deshabilitar LLMNR, NBT-NS y mDNS vía GPO en todo el dominio.
- Forzar SMB signing obligatorio en todos los equipos.
- Política de contraseñas robusta + MFA.
- Auditar periódicamente atributos de texto libre de AD (Description, Notes).
- Usar gMSA con contraseñas largas y rotación automática.
- Mantener preautenticación Kerberos habilitada salvo excepción justificada.
- Rotar la contraseña de krbtgt dos veces tras cualquier sospecha de compromiso.
- Restringir permisos de escritura en recursos SMB al mínimo necesario.
- Desplegar monitorización (SIEM/EDR) para relaying NTLM, Kerberoasting y tickets anómalos.

## Herramientas y tecnologías utilizadas

| Categoría | Herramientas |
|---|---|
| Infraestructura | Windows Server 2016, Windows 10, AD DS |
| Envenenamiento de red | Responder |
| Movimiento lateral / Relay | Impacket (`ntlmrelayx.py`, `psexec.py`) |
| Enumeración | CrackMapExec, `rpcclient` |
| Kerberos | Impacket (`GetUserSPNs.py`, `GetNPUsers.py`, `ticketer.py`), `setspn` |
| Post-explotación | Mimikatz, Nishang (`Invoke-PowerShellTcp`) |
| Cracking de hashes | John the Ripper |
| SO del atacante | Kali Linux |

## Conclusión y habilidades demostradas

Este proyecto demuestra de forma práctica y encadenada el ciclo completo de un pentest interno a un entorno Active Directory: desde la explotación de debilidades de protocolo a nivel de red (LLMNR/NBT-NS), pasando por movimiento lateral mediante NTLM Relay, enumeración de información sensible vía RPC, abuso de Kerberos (Kerberoasting y AS-REP Roasting), hasta el compromiso total y persistente del dominio mediante un Golden Ticket. El laboratorio se diseñó y desplegó íntegramente desde cero, demostrando tanto capacidad técnica de pentesting ofensivo como comprensión profunda de la causa raíz y las mitigaciones defensivas necesarias en entornos Windows/Active Directory corporativos.

---

*Escrito por [Carlos Aragón (Arabot)](https://github.com/Caan31) · Laboratorio propio de Active Directory · 2026*

⭐ Si te ha resultado útil este proyecto, considera dejar una estrella en el repositorio.
