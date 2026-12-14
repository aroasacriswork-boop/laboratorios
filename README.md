# 🧪 Laboratorios de ciberseguridad

Aquí documento mi aprendizaje en ciberseguridad: el montaje de mi laboratorio y, poco a poco, los writeups de los retos que voy resolviendo. Me estoy preparando la certificación eJPTv2.

> ⚖️ Todo el contenido se ha hecho en laboratorios propios o en plataformas que lo autorizan. De Hack The Box solo publico máquinas retiradas.

## Contenido

| Carpeta | Contenido |
|---|---|
| [00-homelab](00-homelab) | Montaje de mi laboratorio: pfSense, Kali y Metasploitable2 en una red segmentada (documentación + informe ejecutivo PDF) |
| [01-pentest-metasploitable2](01-pentest-metasploitable2) | Pentest completo de Metasploitable2: 17 hallazgos, explotación y remediación (writeup técnico ES/EN + informe ejecutivo PDF) |
| [04-vulnerability-assessment-metasploitable2](04-vulnerability-assessment-metasploitable2) | Evaluación de vulnerabilidades (VA) de Metasploitable2 con Nmap y NSE: 30 puertos, 19 hallazgos por severidad, distinguiendo lo confirmado por NSE de los candidatos por versión. Sin explotación (writeup técnico ES/EN + informe PDF) |
| [02-active-directory-lab](02-active-directory-lab) | Pentest de un dominio de Active Directory propio: AS-REP Roasting, Kerberoasting y password spraying (writeup técnico ES/EN + informe ejecutivo PDF) |
| [03-dc1-vulnhub](03-dc1-vulnhub) | Pentest web de DC-1 (VulnHub) a ciegas hasta root: Drupalgeddon2, inyección SQL, SUID en find y fuerza bruta SSH (writeup técnico ES/EN + informe ejecutivo PDF) |
| [05-pivoting-lab](05-pivoting-lab) | Pentest con pivoting: comprometer un host puente y, a través de él, atacar una máquina interna aislada que Kali no ve (backdoor de ProFTPD, autoroute + SOCKS, SUID en python), writeup técnico + informe ejecutivo PDF |
| [seguridad-ia](seguridad-ia) | Seguridad de aplicaciones con IA: auditoría de un chatbot LLM siguiendo el OWASP Top 10 for LLM (prompt injection, fuga de datos y mitigación), writeup ES/EN + informe ejecutivo PDF |

Iré añadiendo más secciones (writeups de laboratorios, investigaciones, casos SOC) según las vaya completando.

## Herramientas habituales

Kali Linux · Nmap · Wireshark · Burp Suite · Metasploit · Bash

## Contacto

[LinkedIn](https://www.linkedin.com/in/aroa-solaz-sacristan-15b939410) · [GitHub](https://github.com/aroasacriswork-boop)
