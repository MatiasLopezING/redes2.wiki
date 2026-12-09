# La capa de transporte: qué hace y por qué hay dos

La capa de red (IP) te deja un paquete **en una máquina**. La de transporte lo
deja **en un proceso** de esa máquina, y decide con qué garantías.

## Las funciones, y quién implementa cada una

| Función | UDP | TCP |
|---|---|---|
| **Multiplexación / demultiplexación** por puerto | ✅ | ✅ |
| Detección de errores (checksum) | ✅ (opcional en IPv4) | ✅ |
| Orientado a conexión | ❌ | ✅ |
| Entrega **confiable** (retransmite) | ❌ | ✅ |
| Entrega **ordenada** | ❌ | ✅ |
| **Control de flujo** (cuida al receptor) | ❌ | ✅ |
| **Control de congestión** (cuida a la red) | ❌ | ✅ |

> **UDP es IP + puertos + un checksum.** Nada más. Todo lo que agrega TCP se
> paga en estado, memoria y retardo; por eso UDP sigue existiendo.

**Otros protocolos de transporte:** `SCTP` (telefonía, multi-streaming),
`DCCP`, y sobre todo **QUIC**, que implementa confiabilidad y control de
congestión **en espacio de usuario sobre UDP** — es lo que usa HTTP/3.
TCP y UDP viven en el **kernel**; QUIC vive en la aplicación (en la librería
del navegador), lo que le permite evolucionar sin esperar al sistema operativo.

## Qué asumen de la capa de red

**Los dos asumen lo mismo: nada.** IP es un servicio *best effort*: puede
perder paquetes, duplicarlos, entregarlos desordenados o corruptos.

- **UDP acepta ese modelo tal cual** y se lo pasa a la aplicación.
- **TCP construye confiabilidad encima** con números de secuencia, ACK,
  timers y retransmisiones.

## Cómo los distingue IP

El campo **`Protocol`** del encabezado IPv4 (o **`Next Header`** en IPv6):

```
/etc/protocols
  1   ICMP
  6   TCP
 17   UDP
 41   IPv6   (encapsulado en IPv4: es el túnel 6in4 del TP1)
 58   ICMPv6
132   SCTP
```

Eso es **demultiplexación en la capa de red**. Después, dentro de TCP o UDP,
el **puerto destino** demultiplexa hacia el proceso.

## Las PDU

| Protocolo | Nombre de su PDU |
|---|---|
| TCP | **segmento** |
| UDP | **datagrama de usuario** |
| IP | datagrama |
| Ethernet | trama |

```
UDP — 8 bytes de encabezado, fijo
┌────────────────┬────────────────┬──────────┬──────────┐
│ Puerto origen  │ Puerto destino │ Longitud │ Checksum │
└────────────────┴────────────────┴──────────┴──────────┘

TCP — 20 bytes mínimo, hasta 60 con opciones
┌────────────────┬────────────────┐
│ Puerto origen  │ Puerto destino │
├────────────────┴────────────────┤
│      Número de secuencia        │
├─────────────────────────────────┤
│      Número de ACK              │
├────┬─────┬──────────────────────┤
│Off │Flags│  Window              │
├────┴─────┼──────────────────────┤
│ Checksum │  Urgent Pointer      │
├──────────┴──────────────────────┤
│ Opciones (MSS, SACK, WScale…)   │
└─────────────────────────────────┘
```

## Los cuatro checksums

| | Qué cubre | ¿Obligatorio? |
|---|---|---|
| **IPv4** | **solo el encabezado** | sí — y se recalcula en **cada router** (cambia el TTL) |
| **IPv6** | — | **no existe**: se eliminó |
| **UDP** | pseudo-encabezado + encabezado + **datos** | opcional en IPv4, **obligatorio en IPv6** |
| **TCP** | pseudo-encabezado + encabezado + **datos** | sí |

El **pseudo-encabezado** mete las IP de origen y destino en la cuenta del
checksum de transporte: así se detecta un datagrama entregado a la máquina
equivocada. Mide **12 bytes en IPv4** y **40 en IPv6**, por eso un mismo
segmento tiene checksums distintos según la versión de IP.

> **Por qué UDP pasó a ser obligatorio en IPv6:** al desaparecer el checksum de
> la cabecera IP, nadie verificaba las direcciones. El de UDP quedó como único
> control de extremo a extremo.

## Qué pasa cuando algo no está

| Situación | Qué pasa |
|---|---|
| Llega IPv6 a un host sin IPv6 | la **placa lo entrega**, pero el stack no reconoce el EtherType `0x86DD` y lo **descarta en silencio** |
| Llega un segmento TCP a un host sin TCP | IP ve `Protocol=6`, no tiene a quién entregárselo → **ICMP tipo 3 código 2** (*Protocol Unreachable*) |
| Llega TCP a un **puerto sin proceso** | TCP responde con un segmento **`RST, ACK`** |
| Llega UDP a un **puerto sin proceso** | **ICMP tipo 3 código 3** (*Port Unreachable*) |

Esa última fila es la clave del [26.c](TP2-05-26c-Sin-servidor-estados-y-perdida): **UDP no tiene forma de avisar por
sí mismo**, así que el aviso lo da ICMP, un protocolo de otra capa.

---

[← Volver al inicio](Home) · [Siguiente: sockets y netcat →](TP2-02-Sockets-y-netcat)
