#  Pentest de Active Directory — Laboratorio local

🇪🇸 Español · [🇬🇧 English](README.en.md)

Tras el [pentest de Metasploitable2](../01-pentest-metasploitable2), quise llevar el laboratorio al terreno que domina las redes corporativas de verdad: **Windows y Active Directory**. Monté un dominio propio desde cero, lo configuré con los fallos que más se repiten en el mundo real y lo comprometí de principio a fin, situándome en la posición de un atacante que ya ha conseguido un punto de apoyo dentro de la red interna. Este trabajo forma parte de mi preparación para la **eJPTv2** y de mi portfolio.

>  **Entorno controlado y autorizado.** Todo se ha hecho sobre un laboratorio propio, aislado de internet. El dominio y las cuentas son ficticios y se configuraron como vulnerables de forma deliberada, con fines didácticos. Ninguna de estas técnicas debe emplearse contra sistemas ajenos.

> **Confidencialidad.** Las credenciales administrativas reales del servidor (cuenta de administrador del dominio y contraseña DSRM) no aparecen en este documento. Las contraseñas de las cuentas comprometidas tampoco se muestran en claro: se describen por su tipo de debilidad, que es lo que importa para el análisis.

> **Informe ejecutivo (PDF).** Este writeup es la versión técnica. El informe ejecutivo, con formato profesional, control del documento, niveles de severidad y mitigaciones, está aquí: **[Informe-ejecutivo-AD.pdf](Informe-ejecutivo-AD.pdf)**.

---

## Índice

- [1. Alcance](#1-alcance)
- [2. Metodología](#2-metodología)
- [3. Entorno del laboratorio](#3-entorno-del-laboratorio)
- [4. Montaje del dominio](#4-montaje-del-dominio)
- [5. Configuración vulnerable del dominio](#5-configuración-vulnerable-del-dominio)
- [6. Reconocimiento y enumeración](#6-reconocimiento-y-enumeración)
- [7. Incidencias y resolución](#7-incidencias-y-resolución)
- [8. Resumen ejecutivo](#8-resumen-ejecutivo)
- [9. Hallazgos y ataques](#9-hallazgos-y-ataques)
- [10. Recomendaciones y mitigaciones](#10-recomendaciones-y-mitigaciones)
- [11. Conclusiones](#11-conclusiones)
- [12. Herramientas](#12-herramientas)

---

## 1. Alcance

- **Objetivo:** un controlador de dominio (DC) del dominio `Lab.local`, en una red solo-anfitrión aislada.
- **IP del objetivo:** `192.168.56.10` (dirección privada del laboratorio).
- **Atacante:** una máquina Kali en esa misma red (`192.168.56.x`).
- **Punto de partida:** acceso a la red interna, pero **sin credenciales** de ningún tipo. Es el escenario clásico de un pentest interno de Active Directory.
- **Autorización:** el laboratorio es de mi propiedad y está aislado de internet.

## 2. Metodología

Seguí la cadena de ataque habitual en Active Directory, de principio a fin:

1. Montar el dominio: instalar Windows Server, promoverlo a controlador de dominio y asignarle una IP fija.
2. Introducir fallos de configuración representativos del mundo real.
3. Reconocer y enumerar el objetivo desde Kali.
4. Atacar sin credenciales: AS-REP Roasting.
5. Atacar ya con un punto de apoyo: Kerberoasting y *password spraying*.
6. Documentar los hallazgos, su impacto y sus mitigaciones.

## 3. Entorno del laboratorio

- **Virtualización:** VirtualBox, con los discos de las máquinas en una unidad externa para no saturar el equipo.
- **Host:** portátil con Windows, Intel i7-9750H y 8 GB de RAM.
- **Red:** solo-anfitrión aislada (`192.168.56.0/24`), sin salida a internet.

| Máquina | Rol | Sistema | RAM | IP |
|---|---|---|---|---|
| Servidor | Controlador de dominio (`Lab.local`) | Windows Server 2022 Standard (Desktop Experience), evaluación 180 días | 2048 MB *(3072 al inicio)* | `192.168.56.10` (fija) |
| Kali | Máquina de ataque | Kali Linux | 3072 MB | `192.168.56.x` |

![Configuración del controlador de dominio en VirtualBox: Windows Server 2022 sobre un adaptador solo-anfitrión](img/entorno-dc-vm.png)

>  El reparto de memoria (2 GB para el servidor y 3 GB para Kali) es ajustado a propósito. Con 8 GB en el host hay que reservar unos 3 GB para el Windows anfitrión, o el sistema se queda sin memoria al tener las dos máquinas encendidas a la vez.

## 4. Montaje del dominio

El controlador de dominio se levantó en cuatro pasos:

1. Instalación limpia de **Windows Server 2022** en una máquina nueva.
2. Instalación del rol **AD DS** (Active Directory Domain Services) desde el Administrador del servidor.
3. Promoción a controlador de dominio, creando un bosque nuevo: **`Lab.local`**.
4. Configuración de red: **IP fija** `192.168.56.10`, máscara `255.255.255.0` y DNS apuntando a sí mismo (`127.0.0.1`). Un controlador de dominio debe tener siempre IP fija y actuar como su propio servidor DNS.

Al terminar, el servidor queda operativo como DC, con los roles **AD DS** y **DNS** activos.

## 5. Configuración vulnerable del dominio

Para disponer de objetivos realistas, creé con PowerShell varias cuentas que reproducen las malas prácticas más frecuentes en dominios reales.

### 5.1. Usuario sin pre-autenticación de Kerberos (AS-REP Roasting)

- **Cuenta:** `alopez`.
- **Fallo:** se le desactivó la **pre-autenticación de Kerberos** (`DoesNotRequirePreAuth`).
- **Por qué es atacable:** lo normal es que, para pedir un ticket de Kerberos, antes haya que demostrar que se conoce la contraseña. Si una cuenta no exige esa pre-autenticación, cualquiera puede solicitar su ticket sin credenciales, y la respuesta va cifrada con un derivado de la contraseña del usuario, que luego se intenta romper *offline*.

### 5.2. Cuenta de servicio con SPN (Kerberoasting)

- **Cuenta:** `svc_sql`, con el SPN `MSSQL/sql.Lab.local:1433`.
- **Fallo:** una cuenta de servicio con SPN y una contraseña débil, de las que figuran en cualquier diccionario público.
- **Por qué es atacable:** cualquier usuario autenticado del dominio puede pedir el ticket de servicio (TGS) de una cuenta con SPN. Ese ticket viaja cifrado con un derivado de la contraseña de la cuenta, así que una contraseña floja termina cayendo en un ataque de diccionario.

### 5.3. Usuarios con contraseña débil compartida (password spraying)

- **Cuentas:** `mgarcia`, `jrodriguez` y `cfernandez`.
- **Fallo:** comparten una contraseña débil y predecible, construida con el patrón *estación + año*.
- **Por qué es atacable:** el *password spraying* consiste en probar una sola contraseña muy común contra muchos usuarios, de forma que no se dispara el bloqueo de cuentas. Un patrón como estación + año está entre los primeros que prueba un atacante en una empresa española.

## 6. Reconocimiento y enumeración

Con Kali ya en la misma red que el controlador de dominio, el primer paso es el reconocimiento: averiguar qué expone el objetivo antes de tocarlo.

**Escaneo de puertos y servicios:**

```bash
sudo nmap -Pn -n -sV 192.168.56.10
```

![Escaneo nmap del controlador de dominio: los puertos característicos de Active Directory](img/nmap-dc.jpg)

| Puerto | Servicio | Qué indica |
|---|---|---|
| 53 | DNS | El DC es también el servidor DNS del dominio |
| 88 | Kerberos | Autenticación del dominio |
| 135 | RPC | Endpoint mapper |
| 139 / 445 | NetBIOS / SMB | Recursos compartidos y enumeración |
| 389 / 636 | LDAP / LDAPS | El directorio en sí |
| 464 | kpasswd | Cambio de contraseñas de Kerberos |
| 593 | RPC over HTTP | |
| 3268 / 3269 | Catálogo global (LDAP/LDAPS) | |
| 5985 | WinRM | Acceso remoto, si se consiguen credenciales |

> Un apunte útil: ver juntos los puertos **88 (Kerberos), 389/636 (LDAP), 3268/3269 (catálogo global) y 53 (DNS)** basta para reconocer un controlador de dominio de un vistazo.

**Enumeración por SMB** (con `netexec`) confirma el dominio (`Lab.local`), el sistema (Windows Server 2022) y dos detalles de seguridad que juegan a favor del servidor: la firma SMB es obligatoria (lo que cierra los ataques de *SMB relay*) y SMBv1 está desactivado (sin el protocolo antiguo que explotaba EternalBlue).

Probé también a listar los usuarios con una sesión anónima. El servidor permite conectar, pero no entrega la lista de usuarios, que es justo como debe comportarse un DC bien configurado. Por eso, para las fases siguientes trabajé con una lista de nombres probables; en un encargo real, esos nombres se obtienen por OSINT (correos corporativos, LinkedIn, el formato de usuario de la empresa).

## 7. Incidencias y resolución

El montaje tuvo sus tropiezos. Los dejo documentados porque resolverlos fue, para mí, la parte más instructiva del proyecto.

**Memoria insuficiente en el host.** Con 8 GB de RAM, mantener el DC y Kali encendidos a la vez iba al límite. Lo resolví bajando el servidor a 2 GB y Kali a 3 GB, dejando unos 3 GB para el Windows anfitrión. Un DC en reposo funciona sin problema con 2 GB.

**El servidor arrancaba sin IP válida (169.254.x.x).** El `ipconfig` mostraba una dirección de "configuración automática" (APIPA), la que Windows se asigna cuando no encuentra red. El DC había quedado en una red distinta a la de Kali, así que no se veían. La solución fue asignarle una IP fija por comando, ya que la interfaz gráfica no guardaba el cambio:

```powershell
netsh interface ip set address name="Ethernet" static 192.168.56.10 255.255.255.0
netsh interface ip set dns name="Ethernet" static 127.0.0.1
```

>  La lección de fondo: un controlador de dominio nunca debe depender de DHCP. Necesita IP fija y ha de apuntarse a sí mismo como DNS; de lo contrario, el dominio no funciona bien.

**Nmap abortaba al escanear.** El escaneo moría con un `Assertion 'new_reqs.empty()' failed` en su resolutor DNS, un fallo conocido de la versión 7.991. Se evita con el parámetro **`-n`**, que le indica a nmap que no haga resolución de nombres; de paso, el escaneo va más rápido.

## 8. Resumen ejecutivo

Partiendo de un acceso a la red interna sin ninguna credencial, se obtuvieron credenciales válidas de varios usuarios del dominio encadenando tres ataques clásicos de Active Directory:

| Ataque | Cuenta comprometida | Causa |
|---|---|---|
| AS-REP Roasting | `alopez` | Cuenta sin pre-autenticación de Kerberos |
| Kerberoasting | `svc_sql` | Cuenta de servicio con SPN y contraseña débil |
| Password spraying | `mgarcia`, `jrodriguez`, `cfernandez` | Contraseña débil compartida (estación + año) |

Lo revelador es que ninguno de los tres ataques necesita una vulnerabilidad del sistema: todos se aprovechan de configuraciones y contraseñas débiles. Con esa combinación, un atacante pasa de no tener nada a controlar varias cuentas del dominio en pocos minutos y de forma silenciosa, porque las contraseñas de Kerberos se rompen *offline*, fuera del servidor y sin dejar rastro en él.

## 9. Hallazgos y ataques

Cada ataque se documenta con su técnica, el comando empleado, el resultado y su impacto.

| Nº | Ataque | Cuenta afectada | Resultado | Severidad |
|----|--------|-----------------|-----------|-----------|
| 1 | AS-REP Roasting | `alopez` | ✅ Credenciales obtenidas | 🔴 Alta |
| 2 | Kerberoasting | `svc_sql` | ✅ Credenciales obtenidas | 🔴 Alta |
| 3 | Password spraying | `mgarcia`, `jrodriguez`, `cfernandez` | ✅ 3 cuentas válidas | 🟠 Media |

### 9.1. AS-REP Roasting — `alopez` 🔴 Alta

Este ataque pide el ticket AS-REP de un usuario que no exige pre-autenticación y rompe el hash resultante sin conexión. No hace falta ninguna credencial de partida.

Con una lista de nombres probables, solicité los tickets al controlador:

```bash
impacket-GetNPUsers Lab.local/ -usersfile users.txt -no-pass -dc-ip 192.168.56.10 -outputfile asrep.txt
```

El DC devolvió un hash `$krb5asrep$` para `alopez`, la única cuenta sin pre-autenticación. El resto respondieron con *"doesn't have UF_DONT_REQUIRE_PREAUTH set"*: están protegidas.

![AS-REP Roasting: se obtiene el ticket de alopez sin credenciales, mientras el resto de cuentas aparecen protegidas](img/asrep-hash.jpg)

Luego preparé un diccionario reducido con patrones típicos de empresa española (estación + año) y rompí el hash con John:

```bash
john --wordlist=seasons.txt asrep.txt
```

**Resultado:** la contraseña de `alopez` cayó en segundos. Era, en efecto, un patrón de estación + año.

**Impacto:** desde un acceso anónimo se consiguen credenciales válidas de un usuario del dominio. Eso convierte un punto de entrada sin privilegios en un apoyo real: a partir de aquí ya se puede enumerar el directorio de forma autenticada y lanzar Kerberoasting.

### 9.2. Kerberoasting — `svc_sql` 🔴 Alta

Ya autenticada como un usuario cualquiera del dominio (usé `alopez`), pedí el ticket de servicio (TGS) de las cuentas con SPN para romperlo sin conexión:

```bash
impacket-GetUserSPNs 'Lab.local/alopez:<contraseña>' -dc-ip 192.168.56.10 -request -outputfile kerberoast.txt
```

El servidor entregó el SPN de `svc_sql` y su ticket, un hash `$krb5tgs$`:

![Kerberoasting: la cuenta de servicio svc_sql expone su SPN y su ticket (TGS), listo para romperse offline](img/kerberoast-spn.jpg)

El hash se rompió con John y el diccionario rockyou:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt kerberoast.txt
```

**Resultado:** la contraseña de `svc_sql` se recuperó al instante; figuraba entre las más comunes de los diccionarios públicos.

>  `GetNPUsers` (AS-REP Roasting) y `GetUserSPNs` (Kerberoasting) se parecen mucho en el nombre, pero hacen cosas distintas. Conviene no confundirlas.

**Impacto:** una cuenta de servicio con SPN y contraseña débil es un objetivo prioritario. Suelen tener más privilegios que un usuario corriente, de modo que comprometerlas acerca bastante al control total del dominio.

### 9.3. Password spraying — `mgarcia`, `jrodriguez`, `cfernandez` 🟠 Media

El *password spraying* prueba una sola contraseña común contra todos los usuarios de la lista, al revés que la fuerza bruta, de forma que no se bloquean cuentas. Lancé una contraseña candidata (el típico patrón estación + año) sobre toda la lista de usuarios:

```bash
netexec smb 192.168.56.10 -u users.txt -p '<contraseña-candidata>' --continue-on-success
```

**Resultado:** tres cuentas válidas de una sola pasada: `mgarcia`, `jrodriguez` y `cfernandez`, todas con la misma contraseña débil. El resto de intentos fallaron con `STATUS_LOGON_FAILURE`.

**Impacto:** cuando varios usuarios comparten una contraseña predecible, un único intento controlado basta para hacerse con varias cuentas a la vez, y de forma muy discreta: un solo intento por usuario no activa los bloqueos.

## 10. Recomendaciones y mitigaciones

Las defensas para cada fallo encontrado:

- **AS-REP Roasting:** no desactivar la pre-autenticación de Kerberos salvo necesidad real; si alguna cuenta la requiere, protegerla con una contraseña larga y robusta. Vigilar las peticiones de tickets sin pre-autenticación.
- **Kerberoasting:** emplear cuentas de servicio gestionadas (**gMSA**), con contraseñas largas (más de 25 caracteres) y rotación automática; evitar los SPN en cuentas de usuario normales. Vigilar las peticiones masivas de tickets de servicio.
- **Password spraying:** política de contraseñas robusta, bloqueo de cuentas tras varios intentos, doble factor (**MFA**) donde sea posible y erradicación de patrones predecibles. Conviene revisar también las contraseñas repetidas entre usuarios.

## 11. Conclusiones

Este laboratorio recorre, de punta a punta, cómo un atacante que llega a la red interna sin ninguna credencial puede hacerse con varias cuentas del dominio encadenando tres fallos muy comunes de Active Directory. Ninguno requiere exploits sofisticados: todos se apoyan en malas configuraciones y contraseñas débiles, que es precisamente lo que más abunda en la práctica.

Las lecciones que me llevo:

- La fase de montaje enseña tanto como la de ataque. Pelearme con la red y con la IP fija del DC fue, en el fondo, aprender administración de sistemas.
- Reconocer un DC por sus puertos y entender por qué funciona cada ataque vale más que memorizar comandos.
- La defensa casi siempre se reduce a lo mismo: contraseñas fuertes, cuentas de servicio bien gestionadas y vigilancia de Kerberos.

## 12. Herramientas

- **VirtualBox** — virtualización del laboratorio.
- **Windows Server 2022** — controlador de dominio.
- **Kali Linux** — máquina de ataque.
- **nmap** — reconocimiento de puertos y servicios.
- **netexec** — enumeración de SMB/LDAP y password spraying.
- **impacket** — `GetNPUsers` (AS-REP Roasting) y `GetUserSPNs` (Kerberoasting).
- **John the Ripper** — ruptura de los hashes de Kerberos.
