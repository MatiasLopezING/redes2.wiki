# Pruebas TCP sobre la topología: lo que medimos

Esta página es el **laboratorio** del TP2: qué ejecutamos sobre la topología,
qué dieron los números y **qué nos sorprendió**. Las páginas anteriores explican
la teoría; esta cuenta qué pasa cuando se la mide.

Corresponde a los incisos **27.a, 27.b, 27.g y 27.h** del enunciado.

## El montaje

```
n34 (emisor) ──── Net5 ──── spine1 ─── … ─── leaf4 ──── n33 (receptor)
16.0.0.10                                              16.0.5.130
```

- Programas: `tcp_send.py` y `tcp_recv.py` ([ver la API](TP2-05-Sockets-y-netcat))
- Archivo de prueba: **200 000 bytes** aleatorios
- Verificación de integridad: **SHA-256** en los dos extremos
- Captura: Wireshark sobre la interfaz de n34
- RTT medido con `ping`: **0,17 ms**

---

## 27.a — Una sesión completa

Transferencia sin ninguna perturbación. Lo que muestra la captura:

| Fase | Segmentos | Flags |
|---|---|---|
| Establecimiento | 3 | `SYN` · `SYN,ACK` · `ACK` |
| Transferencia | 139 | `PSH,ACK` del emisor · `ACK` del receptor |
| Cierre | 3 | `FIN,ACK` · `FIN,ACK` · `ACK` |

**Opciones negociadas en el handshake:** `MSS=1460`, `SACK_PERM`, `Window Scale`,
`Timestamps`. Se negocian **solo en el SYN y el SYN+ACK**; después ya no viajan.

### El cierre, con números reales

```
292   48890 → 8000   [FIN, ACK]  Seq=200001  Ack=1
293   8000 → 48890   [FIN, ACK]  Seq=1       Ack=200002
294   48890 → 8000   [ACK]       Seq=200002  Ack=2
```

Esta captura **verifica la teoría del cierre** sin que haya que creerle a nadie:

- Se transmitieron **200 000 bytes**, numerados del **1 al 200 000**.
- El **FIN ocupa el 200 001** → el servidor lo reconoce con **`Ack=200002`**.
  Ahí está la prueba de que **el FIN consume un número de secuencia**.
- El servidor **nunca envió datos**, así que su `Seq` quedó clavado en **1**
  toda la sesión. Su propio FIN ocupa ese 1 → se lo reconoce con **`Ack=2`**.
- Son **3 segmentos pero 4 acciones**: el servidor juntó su ACK con su FIN.

> Si alguna vez dudás de cómo avanzan los contadores, mirá este cierre: cada
> lado mueve su `Seq` con **lo que él mandó** y su `Ack` con **lo que recibió**.

---

## 27.b — Interoperar con netcat

Se transfirió el mismo archivo en las cuatro combinaciones posibles entre
nuestros programas y `netcat`. **Todas funcionaron**, con hash coincidente.

| Emisor | Receptor |
|---|---|
| `tcp_send.py` | `nc -N -l 8000` |
| `nc -N <IP> 8000` | `tcp_recv.py` |

**Por qué interoperan:** ninguno define un protocolo de aplicación propio.
Los dos escriben y leen **un flujo de bytes TCP sin estructura**.

### La única condición: alguien tiene que mandar el FIN

`tcp_send.py` lo hace con `shutdown(SHUT_WR)`; `netcat` con la opción **`-N`**.

> **Si olvidás el `-N`, netcat queda colgado para siempre.** No es un bug: TCP
> entrega **bytes**, no "archivos", y no tiene forma de decir dónde termina uno.
> Delimitarlos es trabajo de la aplicación — con un FIN, con una longitud al
> principio, o con un separador.

---

## 27.g — Forzar el control de flujo

Receptor ejecutado con `SO_RCVBUF = 2048` y una demora entre lecturas, para que
la aplicación **no consuma** y el buffer se llene.

| | Valor observado |
|---|---|
| Ventana máxima anunciada por n33 | **≈ 1460 B** |
| Duración de la transferencia | **27 s** |
| Caudal efectivo | **≈ 7,4 KB/s** |
| Segmentos `ZeroWindow` / `Window Update` | **275 de 1390 (19,8 %)** |

El ciclo que se repite durante los 27 segundos:

```
n33 anuncia Win decreciente  →  Win=0  [TCP ZeroWindow]
n34 FRENA
n34 manda [TCP ZeroWindowProbe]  (1 byte, periódico)
la app lee  →  n33 manda [TCP Window Update] con Win>0
n34 reanuda  →  y vuelve a empezar
```

### Sorpresa 1 — pedir 2048 no es anunciar 2048

La ventana máxima que anunció el receptor fue **≈ 1460 B**, no 2048. El núcleo
de Linux **reserva una parte del buffer para estructuras internas** y anuncia
solo el resto. El valor de `SO_RCVBUF` es una solicitud, no el número que viaja
en el campo `Window`.

### Sorpresa 2 — el emisor "termina" antes de que termine la transferencia

> **El control de flujo frena al TCP del emisor, no a la aplicación.**

Mientras haya lugar en el **buffer de envío del socket** (`SO_SNDBUF`, del orden
de los MB), `sendall()` **retorna al instante** y los bytes quedan encolados en
el núcleo, saliendo a cuentagotas. Con 200 000 bytes, el programa emisor
imprime `enviados 200000 bytes` en milisegundos **mientras la transferencia
real recién empieza**.

**Consecuencia metodológica:** medir con `time` sobre el emisor **da un número
sin sentido**. La duración hay que leerla de la captura, o medirla en el
receptor, que es donde la transferencia efectivamente termina.

---

## 27.h — Forzar el control de congestión

Misma transferencia con pérdida artificial inyectada en la interfaz de salida:

```bash
tc qdisc add dev eth0 root netem loss N%
```

| Pérdida | Duración | Paquetes anómalos | Mecanismo de recuperación |
|---|---|---|---|
| **0 %** | 4 ms | — | — |
| **5 %** | 4 ms | 3,6 % | solo **Fast Retransmit** |
| **20 %** | **≈ 1 s** | **30,3 %** | Fast Retransmit **y timeouts (RTO)** |

**En los tres casos el archivo llegó con el mismo hash SHA-256.**

### Sorpresa 3 — con 5 % de pérdida no se nota nada

Era el resultado que menos esperábamos: **perder 1 de cada 20 segmentos no
cambió la duración**.

La explicación está en el RTT. Con **0,17 ms** de ida y vuelta, los 3 ACK
duplicados que disparan el **Fast Retransmit** llegan en menos de un
milisegundo, y el segmento perdido se repone antes de que ningún temporizador
se acerque a vencer. **El costo se pagó en segmentos, no en tiempo**: se
transmitieron **151** en lugar de los **139** teóricos (≈ 9 % de más).

### Sorpresa 4 — el salto aparece cuando vencen los RTO

Al **20 %** se pierden segmentos **consecutivos**, el Fast Retransmit ya no
alcanza y empiezan a vencer temporizadores. El gráfico *Time Sequence (Stevens)*
muestra **cuatro mesetas planas de ~200 ms**, que es exactamente el **RTO mínimo
de Linux**. La transferencia pasa de **4 ms a ≈ 1 s**: unas **250 veces más lenta**.

> **La moraleja:** el costo de la pérdida no crece de forma suave. Mientras TCP
> pueda recuperar por ACK duplicados, la penalidad es casi nula. En cuanto
> empieza a depender del temporizador, cada pérdida cuesta **200 ms**.

### Y el contraste con UDP

Con pérdida en el enlace, UDP entrega el archivo **incompleto y sin avisar**:
102 400 bytes enviados, 76 800 recibidos, hash distinto
(ver [UDP · lo que se midió](TP2-02-UDP#lo-que-se-midió-en-la-topología)).
TCP tardó 250 veces más pero entregó **el archivo exacto**.
Eso es, en una sola prueba, para qué sirve la capa de transporte confiable.

---

## Trampas de Wireshark que nos costaron tiempo

| Síntoma | Causa | Solución |
|---|---|---|
| `Statistics → TCP Stream Graphs` aparece **gris** | no hay ningún paquete TCP seleccionado | hacer clic en una fila TCP primero |
| El gráfico muestra una **línea plana y nada más** | estás mirando **el sentido sin datos** | botón **`Switch Direction`**; la barra de estado debe decir `→ N pkts, 2xx kB`, no `0 bytes` |
| Aparecen `[TCP Previous segment not captured]` sin pérdida configurada | **se lo perdió Wireshark**, no la red | no confundir artefactos de captura con pérdidas reales |
| El `ZeroWindow` no aparece | Wireshark arrancó **después** de la transferencia | arrancar la captura **antes** de lanzar los programas |

### Filtros usados

```
tcp.port == 8000                                       → la sesión completa
tcp.analysis.zero_window || tcp.analysis.window_update  → control de flujo
tcp.analysis.flags                                      → retransmisiones y dup ACK
```

---

## Resumen en cuatro frases

1. **El FIN consume un número de secuencia**, y el cierre lo demuestra: 200 000 bytes → FIN en 200 001 → `Ack=200002`.
2. **Sin FIN no hay fin de archivo**: TCP entrega bytes, delimitar es trabajo de la aplicación.
3. **El control de flujo lo impone el receptor** y frena al TCP del emisor, no a su aplicación: medí sobre la captura.
4. **El control de congestión solo se nota cuando vencen los RTO**: con pérdida baja, el Fast Retransmit la absorbe casi gratis.

---

[← Sockets y netcat](TP2-05-Sockets-y-netcat) · [Volver al inicio](Home)
