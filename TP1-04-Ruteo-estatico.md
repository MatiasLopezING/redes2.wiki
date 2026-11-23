# b) Ruteo estático

> *Resolver con ruteo estático la topología para IPv4 e IPv6.*

Esta es la parte más larga del TP y la que más nos costó. También la que más se entiende
después.

## Qué hace un router, exactamente

Cuando a un router le llega un paquete, hace tres cosas:

1. Mira la **IP destino**
2. La busca en su **tabla de ruteo**
3. Lo manda por la interfaz que la tabla indica, hacia el **próximo salto** (*next hop*)

Una tabla de ruteo es una lista de filas con esta forma:

| Destino | Máscara | Next hop | Interfaz |
|---|---|---|---|
| 16.0.2.0 | 255.255.255.0 | 16.0.6.1 | eth0 |

Que se lee: *"para llegar a la red `16.0.2.0/24`, mandá el paquete a `16.0.6.1` saliendo
por `eth0`"*.

Cuando el next hop está vacío (o dice `0.0.0.0`), la red está **directamente conectada**:
el router la alcanza sin intermediarios.

## Longest prefix match

¿Qué pasa si la IP destino coincide con **varias** filas de la tabla? Pasa seguido.

**Gana siempre la fila con el prefijo más largo**, es decir, la más específica.

Ejemplo real de nuestra tabla de spine1:

```
16.0.6.32/30  dev eth0                   ← directa
16.0.6.32/29  via 16.0.6.33 dev eth0     ← sumarizada
```

Para `16.0.6.34` las dos coinciden. Gana la `/30` porque es más específica.
Para `16.0.6.38` solo coincide la `/29`, y gana esa.

Esto no es un detalle: es lo que permite tener una ruta general y excepciones puntuales.

## La ruta por defecto

`0.0.0.0/0` es el prefijo de longitud **cero**: coincide con absolutamente todo. Por
longest prefix match, es la que **pierde contra cualquier otra**. Por eso funciona como
"lo que no sé a dónde mandar, mandalo acá".

## El problema de los bucles

Acá está lo que hace difícil una topología redundante como la nuestra.

Supongamos que cada router tiene una default apuntando a "el de arriba", sin más cuidado:

```
leaf1  → "no sé, se lo mando a spine1"
spine1 → "no sé, se lo mando a spine2"      (si tuviera default hacia abajo)
spine2 → "no sé, se lo mando a leaf1"
leaf1  → "no sé, se lo mando a spine1"
         ... y así hasta que el TTL llegue a 0
```

El paquete da vueltas consumiendo ancho de banda hasta morir. Y lo peor: si hay muchos,
tumban la red.

## Nuestra regla de tres

La resolvimos con una disciplina simple, que es lo que contamos en el coloquio:

**1. Las rutas por defecto van siempre hacia arriba.**
PC → gateway → leaf → spine. Nunca al revés.

**2. Hacia abajo van rutas específicas.**
Cada leaf sabe exactamente qué redes cuelgan de cada uno de sus routers. Cada spine sabe
exactamente qué redes hay detrás de cada leaf.

**3. Los spines no tienen ruta por defecto.**

La tercera es la clave. Como el tráfico "hacia lo desconocido" siempre sube, si el spine
tampoco supiera qué hacer y tuviera una default, la mandaría hacia abajo de nuevo y se
armaría el bucle. **Al no tener default, el spine simplemente descarta el paquete** y
devuelve un `ICMP Net Unreachable`.

Es mejor que el paquete muera limpio en el spine a que rebote. Y como nuestra red no tiene
salida a Internet, no perdemos nada.

> **Esto se puede demostrar**, no solo afirmar: un `ping` a una IP inexistente devuelve
> **Net Unreachable desde el spine**, y no **Time Exceeded**. Si diera Time Exceeded,
> habría bucle. Es la figura D.3 del informe.

## Cómo quedaron las tablas

**Un router de LAN (n1)** — tres filas, nada más:

```
16.0.2.0/24  dev eth1     ← su propia LAN, directa
16.0.6.0/30  dev eth0     ← su enlace al leaf, directo
default via 16.0.6.2      ← todo lo demás, hacia arriba
```

**Un leaf (leaf1)** — rutas específicas hacia sus dos routers, default hacia spine1:

```
16.0.2.0/24    via 16.0.6.1    ← Net1-A, por n1
16.0.3.0/24    via 16.0.6.5    ← Net1-B, por n2
16.0.5.160/28  via 16.0.6.38   ← Net6, por spine2
default        via 16.0.6.34   ← resto, por spine1
+ las 4 redes punto a punto directas
```

**Un spine (spine1)** — una ruta por cada LAN de la topología, y **ninguna default**:

```
16.0.0.0/23    dev eth1        ← Net5, su propia LAN
16.0.2.0/24    via 16.0.6.33   ← por leaf1
16.0.3.0/24    via 16.0.6.33
16.0.4.0/25    via 16.0.6.41   ← por leaf2
...
```

## Sumarización: las rutas /29

Esto salió de un error (está contado en [Errores y diagnóstico](TP1-11-Errores-y-diagnostico))
y terminó siendo una de las cosas mejores del TP.

Los spines necesitaban saber llegar no solo a las LAN, sino también a las **redes de
tránsito** (los `/30` entre routers). Eso son 16 rutas más por spine.

Pero los dos enlaces de cada leaf nos habían quedado **contiguos y alineados**:

```
16.0.6.0/30   →  leaf1 ↔ n1    (.0  – .3)
16.0.6.4/30   →  leaf1 ↔ n2    (.4  – .7)
                 ────────────────────────
16.0.6.0/29   →  los dos juntos (.0 – .7)
```

Dos `/30` contiguos y alineados entran exactamente en un `/29`. Entonces en vez de
16 rutas pusimos **8**.

**Eso es sumarización** (o agregación de rutas): reemplazar varias rutas específicas por
una sola más general. Tablas más chicas, búsquedas más rápidas.

> **Requisito para sumarizar:** los bloques tienen que ser **consecutivos** y el bloque
> resultante tiene que quedar **alineado** a su propio tamaño. Si falta uno del medio o no
> alinea, no se puede.

## El ruteo IPv6

Con el túnel, el ruteo IPv6 se reduce a casi nada:

```
spine1: 1600:0:0:6::/64 dev tun6    ← Net6 se alcanza por el túnel
spine2: 1600:0:0:5::/64 dev tun6    ← Net5 se alcanza por el túnel
```

Y las PCs con una sola default hacia el spine de su LAN. Esa simplicidad **es** el argumento
a favor del túnel.
