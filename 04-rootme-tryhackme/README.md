# Writeup — RootMe (TryHackMe)

🇪🇸 Español · [🇬🇧 English](README.en.md)

Después de los laboratorios que montaba yo misma (el [homelab](../00-homelab), [Metasploitable2](../01-pentest-metasploitable2) y [Active Directory](../02-active-directory-lab)) y del [pentest web de DC-1](../03-dc1-vulnhub), quise resolver una sala guiada de **TryHackMe** para seguir practicando la cadena completa de un ataque web: **RootMe**. Es una máquina Linux pensada para principiantes, con el lema "Can you root me?", y recorre exactamente lo que me interesa afianzar de cara a la **eJPTv2**: enumeración web, conseguir una shell aprovechando una subida de archivos mal protegida, y escalar a root.

> **Entorno autorizado.** RootMe es una sala oficial de TryHackMe, pensada para practicar. El ataque se hace sobre la máquina que la propia plataforma despliega, a través de su VPN. Ninguna de estas técnicas debe usarse contra sistemas ajenos.

> **Sobre las flags.** TryHackMe pide no publicar las respuestas de las salas, así que en este writeup explico el método y dónde se encuentra cada flag, pero no incluyo su valor.

> **Nota sobre la IP.** TryHackMe asigna una IP nueva cada vez que despliegas la máquina, así que la que veas en los comandos y capturas será distinta a la tuya. Aquí uso la que me tocó a mí.

> **Informe ejecutivo (PDF).** Este writeup es la versión técnica. El informe ejecutivo, con formato profesional, control del documento, niveles de severidad y mitigaciones, está aquí: **[Informe-ejecutivo-RootMe.pdf](Informe-ejecutivo-RootMe.pdf)**.

---

## Índice

- [1. Resumen](#1-resumen)
- [2. Reconocimiento](#2-reconocimiento)
- [3. Enumeración web](#3-enumeración-web)
- [4. Acceso: subida de archivo con bypass + reverse shell](#4-acceso-subida-de-archivo-con-bypass--reverse-shell)
- [5. Escalada de privilegios: SUID en python](#5-escalada-de-privilegios-suid-en-python)
- [6. Lecciones aprendidas](#6-lecciones-aprendidas)
- [7. Herramientas](#7-herramientas)

---

## 1. Resumen

| Fase | Qué hice | Resultado |
|---|---|---|
| Reconocimiento | nmap + whatweb | Apache sobre Ubuntu, web en el puerto 80 |
| Enumeración web | gobuster | Descubierto `/panel` (formulario de subida) y `/uploads` |
| Acceso | Subida de archivo con bypass de extensión (`.phtml`) + reverse shell PHP | Shell como `www-data` |
| Escalada | Binario `python` con permiso SUID | Shell como `root` |

La máquina cae por una **subida de archivos mal filtrada** (bloquea `.php` pero no `.phtml`) que permite colar una webshell, y una vez dentro, por un **binario con SUID mal puesto** (`python`) que convierte al usuario web en root.

## 2. Reconocimiento

Escaneo de puertos y servicios con nmap:

```bash
nmap -sC -sV <IP>
```

Aparecen dos puertos: **22 (SSH)** y **80 (HTTP)**. El puerto 80 es la vía evidente, así que identifiqué la tecnología de la web con whatweb:

```bash
whatweb http://<IP>
```

Un **Apache 2.4.41 sobre Ubuntu**, con el título "HackIT - Home". Nada que explotar en el servidor en sí, así que toca enumerar la aplicación.

## 3. Enumeración web

Lancé gobuster para descubrir rutas, primero con un diccionario pequeño y luego con uno más completo, probando además extensiones de archivo:

```bash
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -x php,html,txt
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt
```

Lo interesante aparece enseguida: un directorio **`/panel`** y un **`/uploads`**.

![gobuster descubre los directorios /panel y /uploads](img/web-enum-gobuster.png)

El `/panel` resultó ser un **formulario para subir archivos**, y `/uploads` la carpeta donde van a parar. La combinación de "subo un archivo" + "sé dónde se guarda y puedo abrirlo" es la receta clásica para colar una webshell.

## 4. Acceso: subida de archivo con bypass + reverse shell

La idea es subir una **shell en PHP** y abrirla desde `/uploads` para que se ejecute en el servidor. Generé una reverse shell de PHP (la clásica de PentestMonkey) con [revshells.com](https://www.revshells.com), poniendo la IP de mi máquina en la VPN y el puerto 4444, y la guardé como `shell.php`.

El problema: el panel **bloquea los archivos `.php`**. Pero el filtro es flojo y solo mira esa extensión, así que lo esquivé renombrando el archivo a una extensión alternativa que Apache también ejecuta como PHP:

```bash
mv shell.php shell.phtml
```

Subí `shell.phtml` por el panel y la web confirmó que el archivo se había subido correctamente. Antes de abrirla, dejé el listener a la escucha en Kali:

```bash
nc -lvnp 4444
```

Y disparé la shell visitando el archivo subido:

```
http://<IP>/uploads/shell.phtml
```

El listener recibió la conexión: ya estaba dentro como **`www-data`**, el usuario del servidor web.

![Shell recibida como www-data y enumeración de /home](img/shell-www-data.png)

Desde ahí enumeré el sistema y encontré la primera flag (**user.txt**) en el directorio del usuario.

> **Por qué funciona el bypass.** El servidor decide si ejecutar un archivo como PHP por su extensión, y Apache está configurado para tratar también `.phtml` (y otras como `.php5`) como código PHP. Si el filtro de subida solo prohíbe `.php` pero el servidor ejecuta más extensiones, el control se salta con un simple renombrado.

## 5. Escalada de privilegios: SUID en python

Ya como `www-data`, busqué formas de escalar. Lo primero, binarios con el bit **SUID** (se ejecutan con los permisos de su dueño, normalmente root):

```bash
find / -perm -4000 -type f 2>/dev/null
```

Entre los binarios normales apareció uno que no pinta nada con SUID: **`/usr/bin/python`**. Un intérprete con SUID es escalada directa, porque puede ejecutar código arbitrario con los privilegios del dueño.

Siguiendo [GTFOBins](https://gtfobins.github.io/gtfobins/python/#suid), usé python para lanzar una shell como root. Aquí me topé con un detalle importante: mi primer intento se quedó corto.

```bash
# Primer intento: se queda como www-data
/usr/bin/python -c 'import os; os.execl("/bin/sh","sh")'
```

Al lanzar la shell sin más, el sistema **baja los privilegios** otra vez a `www-data` (`/bin/sh` descarta el euid elevado). La forma que sí funciona es **forzar el uid a 0 antes** de abrir la shell:

```bash
/usr/bin/python -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

![Escalada a root abusando del SUID de python con os.setuid(0)](img/privesc-python-suid.png)

Con `os.setuid(0)` la shell abre ya como **root**, y desde ahí leí la última flag (**root.txt**) en `/root`. Sala completada.

## 6. Lecciones aprendidas

Lo que me llevo de esta sala:

- **Bloquear `.php` no es filtrar las subidas.** Si el servidor ejecuta también `.phtml` o `.php5`, prohibir una sola extensión no sirve de nada. Lo que de verdad protege es permitir solo una lista cerrada de tipos, comprobar el contenido real del archivo y dejar lo subido fuera de la raíz web o sin permiso de ejecución.
- **Un SUID de más puede costar la máquina entera.** Un intérprete como `python` con el bit SUID activado es, directamente, regalar root. Por eso conviene revisar cada cierto tiempo qué binarios lo tienen puesto y dejar solo los que de verdad lo necesitan.
- **No me salió a la primera, y me alegro.** Lanzar la shell desde python sin más me devolvía otra vez a `www-data`, porque el sistema descarta los privilegios si antes no fijas el uid. Tener que pararme a entender por qué fallaba, y dar con `os.setuid(0)`, me enseñó bastante más que si el primer comando hubiera funcionado.

## 7. Herramientas

- **nmap** — reconocimiento de puertos y servicios.
- **whatweb** — identificación de la tecnología web.
- **gobuster** — descubrimiento de rutas y directorios.
- **revshells.com** — generación de la reverse shell de PHP.
- **netcat (nc)** — listener para recibir la shell.
- **GTFOBins** — referencia para abusar del binario SUID.

---

**Sala:** [RootMe](https://tryhackme.com/room/rrootme) (TryHackMe) · Dificultad: fácil.
