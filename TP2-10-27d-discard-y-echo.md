# 27.d) Conexión a `discard` y a `echo`

> *Desde el nodo n33 realizar una conexión TCP y enviar datos mediante un programa
> cliente de su elección al servicio discard, y al echo. Capturar el tráfico con
> la herramienta tcpdump o wireshark y analizar la cantidad de segmentos, los
> flags utilizados y las opciones extras que llevan los encabezados tcp.*

> ⚠️ **Acá los roles se dan vuelta:** el servidor es **n34** (tiene el `inetd`
> del [27.c](TP2-09-27c-inetd)) y el cliente es **n33**.

## Por qué estos dos servicios

Son el **banco de pruebas mínimo** de TCP:

| Servicio | Puerto | Qué hace | Qué permite ver |
|---|---|---|---|
| **discard** | 9 | lee y tira, **no responde nada** | el flujo en **un solo sentido** |
| **echo** | 7 | **devuelve todo** lo que recibe | el flujo en **los dos sentidos** |

Comparando las dos capturas se aísla exactamente **cuánto cuesta la respuesta**.

```bash
echo "Hola discard" | nc -N 16.0.0.10 9      # 13 bytes
echo "Hola echo"    | nc -N 16.0.0.10 7      # 10 bytes
```

## 1 · Cantidad de segmentos

### `discard` — 8 segmentos

| Fase | Cuántos | Detalle |
|---|---|---|
| Apertura | 3 | `SYN` · `SYN,ACK` · `ACK` |
| Transferencia | **2** | los datos (`length 13`) y su `ACK` |
| Cierre | 3 | `FIN,ACK` · `FIN,ACK` · `ACK` |

El servidor **descarta los datos y no envía respuesta de aplicación**. Sólo
confirma a nivel TCP.

### `echo` — 10 segmentos

| Fase | Cuántos | Detalle |
|---|---|---|
| Apertura | 3 | iguales |
| Transferencia | **4** | datos de n33 → `ACK` de n34 → datos de n34 (`length 10`) → `ACK` de n33 |
| Cierre | 3 | iguales |

> **La diferencia son exactamente 2 segmentos**, y son el costo de la respuesta:
> el segmento de datos que vuelve y su confirmación. Apertura y cierre no cambian.

**Cómo contarlo en Wireshark sin contar a mano:**
*Statistics → Conversations → pestaña TCP*. La columna `Packets` da 8 y 10
directo.

## 2 · Flags utilizados

| Flag | `tcpdump` | Cuándo aparece |
|---|---|---|
| `SYN` | `[S]` | el cliente abre |
| `SYN, ACK` | `[S.]` | el servidor acepta y confirma |
| `ACK` | `[.]` | confirmación pura, **`length 0`** |
| `PSH, ACK` | `[P.]` | lleva **carga útil** de aplicación |
| `FIN, ACK` | `[F.]` | cierre de cada extremo |

**El `PSH`** le pide a TCP que entregue lo que tiene a la aplicación **sin
esperar a llenar un segmento**. Aparece en mensajes cortos e interactivos,
justo como estos.

## 3 · Opciones del encabezado

**En el `SYN` y el `SYN,ACK`:**

| Opción | Para qué |
|---|---|
| `MSS 1460` | tamaño máximo de segmento útil: `1500 − 20 (IP) − 20 (TCP)` |
| `SACK permitted` | habilita confirmaciones selectivas |
| `Timestamps` (`TS val/ecr`) | medir el RTT, y PAWS |
| `Window scale 7` | multiplica la ventana por `2⁷ = 128` |
| `NOP` | relleno, para alinear a múltiplos de 4 bytes |

**En el resto de la conexión:** sólo quedan `[nop, nop, TS val …, ecr …]`, unos
**12 bytes extra** en cada segmento.

> 🔑 **Las opciones se negocian SÓLO en el handshake.** Si una opción no viaja en
> el SYN, no se usa en toda la conexión. Por eso el encabezado TCP es de 20 bytes
> mínimo y hasta 60: los 40 de diferencia son opciones.

### Por qué `Window scale` va sólo en el SYN
El campo `Window` son 16 bits → tope **65 535**. El factor de escala lo
multiplica, pero **ambos extremos tienen que saberlo desde el principio**: si
llegara a mitad de conexión, los dos interpretarían mal todas las ventanas
anteriores.

## Si preguntan

- *"¿Por qué `MSS 1460` y no 1500?"* → 1500 es la MTU de Ethernet. El MSS es la
  **carga útil de TCP**: hay que restarle 20 de IP y 20 de TCP.
- *"¿El `PSH` es obligatorio?"* → No, es una pista para el stack. Un archivo
  grande manda segmentos llenos sin `PSH` hasta el último.
- *"¿Para qué sirve `SACK`?"* → El ACK normal es **acumulativo**: si falta el
  segmento 5 pero llegaron 6, 7 y 8, el receptor sólo puede pedir el 5. Con SACK
  informa además qué bloques sueltos ya tiene, y el emisor retransmite **sólo el
  hueco**.

---

[← 27.c inetd](TP2-09-27c-inetd) · [Siguiente: 27.e los estados →](TP2-11-27e-Estados-TCP)
