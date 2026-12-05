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

**Misma topología que el TP1.** Los entregables son los puntos 26 (UDP) y 27 (TCP).

| | |
|---|---|
| [UDP vs TCP](TP2-01-UDP-vs-TCP) | qué hace la capa, multiplexación, los cuatro checksums |
| [UDP](TP2-02-UDP) | sin conexión, el fin de archivo inventado, Port Unreachable |
| [La sesión TCP](TP2-03-TCP-la-sesion) | las 4 reglas de SEQ/ACK, handshake, cierre en 3 o 4, estados |
| [Flujo y congestión](TP2-04-Flujo-y-congestion) | `rwnd` vs `cwnd`, ZeroWindow, Slow Start, cómo leer el gráfico |
| [Sockets y netcat](TP2-05-Sockets-y-netcat) | la API, nuestros programas, por qué interoperan |
| [**Pruebas TCP medidas**](TP2-06-Pruebas-TCP-medidas) | el laboratorio: qué dieron los números sobre la topología y qué nos sorprendió |

---

## Los datos del grupo

| | |
|---|---|
| Bloque IPv4 | `16.0.0.0/16` |
| Bloque IPv6 | `1600::/32` |
| Topología | spine-leaf, 35 nodos, en CORE sobre VirtualBox |
| Levantar la red | `sudo bash tp2/configs/levantar.sh` |

Repo: [`Practica/Practica2/EjercicioGrupal`](https://github.com/MatiasLopezING/redes2).
