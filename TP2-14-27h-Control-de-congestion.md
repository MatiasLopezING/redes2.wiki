# 27.h) Pérdida en el enlace y control de congestión

> *Ver qué sucede si se agrega pérdida a alguno de los enlaces por los cuales pasa
> el tráfico. ¿Qué control de TCP se debería activar?*

## La respuesta corta

**El de congestión, no el de flujo.**

El receptor lee a plena velocidad y **nunca reduce su ventana**: `rwnd` no se
mueve en toda la prueba. Lo que cambió es la **tasa de pérdida**, y eso es lo
que `cwnd` vigila.

```bash
tc qdisc add dev eth0 root netem loss 20%
```

---

## Cómo infiere el emisor que hay congestión

`cwnd` no la anuncia nadie. El emisor la deduce de dos señales:

| Evento | Cómo lo detecta | `ssthresh` nuevo | `cwnd` nuevo |
|---|---|---|---|
| **3 ACK duplicados** | el receptor repite el mismo ACK | `cwnd / 2` | `ssthresh` → sigue lineal |
| **Timeout (RTO)** | no llega **ningún** ACK | `cwnd / 2` | **1** → vuelve a Slow Start |

> **La lógica:** 3 ACK duplicados significan que **algo sigue llegando** — la red
> está congestionada pero viva, así que se baja a la mitad. Un timeout significa
> que **no llega nada** — puede estar todo caído, así que se reinicia desde 1.

### Las cuatro fases

| Fase | Cómo crece `cwnd` | Cuándo |
|---|---|---|
| **Slow Start** | **exponencial** — duplica cada RTT | al inicio, y tras un timeout |
| **Congestion Avoidance** | **lineal** — +1 MSS por RTT | cuando `cwnd ≥ ssthresh` |
| **Fast Retransmit / Fast Recovery** | cae **a la mitad** | 3 ACK duplicados |
| **Timeout** | cae **a 1** | no llega ningún ACK |

### Cómo leer un gráfico de `cwnd`

| Lo que ves | Qué significa |
|---|---|
| Crece exponencial (1, 2, 4, 8) | **Slow Start** |
| Crece lineal (+1 por RTT) | **Congestion Avoidance** |
| **Cae a la mitad** | 3 ACK duplicados |
| **Cae a 1** | Timeout |
| **Meseta plana sin pérdida previa** | 🎯 **domina el control de FLUJO**: la meseta **es** el valor de `rwnd` |

> **La regla que resuelve cualquier gráfico:**
> **toda caída = congestión · toda meseta sin pérdida previa = flujo.**

El valor inicial de `ssthresh` se lee donde el Slow Start deja de duplicar y
empieza a sumar de a 1.

---

## 🔬 Lo que medimos

Mismos 200 000 bytes, variando sólo la pérdida:

| Pérdida | Duración | Paquetes anómalos | Mecanismo de recuperación |
|---|---|---|---|
| **0 %** | 4 ms | — | — |
| **5 %** | **4 ms** | 3,6 % | sólo **Fast Retransmit** |
| **20 %** | **≈ 1 s** | **30,3 %** | Fast Retransmit **y timeouts (RTO)** |

**En los tres casos el archivo llegó con el mismo hash SHA-256.**

### Sorpresa 1 — con 5 % de pérdida no se nota nada

Era el resultado que menos esperábamos: **perder 1 de cada 20 segmentos no
cambió la duración**.

La explicación está en el RTT. Con **0,17 ms** de ida y vuelta, los 3 ACK
duplicados que disparan el Fast Retransmit llegan en **menos de un
milisegundo**, y el segmento se repone antes de que ningún temporizador se
acerque a vencer.

**El costo se pagó en segmentos, no en tiempo:** se transmitieron **151** en
lugar de los **139** teóricos, un 9 % de más.

### Sorpresa 2 — el salto aparece cuando vencen los RTO

Al **20 %** se pierden segmentos **consecutivos**, el Fast Retransmit ya no
alcanza (no llegan 3 ACK duplicados si no llega nada) y empiezan a vencer
temporizadores.

El gráfico *Time Sequence (Stevens)* muestra **cuatro mesetas planas de
~200 ms**, que es exactamente el **RTO mínimo de Linux**. La transferencia pasa
de **4 ms a ≈ 1 s**: unas **250 veces más lenta**.

> **La moraleja:** el costo de la pérdida **no crece de forma suave**. Mientras
> TCP pueda recuperar por ACK duplicados, la penalidad es casi nula. En cuanto
> empieza a depender del temporizador, **cada pérdida cuesta 200 ms**.

### En la captura se ven

`[TCP Retransmission]` · `[TCP Fast Retransmission]` · `[TCP Dup ACK]` ·
`[TCP Out-Of-Order]` — y hasta la **retransmisión del propio FIN**.

```
tcp.analysis.flags
```

---

## 🎯 El contraste con UDP

Misma topología, misma idea, protocolo distinto:

| | **UDP** ([26.c](TP2-05-26c-Sin-servidor-estados-y-perdida)) | **TCP** (acá) |
|---|---|---|
| Pérdida configurada | 30 % | 20 % |
| Enviados | 102 400 B | 200 000 B |
| Recibidos | **76 800 B** | **200 000 B** |
| SHA-256 | **distinto** | **idéntico** |
| Costo | el archivo queda **corrupto** | **250× más lento** |
| ¿Alguien avisa? | **nadie** | — |

> **En una sola prueba, para qué sirve una capa de transporte confiable.** TCP no
> hace magia: paga la confiabilidad en tiempo y en segmentos retransmitidos. Pero
> la paga, y entrega el archivo exacto.

## Si preguntan

- *"¿Por qué retransmite desde el primer byte no reconocido?"* → Porque el ACK es
  **acumulativo**: confirmar el byte N significa "tengo todo hasta N". **TCP no
  deja huecos.** Con `SACK` el emisor puede enterarse de qué bloques sueltos ya
  llegaron y retransmitir sólo el faltante.
- *"¿Y si la pérdida fuera 100 %?"* → Los RTO se duplican en cada intento
  (*exponential backoff*) hasta que el kernel abandona y la aplicación recibe un
  error.

---

[← 27.g control de flujo](TP2-13-27g-Control-de-flujo) · [Siguiente: errores y trampas →](TP2-15-Errores-y-trampas)
