# f) Traceroute por dentro

> *Realizar un traceroute entre los mismos equipos, capturar los mensajes.*

`traceroute` es, para mí, el programa más ingenioso de todo el stack. No **pregunta** el
camino: lo **provoca**.

## El truco

Ningún protocolo le dice a un host cuál es el camino hasta otro. Esa información está
repartida en las tablas de cada router y nadie la publica.

Entonces traceroute hace algo tramposo: **manda paquetes condenados a morir**, y escucha
quién se queja.

1. Manda una sonda con **TTL = 1**
2. El **primer** router lo decrementa a 0, descarta el paquete y devuelve un
   **ICMP Time Exceeded** — que lleva **la IP del router como origen**. Primer salto
   descubierto.
3. Manda otra con **TTL = 2**. Muere en el segundo router. Segundo salto.
4. TTL = 3, 4, 5… hasta llegar al destino

Cada router **se delata solo** al informar el error. Esa es toda la idea.

## Por qué UDP a puertos altos

Esto sorprende: en Linux, `traceroute` **no usa ICMP** para las sondas. Usa **UDP** a
puertos altísimos (33434, 33435, 33436…), uno distinto por sonda.

¿Por qué puertos tan raros? Porque son puertos donde **seguro no hay nadie escuchando**.
Eso es justamente lo que se busca.

## Cómo sabe que llegó

Acá está la segunda mitad del truco.

Mientras la sonda muere en el camino, el router devuelve **ICMP Time Exceeded (tipo 11)**.

Pero cuando el TTL por fin alcanza, la sonda llega **entera** al destino. Ya no muere por
TTL: llega a un puerto UDP cerrado, y el destino responde
**ICMP Port Unreachable (tipo 3, código 3)**.

**Ese cambio de tipo 11 a tipo 3 es la señal de "llegamos, paren".**

| Sonda | Respuesta | Significa |
|---|---|---|
| TTL insuficiente | **ICMP tipo 11** Time Exceeded | un router del camino |
| TTL alcanza | **ICMP tipo 3/3** Port Unreachable | llegamos al destino |

## Linux vs Windows

| | Sonda | Respuesta final del destino |
|---|---|---|
| Linux `traceroute` | **UDP** a puerto alto | ICMP **Port Unreachable** (3/3) |
| Windows `tracert` | **ICMP Echo Request** | ICMP **Echo Reply** (0/0) |

Los dos usan TTL creciente y los dos reciben Time Exceeded en el camino. Lo único que
cambia es la sonda y la respuesta final.

## Lo que vimos en la captura

Con el filtro `udp` aparecen las sondas:

```
1   16.0.2.10 → 16.0.5.130   UDP   51312 → 33434   Len=32
      Time to live: 1                                ← la primera
2   16.0.2.1  → 16.0.2.10    ICMP  Time-to-live exceeded in transit
3   16.0.2.10 → 16.0.5.130   UDP   54854 → 33435
4   16.0.2.1  → 16.0.2.10    ICMP  Time-to-live exceeded
...
8   16.0.6.2  → 16.0.2.10    ICMP  Time-to-live exceeded   ← ya es leaf1
```

Se ve el puerto destino subiendo (33434, 33435, 33436…) y el origen del error cambiando a
medida que las sondas llegan más lejos.

**Un detalle fino que vale mencionar:** el ICMP Time Exceeded sale con **TTL 64 fresco**.
Es un datagrama **nuevo** que genera el router, no el original reenviado. Si no fuera así,
nunca llegaría de vuelta: tendría el TTL agotado.

Y con el filtro `icmp.type == 3`:

```
32   16.0.5.130 → 16.0.2.10   ICMP   Destination unreachable (Port unreachable)
       Time to live: 59
```

El TTL 59 del mensaje de error confirma los 5 routers del camino de vuelta.

## Para qué sirve en la práctica

Más allá del TP: cuando algo no anda, `traceroute` te dice **hasta dónde llega**. Si corta
en el salto 3, el problema está entre el router 3 y el 4. Es la primera herramienta que se
usa para acotar dónde buscar.
