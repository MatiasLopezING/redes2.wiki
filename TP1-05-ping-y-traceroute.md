# d) ping y traceroute

> *Realizar test con ping (ICMP) y traceroute para probar que funciona la topología.*

## Qué es ICMP

**ICMP** (*Internet Control Message Protocol*) es el protocolo que usa IP para avisar
problemas y hacer diagnóstico. Va **encapsulado dentro de IP** (protocolo número 1), pero
se considera parte de la capa de red, no de transporte: no tiene puertos ni entrega datos
de usuario.

Los mensajes que importan:

| Tipo | Código | Nombre | Cuándo aparece |
|---|---|---|---|
| **8** | 0 | Echo Request | lo manda `ping` |
| **0** | 0 | Echo Reply | la respuesta |
| **3** | 0 | Destination **Net** Unreachable | ningún router sabe llegar a esa **red** |
| 3 | 1 | Destination **Host** Unreachable | se llegó a la red pero el host no responde |
| 3 | 3 | **Port** Unreachable | llegó al host, pero nadie escucha ese puerto |
| 3 | 4 | Fragmentation needed and DF set | hay que fragmentar pero está prohibido |
| **11** | 0 | **Time Exceeded** in transit | el **TTL llegó a 0** en el camino |
| 11 | 1 | Time Exceeded — reassembly | faltaron fragmentos para reensamblar |

Los que hay que saber de memoria son **8/0, 0/0, 3/0 y 11/0**.

## Cómo funciona ping

Manda un **Echo Request (tipo 8)** y espera un **Echo Reply (tipo 0)**. Si vuelve, el
destino es alcanzable y de paso medís el tiempo de ida y vuelta.

## El TTL: para qué existe

El campo **TTL** (*Time To Live*) de la cabecera IPv4 es un contador que **cada router
decrementa en 1**. Cuando llega a 0, el router descarta el paquete y devuelve un
**ICMP Time Exceeded**.

Existe exactamente por una razón: **para que un paquete atrapado en un bucle no circule
para siempre**. Es el seguro de la red.

> En IPv6 el campo se llama **Hop Limit** y hace lo mismo. El nombre nuevo es más honesto:
> nunca fue un tiempo, siempre fue una cuenta de saltos.

### Leer el TTL para contar saltos

Linux genera los paquetes con **TTL = 64**. Entonces si recibimos una respuesta con
`ttl=59`, sabemos que pasó por `64 − 59 = 5` routers.

Nuestro `ping` de n11 a n33 da **`ttl=59`**, y efectivamente el camino es:

```
n11 → n1 → leaf1 → spine1 → leaf4 → n24 → n33
       1      2        3       4      5
```

Cinco routers. El número de la captura confirma el diseño sin necesidad de explicar nada.

**Un truco que nos sirvió:** si pingeás algo y da `ttl=64` con un tiempo de 0,02 ms,
**te estás pingeando a vos mismo**. Si el tiempo es 0,1–0,2 ms, cruzaste un cable de
verdad. Nos pasó varias veces de pingear nuestra propia interfaz y no entender nada.

## Cómo funciona traceroute

Usa el TTL como herramienta, no como seguro. Está explicado en detalle en
[Traceroute por dentro](TP1-07-Traceroute-por-dentro).

El resultado de n11 a n33:

```
1  16.0.2.1     ← n1 (el gateway)
2  16.0.6.2     ← leaf1
3  16.0.6.34    ← spine1
4  16.0.6.57    ← leaf4
5  16.0.6.29    ← n24
6  16.0.5.130   ← n33
```

Se ve perfecto el spine-leaf: **sube hasta el spine y baja por el otro lado**. Ningún
salto de más.

## El test de bucles

Este es el más importante de los tres y el que menos se le ocurre a la gente.

```bash
ping 1.2.3.4      # una IP que no existe en ninguna parte de la topología
```

| Respuesta | Qué significa |
|---|---|
| **ICMP Net Unreachable (3/0)** | ✅ algún router dijo "no sé llegar" y descartó limpio |
| **ICMP Time Exceeded (11/0)** | ❌ **hay un bucle** — el paquete circuló hasta agotar el TTL |
| **Nada, timeout** | el paquete se perdió en silencio, hay algo filtrando |

Nuestro resultado:

```
From 16.0.6.34 icmp_seq=1 Destination Net Unreachable
```

Dos cosas a la vez: **no hay bucles**, y el que descarta es **`16.0.6.34` = spine1**,
justo el nodo que diseñamos sin ruta por defecto. La decisión de diseño queda demostrada
en la práctica.
