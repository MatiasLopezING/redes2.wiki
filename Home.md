# Redes de Datos II — el TP explicado

Esta wiki es el TP contado desde cero. No es el informe: el informe dice **qué** hicimos,
acá contamos **por qué** lo hicimos así y qué teoría hay detrás de cada decisión.

La armamos para estudiar nosotros, así que está escrita como si le explicáramos a alguien
que arranca de cero. Si ya sabés el tema, saltá directo a la página que te interese.

## Por dónde empezar

Si nunca tocaste el TP, leé en orden. Si venís a buscar algo puntual, andá directo.

### Fundamentos

| | |
|---|---|
| [Conceptos base](01-Conceptos-base) | capas, hub vs switch vs router, qué es spine-leaf |
| [Direccionamiento y VLSM](02-Direccionamiento-VLSM) | cómo repartimos el bloque `16.0.0.0/16` |

### Los incisos

| | |
|---|---|
| [a) IPv6 y el túnel 6in4](03-IPv6-y-tunel) | por qué siempre `/64`, cómo cruzamos IPv6 sobre IPv4 |
| [b) Ruteo estático](04-Ruteo-estatico) | longest prefix match, la regla anti-bucle, sumarización |
| [d) ping y traceroute](05-ping-y-traceroute) | ICMP, el TTL, cómo detectar un bucle |
| [e) ARP e ICMP](06-ARP-e-ICMP) | capa 2 vs capa 3, por qué la MAC cambia y la IP no |
| [f) Traceroute por dentro](07-Traceroute-por-dentro) | el truco del TTL creciente |
| [h) ICMPv6 y NDP](08-ICMPv6-y-NDP) | lo que reemplaza a ARP en IPv6 |
| [c) NAT](09-NAT) | RFC 1918, NAPT, qué campos se reescriben |
| [g) Fragmentación](10-Fragmentacion) | MTU, los tres campos, y por qué IPv6 lo hace al revés |

### Para el final

| | |
|---|---|
| [Levantar la red en CORE](13-Levantar-la-red-en-CORE) | el procedimiento, y qué guarda y qué no el `.imn` |
| [Los errores que cometimos](11-Errores-y-diagnostico) | cinco fallas reales y cómo las encontramos |
| [Preguntas de coloquio](12-Preguntas-de-coloquio) | lo que pueden preguntar, con la respuesta corta |

## Los datos del grupo

| | |
|---|---|
| Bloque IPv4 | `16.0.0.0/16` |
| Bloque IPv6 | `1600::/32` |
| Topología | figura 6 del enunciado — spine-leaf |
| Simulador | CORE sobre una VM de VirtualBox |

El repo con el informe, las configs y las capturas está en
[`Practica/Practica2/EjercicioGrupal`](https://github.com/MatiasLopezING/redes2).
