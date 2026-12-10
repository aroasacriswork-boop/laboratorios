# Homelab de ciberseguridad

Monté este laboratorio para practicar pentesting por mi cuenta mientras preparo la certificación eJPTv2. Quería un sitio donde atacar máquinas sin hacer daño a nadie: un atacante con Kali Linux y una máquina llena de fallos (Metasploitable2), separados por un firewall para que la víctima no tenga acceso ni a internet ni a mi red de casa.

Es la base sobre la que voy montando el resto de proyectos: el pentest en sí, la corrección de las vulnerabilidades y, más adelante, detección de intrusiones.

> **Informe (PDF).** Este README es la documentación técnica. La versión con formato profesional, diagrama de red, verificación del aislamiento y control del documento está aquí: **[Informe-ejecutivo-Homelab.pdf](Informe-ejecutivo-Homelab.pdf)**.

## Cómo está montada la red

```mermaid
graph TD
    Internet((Internet)) --> WAN[pfSense · WAN · NAT]
    WAN --> FW{pfSense<br/>Firewall / Router}
    FW -->|LAN · ATAQUE<br/>10.10.10.0/24| Kali[Kali Linux<br/>Atacante]
    FW -->|OPT1 · VICTIMAS<br/>10.10.20.0/24| Meta[Metasploitable2<br/>Víctima aislada]
```

Lo importante es que la red de víctimas está aislada. Solo se llega a ella desde Kali y pasando por el firewall, y desde dentro no se sale a ningún sitio.

## Las máquinas

| Máquina | Para qué | Sistema |
|---|---|---|
| pfSense | Router y firewall | FreeBSD (pfSense CE 2.9.2) |
| Kali Linux | La atacante | Kali Rolling |
| Metasploitable2 | La víctima, vulnerable a propósito | Ubuntu 8.04 |
| Windows Server (DC) | Controlador de dominio para el laboratorio de Active Directory | Windows Server 2022 |

Todo corre en VirtualBox, sobre mi portátil con Windows (i7-9750H y 8 GB de RAM). Con 8 GB voy algo justa, así que no tengo las cuatro encendidas a la vez.

El equipo Windows Server lo monté como **controlador de dominio** para un proyecto aparte de **Active Directory**, en su propia red solo-anfitrión aislada (separada de la segmentación de pfSense). Lo documento en detalle en [02-active-directory-lab](../02-active-directory-lab).

## Direccionamiento

| Interfaz | Tarjeta en VirtualBox | Red | IP |
|---|---|---|---|
| WAN | Adaptador 1 (NAT) | Salida a internet | por DHCP |
| LAN (ATAQUE) | Adaptador 2 (red interna ATAQUE) | 10.10.10.0/24 | pfSense 10.10.10.1, DHCP .100 a .150 |
| OPT1 (VICTIMAS) | Adaptador 3 (red interna VICTIMAS) | 10.10.20.0/24 | pfSense 10.10.20.1, DHCP .100 a .150 |

Los tres adaptadores de red de pfSense en VirtualBox: uno en NAT para salir a internet y dos en red interna, una por cada zona del laboratorio.

![Los tres adaptadores de red de pfSense en VirtualBox](img/virtualbox-redes.jpg)

## Cómo lo monté

1. Instalé VirtualBox y descargué las imágenes de pfSense, Kali y Metasploitable2.
2. Creé la máquina de pfSense con tres tarjetas de red: una en NAT y dos en red interna (ATAQUE y VICTIMAS).
3. Instalé pfSense y le asigné las interfaces: WAN a em0 (por DHCP), LAN a em1 (10.10.10.1/24) y OPT1 a em2 (10.10.20.1/24), que es la red VICTIMAS.
4. Entré a la configuración web de pfSense desde Kali y cambié lo básico: la contraseña por defecto y la zona horaria.
5. Conecté Kali a la red ATAQUE y Metasploitable2 a la red VICTIMAS.
6. Hice una instantánea de cada máquina (limpio-inicial) para poder volver atrás si rompía algo.

Con todo montado, el panel de pfSense muestra las tres interfaces levantadas con sus IPs: WAN por DHCP, LAN en 10.10.10.1 y OPT1 (VICTIMAS) en 10.10.20.1.

![Dashboard de pfSense con las tres interfaces configuradas](img/pfsense-dashboard.jpg)

## El firewall, y comprobar que de verdad aísla

pfSense deja pasar todo el tráfico en la LAN, pero las interfaces que añades después (las OPT) empiezan bloqueándolo todo. Me aproveché de eso para dejar las víctimas aisladas sin tener que pelearme con reglas raras.

Para no fiarme, lo comprobé con unas pruebas de ping:

| Desde dónde, hacia dónde | Resultado | Por qué |
|---|---|---|
| Kali → pfSense / internet | Pasa | La LAN permite todo |
| Metasploitable → pfSense | Bloqueado | VICTIMAS bloquea por defecto |
| Metasploitable → internet | Bloqueado | La víctima está aislada |
| Kali → Metasploitable | Pasa | Lo inicia la LAN y el firewall recuerda la conexión |

Aquí se ve desde Metasploitable: el ping a pfSense (10.10.20.1) y a internet (8.8.8.8) se quedan en 100% de paquetes perdidos. La víctima no puede salir.

![Pings bloqueados desde Metasploitable](img/pruebas-firewall.jpg)

Resumiendo: yo puedo atacar a la víctima, pero la víctima no puede responderme por su cuenta ni salir a internet. Que era justo lo que buscaba.

## Lo que se me rompió por el camino

Para mí esta ha sido la parte que más me ha enseñado. La dejo apuntada por si a alguien le pasa lo mismo:

- Metasploitable no arrancaba y daba el error `VERR_PATH_NOT_FOUND`. Resultó que había movido de carpeta el archivo del disco (`.vmdk`) y VirtualBox no lo encontraba. Lo localicé, lo dejé en una carpeta fija (`C:\VMs\`) y lo volví a asociar a la máquina.
- En un intento, la máquina arrancaba con un disco vacío de 2 MB. El asistente había creado un disco nuevo en blanco en vez de usar el que ya tenía. Quité el vacío y añadí el `.vmdk` de verdad desde el controlador SATA.
- El instalador de pfSense se me quedaba en bucle, volviendo a empezar cada vez que reiniciaba. Era que el ISO seguía metido en la unidad y arrancaba antes que el disco. Lo expulsé y resuelto.
- Al encender varias máquinas a la vez, alguna se quedaba "Abortada". Es la RAM: con 8 GB no caben todas a tope. Les bajé la memoria y las enciendo por turnos.

## Lo que he aprendido

Sobre todo, cómo se monta y se segmenta una red con un firewall, y por qué separar las máquinas importa tanto. El "bloquea todo por defecto" y el firewall con estado los entendí aquí de verdad, no solo en teoría. También la diferencia entre la configuración de una máquina virtual y su disco, que fue justo lo que me lió con Metasploitable, y a verificar las descargas por su hash antes de fiarme de ellas.

## Aviso

Esto es un laboratorio privado y aislado que uso para aprender. Todo lo que pruebo es contra mis propias máquinas, dentro del laboratorio. Atacar sistemas de otros sin permiso es ilegal.
