# a) IPv6 y el túnel 6in4

> *Configurar la red Net5 y Net6 con IPv6 con el bloque asignado y configurar para que
> exista conectividad IPv6 entre ambas.*

## Por qué existe IPv6

IPv4 tiene 32 bits: `2^32 ≈ 4.300 millones` de direcciones. Se agotaron. IPv6 tiene
**128 bits**: `2^128`, un número con 39 cifras.

Pero IPv6 no es solo "más direcciones". Cambió varias cosas de fondo:

| | IPv4 | IPv6 |
|---|---|---|
| Tamaño de cabecera | 20–60 bytes, variable | **40 bytes, fija** |
| Checksum de cabecera | sí | **no** (lo hacen las capas de arriba) |
| Fragmentación por routers | sí | **no**, solo el origen |
| Broadcast | sí | **no existe** — se reemplaza por multicast |
| Opciones | dentro de la cabecera | **cabeceras de extensión** encadenadas |

El checksum lo sacaron porque en cada salto había que recalcularlo (el TTL cambia), y eso
costaba tiempo en los routers. Con la cabecera fija de 40 bytes el procesamiento es mucho
más rápido.

## Por qué siempre /64

Esto choca con todo lo que aprendimos de VLSM: en IPv6 **no se ajusta la máscara a la
cantidad de hosts**.

La convención es que los **primeros 64 bits son la red** y los **últimos 64 son el
Interface ID** del host. Una LAN con 3 máquinas y una con 5000 llevan las dos un `/64`.

```
1600:0000:0000:0005 : 0000:0000:0000:0001
└───── prefijo /64 ──┘ └── Interface ID ──┘
```

¿No es un desperdicio brutal? Sí, y no importa: con 128 bits sobra espacio. Y es necesario
porque **SLAAC** (la autoconfiguración) genera el Interface ID a partir de la MAC, que
tiene 48 bits — necesita los 64 completos.

Otra diferencia: **no hay dirección de red ni de broadcast reservadas**. Todas las
direcciones del `/64` son asignables.

De nuestro bloque `1600::/32` sacamos:

```
1600:0:0:5::/64      →  LAN Net5
1600:0:0:6::/64      →  LAN Net6
1600:0:0:ffff::/64   →  el túnel entre los spines
```

## El problema que teníamos

Net5 cuelga de spine1, Net6 de spine2. Entre medio están los leafs, y **los leafs solo
hablan IPv4**. ¿Cómo hace un paquete IPv6 para cruzar una red que no entiende IPv6?

Este es *el* problema de la transición a IPv6, y hay tres familias de soluciones:

**1. Doble pila (dual stack).** Cada equipo habla los dos protocolos. Es lo más prolijo,
pero hay que configurar IPv6 en **todos** los nodos del camino.

**2. Túnel.** Se mete el paquete IPv6 adentro de uno IPv4. Los equipos del medio ven un
paquete IPv4 normal y no se enteran de nada.

**3. Traducción (NAT64).** Se convierte el paquete de un protocolo al otro. Es lo más
invasivo y rompe cosas.

## Por qué elegimos el túnel

Fuimos por **6in4** (RFC 4213) y la justificación es concreta:

- Con **doble pila** teníamos que configurar IPv6 en los 2 spines **y** en los leafs del
  camino: direcciones, rutas, forwarding y reglas de filtrado en 4 nodos como mínimo.
- Con **túnel** tocamos **solo 2 nodos**, los dos spines. Los leafs siguen siendo routers
  IPv4 comunes y no se enteran de que transportan IPv6.

Además es uno de los mecanismos de transición que pide la teoría, así que mata dos pájaros.

## Cómo funciona por dentro

La idea es simple: **se agrega una cabecera IPv4 adelante del paquete IPv6**.

```
[ Cabecera IPv4 ][ Cabecera IPv6 ][ ICMPv6 / TCP / lo que sea ]
  Protocol = 41
```

El campo **`Protocol` de la cabecera IPv4 vale 41**, que es el número que IANA le asignó a
"IPv6 encapsulado". Cuando spine2 recibe un paquete IPv4 con protocolo 41, sabe que tiene
que sacarle la cabecera externa y procesar lo de adentro como IPv6.

Los comandos:

```bash
# en spine1
ip tunnel add tun6 mode sit remote 16.0.6.38 local 16.0.6.34 ttl 64
ip link set tun6 up
ip -6 addr add 1600:0:0:ffff::1/64 dev tun6
ip -6 route add 1600:0:0:6::/64 dev tun6
```

- `mode sit` es el nombre que le da Linux a 6in4 (*Simple Internet Transition*)
- `remote` y `local` son las **IPv4** de los extremos del túnel
- después el túnel se trata como una interfaz más, con su IPv6 y sus rutas

## Dos consecuencias que hay que saber explicar

### La MTU baja a 1480

El Ethernet típico lleva 1500 bytes. Si le metemos 20 bytes de cabecera IPv4 adelante,
para el IPv6 quedan **1480**. Por eso la interfaz `tun6` aparece con `mtu 1480`.

Esos 20 bytes son el **costo del túnel**, y se ven en los números de la captura:
`Total Length` IPv4 = 124 = `20 (IPv4) + 40 (IPv6) + 64 (ICMPv6 y datos)`.

### El Hop Limit no se decrementa

En nuestras capturas el `ping6` entre los spines da **hop limit 64**, sin bajar — aunque
el paquete atravesó leaf1, que es un router de verdad.

**Para IPv6, leaf1 no existe.** Lo que leaf1 ve y rutea es un paquete IPv4; el contenido
IPv6 ni lo mira. Desde el punto de vista de IPv6, el túnel entero es **un solo salto**.

Esa es la definición operativa de qué es un túnel, y es lo mejor que se puede decir si
preguntan en el coloquio.
