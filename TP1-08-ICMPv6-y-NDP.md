# h) ICMPv6 y NDP

> *Probar conectividad en las redes con IPv6 (por separado), capturar tráfico y analizar
> ICMPv6.*

## ICMPv6 hace mucho más que ICMP

En IPv4, ICMP solo sirve para diagnóstico: ping y mensajes de error. En IPv6, **ICMPv6 es
parte esencial del funcionamiento de la red**. Sin él, IPv6 no arranca.

| Tipo | Mensaje | Para qué |
|---|---|---|
| 1 | Destination Unreachable | errores |
| **2** | **Packet Too Big** | avisar que hay que achicar el paquete |
| 3 | Time Exceeded | el Hop Limit llegó a 0 |
| 4 | Parameter Problem | cabecera mal formada |
| **128** | **Echo Request** | `ping6` |
| **129** | **Echo Reply** | |
| 133 | Router Solicitation | "¿hay algún router?" |
| 134 | Router Advertisement | el router se anuncia (SLAAC) |
| **135** | **Neighbor Solicitation** | reemplaza al ARP Request |
| **136** | **Neighbor Advertisement** | reemplaza al ARP Reply |
| 137 | Redirect | "hay un camino mejor" |

Los que hay que saber: **128/129** (echo) y **135/136** (NDP).

> Fijate que **128 y 129 no son 8 y 0**. Es la confusión más común.

## NDP: lo que reemplaza a ARP

**NDP** (*Neighbor Discovery Protocol*) hace lo que hacía ARP, pero con dos diferencias de
fondo.

### 1. Está adentro de ICMPv6

ARP era un protocolo aparte, que viajaba directo sobre Ethernet con su propio EtherType
(`0x0806`). NDP va **adentro de ICMPv6**, que a su vez va adentro de IPv6.

Esto lo hace más prolijo: NDP hereda todo lo de IPv6, incluida la posibilidad de
autenticarse con IPsec.

### 2. Usa multicast, no broadcast

**En IPv6 no existe el broadcast.** Lo reemplazó el multicast, que es más fino: en lugar de
molestar a todos, se le habla solo a un grupo.

Para resolver direcciones se usa la **dirección multicast de nodo solicitado**
(*solicited-node*), que se construye así:

```
ff02::1:ff  +  los últimos 24 bits de la IPv6 buscada
```

Para `1600:0:0:5::1` (últimos 24 bits = `00:00:01`):

```
ff02::1:ff00:1
```

Y a nivel Ethernet, esa multicast se mapea a:

```
33:33:ff  +  los últimos 3 bytes
```

**La ventaja:** el ARP Request interrumpe a **todas** las máquinas del segmento; el
Neighbor Solicitation solo despierta a las que comparten esos últimos 24 bits, que
normalmente es **una sola**. Las demás ni se enteran.

## El Hop Limit 255

Todo mensaje NDP se manda con **Hop Limit = 255**, el máximo posible. Y el que lo recibe
**descarta cualquier NDP cuyo Hop Limit no sea exactamente 255**.

¿Por qué? Porque el Hop Limit **solo puede bajar**. Si llega con 255, es imposible que
haya atravesado un router: tiene que haber sido generado en el mismo enlace.

Es una defensa elegante contra alguien que quiera inyectar NDP falso desde afuera. No hace
falta criptografía: alcanza con un número.

## Las direcciones link-local

Toda interfaz IPv6 tiene, además de sus direcciones globales, una **link-local**
`fe80::/10`, que el kernel genera sola al levantar la interfaz.

Esa dirección **solo vale dentro del enlace**: ningún router la rutea. Y es la que usa NDP
para funcionar.

**Sin link-local, IPv6 no anda.** Lo sufrimos: nuestro script borraba la `fe80::` sin
querer, y el resultado era que **IPv4 funcionaba perfecto e IPv6 estaba completamente
muerto sobre el mismo cable**. Está contado en
[Errores y diagnóstico](TP1-11-Errores-y-diagnostico).

## ARP vs NDP, lado a lado

| | ARP (IPv4) | NDP (IPv6) |
|---|---|---|
| Dónde vive | protocolo aparte, EtherType `0x0806` | **dentro de ICMPv6** |
| Mensajes | Request / Reply | **NS (135) / NA (136)** |
| Destino de la consulta | **broadcast** `ff:ff:ff:ff:ff:ff` | **multicast** `ff02::1:ffXX:XXXX` |
| MAC destino | broadcast | `33:33:ff:` + 3 bytes |
| A quién molesta | a **todos** | **solo al destinatario** |
| Protección | ninguna | **Hop Limit = 255** |
| Caché | tabla ARP | tabla de vecinos (*neighbor cache*) |

## Lo que nos pasó en el simulador

No pudimos capturar el intercambio NS/NA entre las PCs, y la razón resultó interesante.

Los "switches" de CORE son **bridges de Linux**, y el bridge estaba descartando el
multicast IPv6. Lo comprobamos con `tcpdump` en los dos extremos a la vez:

```
en n34:    IP6 1600:0:0:5::10 > ff02::1:ff00:1: neighbor solicitation, who has 1600:0:0:5::1
en spine1: 0 packets captured
```

El Neighbor Solicitation **salía** del host y **no llegaba** al router.

Y eso explica con precisión por qué IPv4 andaba e IPv6 no sobre el mismo enlace:
**ARP usa broadcast, que el bridge siempre inunda; NDP usa multicast, que queda sujeto a
filtrado.**

Lo resolvimos cargando los vecinos a mano:

```bash
ip -6 neigh replace 1600:0:0:5::1 lladdr 00:00:00:aa:00:0a dev eth0
```

Una vez que cada lado conoce la MAC del otro, los paquetes van en unicast y el bridge los
reenvía sin problema.

> Es una limitación del emulador, no del diseño. Pero el diagnóstico vale más que la
> captura que no pudimos sacar: muestra exactamente dónde está la diferencia conceptual
> entre ARP y NDP.
