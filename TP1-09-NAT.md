# c) NAT

> *Asignar a n33 una IP según RFC-1918 y configurar NAT para que pueda alcanzar al resto
> de los equipos.*

## Las direcciones privadas

La **RFC 1918** reserva tres rangos que **no se rutean en Internet**:

```
10.0.0.0    – 10.255.255.255      10.0.0.0/8       (1 red grande)
172.16.0.0  – 172.31.255.255      172.16.0.0/12    (16 redes)
192.168.0.0 – 192.168.255.255     192.168.0.0/16   (256 redes)
```

Cualquiera puede usarlas en su red interna, y las usa todo el mundo a la vez. Son las que
tenés en tu casa (`192.168.0.x` o `192.168.1.x`).

El precio es que **ningún router de Internet las acepta**: si mandás un paquete con origen
`192.168.0.10` hacia afuera, la respuesta no tiene cómo volver. Nadie sabe a qué
`192.168.0.10` de los millones que existen devolvérsela.

## Para qué sirve NAT

**NAT** (*Network Address Translation*, RFC 3022) resuelve eso: un router en el borde
**reescribe la dirección de origen** de los paquetes que salen, poniendo la suya, que sí es
ruteable. Y cuando vuelve la respuesta, deshace el cambio.

Nació para frenar el agotamiento de IPv4 y hoy está en todos lados. **IPv6 no lo necesita**:
hay direcciones de sobra y cada equipo puede tener la suya.

## NAT vs NAPT

| | Traduce | |
|---|---|---|
| **NAT** básico | IP ↔ IP, uno a uno | necesitás tantas públicas como privadas |
| **NAPT** (*overload*) | IP **y puerto** | **muchas privadas, una sola pública** |

NAPT es el que se usa siempre, y es el que nosotros configuramos. Al traducir también el
puerto, el router puede distinguir a quién devolverle cada respuesta aunque todos compartan
la misma IP pública.

En Linux, NAPT se llama **MASQUERADE**:

```bash
iptables -t nat -A POSTROUTING -s 192.168.0.0/24 -o eth1 -j MASQUERADE
```

Que se lee: *"todo lo que venga de `192.168.0.0/24` y salga por `eth1`, enmascaralo"*.

> Usamos `MASQUERADE` y no `SNAT --to 16.0.6.29` porque MASQUERADE toma automáticamente la
> dirección que tenga la interfaz de salida. Si esa IP cambia, la regla sigue andando.

## Qué campos se reescriben

Esta es la pregunta de parcial:

| Campo | ¿Cambia? |
|---|---|
| **IP de origen** | ✅ sí — es el punto |
| **Puerto de origen** (o ICMP `id`) | ✅ sí, en NAPT |
| **Checksum de la cabecera IP** | ✅ hay que recalcularlo |
| **Checksum de TCP/UDP** | ✅ también |
| IP de destino | ❌ no |
| Datos | ❌ no |

**¿Por qué cambia el checksum de TCP/UDP si la traducción es de capa 3?** Porque el checksum
de TCP y UDP se calcula sobre un **pseudo-header** que incluye las direcciones IP. Si cambia
la IP, cambia el checksum. Es el ejemplo clásico de que las capas no están tan separadas
como parece.

## Qué rompe NAT

Vale tenerlo a mano porque se pregunta:

- **Conexiones entrantes.** Desde afuera no se puede iniciar una conexión hacia adentro
  sin configurar *port forwarding*: el router no sabe a quién dársela.
- **Protocolos que llevan IP en el payload.** FTP activo, SIP, H.323 mandan direcciones
  adentro de los datos. NAT reescribe la cabecera pero no mira adentro, así que hay que
  usar módulos especiales (*ALG*).
- **IPsec en modo AH.** Autentica la cabecera IP entera, así que cualquier traducción la
  invalida.
- **Trazabilidad.** Desde afuera no se distingue qué host interno originó el tráfico.

## La tabla de traducción

El router no puede traducir y olvidarse: tiene que poder **deshacer** la traducción cuando
vuelva la respuesta. Para eso guarda una tabla (`conntrack` en Linux):

```
icmp  src=192.168.0.10 dst=16.0.2.10 id=74      ← como entró
      src=16.0.2.10 dst=16.0.6.29   id=74      ← cómo volver
```

Las dos líneas son los dos sentidos de la misma conexión.

> **Un detalle que confunde:** el contador de la regla MASQUERADE cuenta **conexiones, no
> paquetes**. La tabla `nat` se consulta solo para el **primer** paquete de cada flujo; los
> siguientes se traducen directamente con la entrada ya creada en `conntrack`. Por eso un
> `ping -c 60`, que es un único flujo ICMP, incrementa el contador en **1**.

## Lo que capturamos

Pusimos un Wireshark de cada lado de n24 y comparamos el mismo ping:

| | Lado privado (n24↔n28) | Lado público (n24↔leaf4) |
|---|---|---|
| **Source** | `192.168.0.10` | **`16.0.6.29`** |
| Destination | `16.0.2.10` | `16.0.2.10` |
| ICMP `id` | `0x004a` | **`0x004a`** |
| `seq` | 1/256 | **1/256** |
| TTL | 64 | **63** |

**El `id` y el `seq` idénticos son la prueba** de que es el mismo paquete con la dirección
reescrita. Y el **TTL que baja de 64 a 63** confirma que n24 lo ruteó, no solo lo copió.

## Un detalle que conecta con el inciso b)

Que el ping vuelva **depende de las rutas `/29` de tránsito** que agregamos a los spines.

El paquete sale de n24 con origen `16.0.6.29`, que es una dirección de **enlace punto a
punto**. Si los spines no conocieran esas redes, la respuesta de n11 moriría en el camino y
el NAT no funcionaría.

Es exactamente el bug que diagnosticamos en el ruteo. Los incisos se encadenan.
