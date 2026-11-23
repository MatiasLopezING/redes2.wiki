# Conceptos base

Antes de meternos con el TP, cuatro cosas que conviene tener claras. Si las salteás, el
resto no se entiende.

## Las capas que nos importan

Trabajamos con tres niveles, y cada uno tiene su propio "nombre" para las máquinas:

| Capa | Direcciona con | Alcance | Equipo |
|---|---|---|---|
| **1 — Física** | nada | un cable | hub |
| **2 — Enlace** | **MAC** (`00:00:00:aa:00:0b`) | un segmento | switch |
| **3 — Red** | **IP** (`16.0.2.10`) | toda la internet | router |

La idea clave, y la que más cuesta: **la dirección IP identifica al destino final, la MAC
identifica solo al próximo equipo del camino.** Cuando mandamos un paquete de un extremo al
otro de la topología, la IP destino nunca cambia, pero la MAC destino se reescribe en cada
salto. Esto lo vemos en vivo en [ARP e ICMP](TP1-06-ARP-e-ICMP).

## Hub, switch y router

Los tres "conectan equipos", pero hacen cosas distintas:

**Hub (capa 1).** Repite eléctricamente todo lo que le entra por todos los demás puertos.
No entiende nada: ni MAC ni IP. Si dos equipos hablan al mismo tiempo, **chocan**.

**Switch (capa 2).** Aprende qué MAC está en qué puerto y manda cada trama solo al puerto
que corresponde. Cada puerto es su propio dominio de colisión. Pero el **broadcast**
(`ff:ff:ff:ff:ff:ff`) lo sigue inundando por todos lados.

**Router (capa 3).** Mira la IP destino, consulta su tabla de ruteo y decide por qué
interfaz sale. **No deja pasar el broadcast.**

### Dominios de colisión y de broadcast

Esto cae en todos los parciales:

| | Lo corta... |
|---|---|
| **Dominio de colisión** | el **switch** (cada puerto es uno) y el router |
| **Dominio de broadcast** | **solo el router** |

Un hub con 8 PCs = **1 dominio de colisión, 1 de broadcast**.
Un switch con 8 PCs = **8 dominios de colisión, 1 de broadcast**.
Un router con 2 interfaces = **2 dominios de broadcast**.

Para contar dominios de broadcast en un diagrama: contá cada LAN colgada de un
switch o hub, **más** cada enlace entre routers (cada punto a punto es uno propio).

## Qué es spine-leaf

Nuestra topología (figura 6) es una arquitectura de dos niveles:

```
          [spine1]        [spine2]
          /  |  \  \     /  /  |  \
     [leaf1][leaf2][leaf3][leaf4]
      /  \    /  \   /  \   /  \
    routers de borde, y debajo las LAN
```

- Cada **leaf** se conecta a **todos** los spines
- Los leafs **no** se conectan entre sí, ni los spines entre sí
- Todo el tráfico entre dos LAN distintas sube a un spine y vuelve a bajar

**¿Por qué así?** Porque garantiza que la distancia entre dos puntos cualesquiera sea
siempre la misma (sube y baja, nunca más), y porque si se cae un spine la red sigue
funcionando por el otro. Es lo que se usa hoy en los datacenters.

La contra, y acá está lo que nos complicó: **la redundancia habilita bucles de ruteo** si
no configuramos con cuidado. Lo resolvemos en [Ruteo estático](TP1-04-Ruteo-estatico).

## El inventario de nuestra topología

| Tipo | Nodos | Qué hace |
|---|---|---|
| Spines | n5, n6 | el centro, ven toda la red |
| Leafs | n7 – n10 | conectan los spines con los routers de borde |
| Routers de LAN | n1, n2, n17, n18, n21, n22, n23, n24 | dan acceso a cada LAN |
| Hubs | n3, n4, n19, n20, n25 – n28 | capa 1, sin IP |
| Switches | n15, n16 | capa 2, sin IP — conectan Net5 y Net6 |
| PCs | n11 – n14, n29 – n35 | las puntas |

Un detalle que usamos después: como varias LAN cuelgan de un **hub**, podemos capturar el
tráfico desde cualquier PC del segmento y vemos **todo** lo que pasa, porque el hub repite
a todos. Con un switch no podríamos.
