# Redes de Datos II — los TP explicados

Esta wiki es la teoría detrás de los dos trabajos prácticos. **No es el informe**:
el informe dice *qué* hicimos, acá contamos *por qué* lo hicimos así y qué hay
detrás de cada decisión.

Está escrita para estudiar, como si le explicáramos a alguien que arranca de cero.

| | Tema | Carpeta en el repo |
|---|---|---|
| **TP1** | **Capa de Red** — direccionamiento, ruteo, IPv6, NAT | `tp2/` *(Práctica 2)* |
| **TP2** | **Capa de Transporte** — UDP, TCP, flujo y congestión | `tp3/` *(Práctica 3)* |

---

## TP1 · Capa de Red

Topología spine-leaf en CORE, bloque IPv4 `16.0.0.0/16` y bloque IPv6 `1600::/32`.

**Fundamentos**

| | |
|---|---|
| [Conceptos base](TP1-01-Conceptos-base) | capas, hub vs switch vs router, qué es spine-leaf |
| [Direccionamiento y VLSM](TP1-02-Direccionamiento-VLSM) | cómo repartimos el bloque |

**Los incisos**

| | |
|---|---|
| [a) IPv6 y el túnel 6in4](TP1-03-IPv6-y-tunel) | por qué siempre `/64`, cómo cruzamos IPv6 sobre IPv4 |
| [b) Ruteo estático](TP1-04-Ruteo-estatico) | longest prefix match, la regla anti-bucle, sumarización |
| [c) NAT](TP1-09-NAT) | RFC 1918, NAPT, qué campos se reescriben |
| [d) ping y traceroute](TP1-05-ping-y-traceroute) | ICMP, el TTL, cómo detectar un bucle |
| [e) ARP e ICMP](TP1-06-ARP-e-ICMP) | capa 2 vs capa 3, por qué la MAC cambia y la IP no |
| [f) Traceroute por dentro](TP1-07-Traceroute-por-dentro) | el truco del TTL creciente |
| [g) Fragmentación](TP1-10-Fragmentacion) | MTU, los tres campos, y por qué IPv6 lo hace al revés |
| [h) ICMPv6 y NDP](TP1-08-ICMPv6-y-NDP) | lo que reemplaza a ARP en IPv6 |

**Cierre**

| | |
|---|---|
| [Levantar la red en CORE](TP1-13-Levantar-la-red-en-CORE) | el procedimiento, y qué guarda y qué no el `.imn` |
| [Los errores que cometimos](TP1-11-Errores-y-diagnostico) | cinco fallas reales y cómo las encontramos |
| [Preguntas de coloquio](TP1-12-Preguntas-de-coloquio) | lo que pueden preguntar, con la respuesta corta |

---

## TP2 · Capa de Transporte

**Misma topología que el TP1.** Los entregables son los puntos **26 (UDP)** y
**27 (TCP)**. Una página por inciso, con el enunciado arriba.

**Fundamentos**

| | |
|---|---|
| [Conceptos base](TP2-01-Conceptos-base) | qué hace la capa, multiplexación, los cuatro checksums |
| [Sockets y netcat](TP2-02-Sockets-y-netcat) | la API, nuestros cuatro programas, las herramientas |

**Punto 26 — UDP**

| | |
|---|---|
| [26.a) Programas UDP](TP2-03-26a-Programas-UDP) | el fin de archivo que hay que inventar, y cómo defenderlo |
| [26.b) netcat](TP2-04-26b-netcat-UDP) | interoperan los datos, **no** el fin de archivo |
| [26.c) Sin servidor, estados y pérdida](TP2-05-26c-Sin-servidor-estados-y-perdida) | ICMP Port Unreachable, `UNCONN`, y 30 % de pérdida |
| [26.d) El datagrama](TP2-06-26d-Datagrama-UDP) | los 8 bytes, y la cuenta 24 → 32 → 52 → 66 |

**Punto 27 — TCP**

| | |
|---|---|
| [27.a) Programas TCP y la sesión](TP2-07-27a-Programas-TCP) | las 4 reglas de SEQ/ACK, handshake, el cierre con números reales |
| [27.b) netcat](TP2-08-27b-netcat-TCP) | acá sí termina solo: el FIN es parte del protocolo |
| [27.c) `inetd`](TP2-09-27c-inetd) | super servidor, `nowait` vs `wait`, las trampas de CORE |
| [27.d) discard y echo](TP2-10-27d-discard-y-echo) | 8 vs 10 segmentos, flags y opciones del encabezado |
| [27.e) Los estados](TP2-11-27e-Estados-TCP) | SYN_SENT, FIN_WAIT_2, TIME_WAIT y el 2MSL medido |
| [27.f) Puerto cerrado](TP2-12-27f-Puerto-cerrado) | el `RST, ACK`, y por qué UDP necesita ICMP |
| [27.g) Control de flujo](TP2-13-27g-Control-de-flujo) | `rwnd`, ZeroWindow, y por qué no hay que medir con `time` |
| [27.h) Control de congestión](TP2-14-27h-Control-de-congestion) | `cwnd`, Fast Retransmit vs RTO, y el contraste con UDP |

**Cierre**

| | |
|---|---|
| [Los errores que cometimos](TP2-15-Errores-y-trampas) | cinco fallas reales y las trampas de Wireshark |
| [Preguntas de coloquio](TP2-16-Preguntas-de-coloquio) | lo que pueden preguntar, con la respuesta corta |

---

## Los datos del grupo

| | |
|---|---|
| Bloque IPv4 | `16.0.0.0/16` |
| Bloque IPv6 | `1600::/32` |
| Topología | spine-leaf, 35 nodos, en CORE sobre VirtualBox |
| Levantar la red | `sudo bash tp2/configs/levantar.sh` |

Repo: [`Practica/Practica2/EjercicioGrupal`](https://github.com/MatiasLopezING/redes2).
