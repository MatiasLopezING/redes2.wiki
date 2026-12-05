# Control de flujo y control de congestión

Son **dos mecanismos distintos** que actúan sobre **la misma ventana de envío**.
Confundirlos es el error más común del tema.

```
ventana efectiva = min(cwnd, rwnd)
```

| | Control de **FLUJO** | Control de **CONGESTIÓN** |
|---|---|---|
| Protege a | el **receptor** (su buffer) | la **red** (routers y enlaces) |
| Variable | **`rwnd`** | **`cwnd`** |
| Quién la fija | el **receptor**, explícitamente | el **emisor**, por inferencia |
| Cómo se entera el emisor | el receptor **se lo dice** en el campo `Window` | lo **deduce** de pérdidas y timeouts |
| Se dispara con | una aplicación que no lee | timeout o 3 ACK duplicados |
| Alcance | extremo a extremo, **2 equipos** | toda la red, **muchos flujos** |

---

## Control de flujo

```
rwnd = tamaño del buffer − bytes recibidos y NO leídos por la aplicación
```

El campo **`Window`** de cada segmento lo escribe **el receptor** y vale `rwnd`.
**Nunca transporta `cwnd`**: `cwnd` es una variable interna del emisor que no
viaja en ningún encabezado.

### Ejemplo

Buffer de 8000 B, la aplicación nunca leyó, el ACK dice `Ack=1601` y el primer
byte de datos era el 101:

```
bytes en el buffer = 1601 − 101 = 1500
rwnd = 8000 − 1500 = 6500 B
```

> **La sutileza:** el `ACK` sigue avanzando aunque la aplicación no lea.
> **TCP confirma lo que entró al buffer del kernel, no lo que la aplicación
> consumió.** Una cosa es *"me llegó"* y otra *"ya lo usé"*.

### Qué pasa cuando la ventana llega a cero

1. El receptor anuncia **`Win=0`** → en Wireshark: **`[TCP ZeroWindow]`**.
2. El emisor **frena por completo**.
3. El emisor manda **`[TCP ZeroWindowProbe]`**: segmentos de 1 byte que
   preguntan periódicamente si se liberó espacio.
4. Cuando la aplicación lee, el receptor manda **`[TCP Window Update]`** con
   `Win>0` y la transferencia se reanuda.

**Por qué existe el probe:** si el emisor esperara pasivamente y el ACK que
reabre la ventana se perdiera, nadie hablaría más — **deadlock**. El probe
rompe ese empate.

### El campo Window es de 16 bits
Máximo **65 535 B**. Para ventanas mayores existe la opción **Window Scale**,
negociada en el handshake, que multiplica el valor por una potencia de 2.
Si un ejercicio dice *"sin escalado de ventana"*, te está pidiendo que
verifiques que el número **entra en 16 bits**.

### Silly Window Syndrome
Si la aplicación leyera de a pocos bytes, el receptor anunciaría ventanas
minúsculas y la red se llenaría de segmentos con 40 B de encabezado para 1 B de
datos. Se evita con la **solución de Clark** (el receptor no anuncia ventana
nueva hasta tener libre un MSS o media ventana) y el **algoritmo de Nagle**
(el emisor acumula y manda de a un MSS).

### 🔬 Lo que medimos en la topología

Receptor con `SO_RCVBUF = 2048` y demora entre lecturas, transfiriendo 200 000 B:

| | Valor observado |
|---|---|
| Ventana máxima que anunció el receptor | **≈ 1460 B** |
| Duración de la transferencia | **27 s** |
| Caudal efectivo | **≈ 7,4 KB/s** |
| Segmentos `ZeroWindow` / `Window Update` | **275 de 1390 (19,8 %)** |

**Por qué la ventana no llega a 2048:** el núcleo **reserva parte del buffer
para estructuras internas** y anuncia solo el resto. Pedir `SO_RCVBUF = 2048`
no significa anunciar 2048.

> **El hallazgo:** el control de flujo frena al **TCP** del emisor, no
> inmediatamente a la aplicación. Mientras haya lugar en el buffer de envío del
> socket (`SO_SNDBUF`, del orden de los MB), `sendall()` **retorna enseguida**
> y los bytes quedan encolados en el núcleo saliendo a cuentagotas.
> Con un archivo chico el programa "termina" al instante y parece que no pasó
> nada — **pero el ZeroWindow está en la captura igual**.
> Consecuencia práctica: **la duración hay que medirla sobre la captura**, no
> con `time` sobre el emisor.

Detalle completo en [Pruebas TCP medidas](TP2-06-Pruebas-TCP-medidas).

---

## Control de congestión

`cwnd` no la anuncia nadie: el emisor la **infiere** de cómo le va.

### Las cuatro fases

| Fase | Cómo crece `cwnd` | Cuándo |
|---|---|---|
| **Slow Start** | **exponencial** — duplica cada RTT | al inicio, y después de un timeout |
| **Congestion Avoidance** | **lineal** — +1 MSS por RTT | cuando `cwnd ≥ ssthresh` |
| **Fast Retransmit / Fast Recovery** | cae **a la mitad** | al recibir **3 ACK duplicados** |
| **Timeout (RTO)** | cae **a 1** | cuando no llega ningún ACK |

```
Evento                  ssthresh nuevo     cwnd nuevo
3 ACK duplicados        cwnd / 2           ssthresh   (sigue lineal)
Timeout                 cwnd / 2           1          (vuelve a Slow Start)
```

**La lógica:** 3 ACK duplicados significan que **algo sigue llegando** — la red
está congestionada pero viva, así que se baja a la mitad. Un timeout significa
que **no llega nada** — puede estar todo caído, así que se reinicia desde 1.

### Cómo leer el gráfico

| Lo que ves | Qué significa |
|---|---|
| Crece exponencial (1, 2, 4, 8) | **Slow Start** |
| Crece lineal (+1 por RTT) | **Congestion Avoidance** |
| **Cae a la mitad** | 3 ACK duplicados |
| **Cae a 1** | Timeout |
| **Meseta plana sin pérdida previa** | 🎯 **domina el control de FLUJO**: la meseta **es** el valor de `rwnd` |

> **La regla que resuelve cualquier gráfico:**
> **toda caída = congestión · toda meseta sin pérdida = flujo.**

El valor inicial de `ssthresh` se lee donde el Slow Start deja de duplicar y
empieza a sumar de a 1.

### 🔬 Lo que vimos con pérdida en el enlace

Transfiriendo los mismos 200 000 B con `tc qdisc add dev eth0 root netem loss N%`:

| Pérdida | Duración | Paquetes anómalos | Recuperación |
|---|---|---|---|
| **0 %** | 4 ms | — | — |
| **5 %** | 4 ms | 3,6 % | solo **Fast Retransmit** |
| **20 %** | **≈ 1 s** | **30,3 %** | Fast Retransmit **y timeouts** |

> **Lo contraintuitivo: con 5 % de pérdida no se nota nada.** Con un RTT de
> 0,17 ms, los 3 ACK duplicados llegan en menos de un milisegundo y el
> **Fast Retransmit** repara todo antes de que ningún temporizador se acerque a
> vencer. El costo se paga en **segmentos de más** (151 en lugar de 139), no en
> tiempo.
>
> El salto cualitativo aparece al **20 %**, cuando se pierden segmentos
> consecutivos y **vencen RTO**. Como el RTO mínimo de Linux es de **200 ms**,
> cada timeout cuesta 200 ms: la transferencia pasa de 4 ms a ≈ 1 s, unas
> **250 veces más lenta**.

En los tres casos **el archivo llegó con el mismo hash SHA-256**. Es el
contraste exacto con UDP, donde la misma pérdida deja el archivo corrupto y
nadie avisa (ver [UDP](TP2-02-UDP)).

### Filtros útiles de Wireshark

```
tcp.analysis.zero_window || tcp.analysis.window_update    → control de flujo
tcp.analysis.flags                                        → retransmisiones y dup ACK
```
*Statistics → TCP Stream Graphs → Window Scaling* dibuja la ventana cerrándose.
*Time Sequence (Stevens)* muestra los escalones donde `cwnd` se derrumba.

---

[← La sesión TCP](TP2-03-TCP-la-sesion) · [Siguiente: sockets y netcat →](TP2-05-Sockets-y-netcat)
