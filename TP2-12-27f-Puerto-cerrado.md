# 27.f) Conexión a un puerto cerrado

> *Intentar generar conexiones a un puerto donde no existe un proceso esperando
> recibir datos. ¿Cómo notifica TCP de este hecho (ver flags)?*

## Qué pasa

```bash
# n33 — capturando, sin nada escuchando en el 9999
tcpdump -i eth0 -n tcp port 9999
# n34
nc -v 16.0.5.130 9999
```

```
nc: connect to 16.0.5.130 port 9999 (tcp) failed: Connection refused
```

**Exactamente dos paquetes por intento:**

```
15:16:17.343034  16.0.0.10.38850 > 16.0.5.130.9999: Flags [S],  seq 3423548917,
                 win 64240, options [mss 1460,sackOK,TS val ...,nop,wscale 7]
15:16:17.343056  16.0.5.130.9999 > 16.0.0.10.38850: Flags [R.], seq 0,
                 ack 3423548918, win 0, length 0
```

## La respuesta: `RST, ACK`

| Flag | Qué dice |
|---|---|
| **`ACK`** | acusa recibo del SYN: `ack = seq + 1` |
| **`RST`** | **abortá**: no hay conexión ni la va a haber |

En `tcpdump` se ve como **`[R.]`** — la `R` es el RST y el punto es el ACK.

### Tres detalles que se leen en la captura

**1. Llega en el mismo microsegundo** (`.343034` → `.343056`). No hay timeout ni
espera: el stack responde en cuanto ve que no hay socket en `LISTEN`.

**2. `win 0`.** No anuncia ventana porque **no hay conexión que abrir**: no va a
recibir nada.

**3. `ack = seq + 1`.** El SYN consumió un número de secuencia, igual que en una
conexión normal. La regla vale aunque la conexión nunca llegue a existir.

**Y nunca se inicia el handshake.** No hay `SYN,ACK`: el intento muere en el
segundo paquete.

## 🎯 El contraste con UDP

Esta es la comparación que hay que poder hacer, porque es la misma situación
resuelta por dos protocolos distintos:

| | **TCP** (27.f) | **UDP** ([26.c](TP2-05-26c-Sin-servidor-estados-y-perdida)) |
|---|---|---|
| Quién avisa | **el propio TCP** | **ICMP**, otro protocolo |
| Cómo | segmento `RST, ACK` | tipo 3 código 3 (*Port Unreachable*) |
| Capa | transporte | **red** |
| ¿Se entera la aplicación? | **sí, siempre** → `Connection refused` | **sólo si hizo `connect()`** |
| ¿Cuántos avisos? | uno, la conexión no existe | **uno por cada datagrama** |

> **Por qué la diferencia:** TCP tiene **flags de control** en su encabezado, así
> que puede expresar "rechazado" dentro del propio protocolo. UDP sólo tiene
> puertos, longitud y checksum: **no tiene forma de decir nada**, así que el
> aviso tiene que darlo ICMP.

## El RST en otros contextos

Un `RST` no aparece sólo en puertos cerrados:

| Situación | Por qué llega un RST |
|---|---|
| Puerto sin proceso en `LISTEN` | lo de este inciso |
| Un segmento para una conexión que ya no existe | el otro extremo la cerró y liberó |
| `close()` con datos sin leer en el buffer | cierre **abortivo** en vez de ordenado |
| Llega un ACK a un socket en `TIME_WAIT` ya vencido | el socket se liberó |

> Un `RST` **no se confirma y no se retransmite**. Es unilateral: el que lo manda
> da por terminada la conversación en el acto.

## Si preguntan

- *"¿Y si en vez de `RST` no llega nada?"* → Es lo que pasa con un firewall en
  `DROP`: el cliente queda en **`SYN_SENT`** reintentando hasta agotar el
  timeout. Es justamente el escenario del [27.e](TP2-11-27e-Estados-TCP).
  **Puerto cerrado da error rápido; puerto filtrado cuelga.**
- *"¿Cómo lo usa `nmap`?"* → Exactamente así. `RST` → puerto **cerrado**;
  `SYN,ACK` → **abierto**; silencio → **filtrado**.

---

[← 27.e los estados](TP2-11-27e-Estados-TCP) · [Siguiente: 27.g control de flujo →](TP2-13-27g-Control-de-flujo)
