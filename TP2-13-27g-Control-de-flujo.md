# 27.g) Activar el control de flujo

> *Modificar los ejemplos para que se active el control de flujo.*

## Primero: flujo no es congestión

Son **dos mecanismos distintos** que actúan sobre **la misma ventana de envío**.
Confundirlos es el error más común del tema.

```
ventana efectiva = min(cwnd, rwnd)
```

| | Control de **FLUJO** (acá) | Control de **CONGESTIÓN** ([27.h](TP2-14-27h-Control-de-congestion)) |
|---|---|---|
| Protege a | el **receptor** (su buffer) | la **red** (routers y enlaces) |
| Variable | **`rwnd`** | **`cwnd`** |
| Quién la fija | el **receptor**, explícitamente | el **emisor**, por inferencia |
| Cómo se entera el emisor | se lo **dicen** en el campo `Window` | lo **deduce** de pérdidas y timeouts |
| Se dispara con | una aplicación que **no lee** | timeout o 3 ACK duplicados |
| Alcance | extremo a extremo, **2 equipos** | toda la red, **muchos flujos** |

---

## Cómo se activa

```
rwnd = tamaño del buffer − bytes recibidos y NO leídos por la aplicación
```

Para que `rwnd` baje hace falta que **la aplicación receptora no consuma**. Eso
es lo que agregamos al receptor:

```python
s.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 2048)   # buffer chico
...
bloque = c.recv(1024)
f.write(bloque)
time.sleep(0.1)                                           # demora deliberada
```

El emisor no se toca: transmite a la velocidad del enlace.

> **El campo `Window` de cada segmento lo escribe el receptor y vale `rwnd`.
> NUNCA transporta `cwnd`** — `cwnd` es una variable interna del emisor que no
> viaja en ningún encabezado.

### Ejemplo de cálculo

Buffer de 8000 B, la aplicación nunca leyó, el ACK dice `Ack=1601` y el primer
byte de datos era el 101:

```
bytes en el buffer = 1601 − 101 = 1500
rwnd = 8000 − 1500 = 6500 B
```

> **La sutileza:** el `ACK` sigue avanzando aunque la aplicación no lea. **TCP
> confirma lo que entró al buffer del kernel, no lo que la aplicación consumió.**
> Una cosa es *"me llegó"* y otra *"ya lo usé"*.

## El ciclo que se observa

```
n33 anuncia Win decreciente  →  Win=0   [TCP ZeroWindow]
n34 FRENA por completo
n34 manda [TCP ZeroWindowProbe]   (1 byte, periódico)
la app lee  →  n33 manda [TCP Window Update] con Win>0
n34 reanuda  →  y vuelve a empezar
```

### Por qué existe el ZeroWindowProbe

Si el emisor esperara **pasivamente** y el ACK que reabre la ventana **se
perdiera**, nadie hablaría nunca más: el receptor creería que ya avisó y el
emisor seguiría esperando. **Deadlock.**

El probe rompe ese empate: el emisor pregunta cada tanto *"¿ya tenés lugar?"*.

## 🔬 Lo que medimos

Receptor con `SO_RCVBUF = 2048` y demora entre lecturas, transfiriendo 200 000 B:

| | Valor observado |
|---|---|
| Ventana máxima anunciada por n33 | **≈ 1460 B** |
| Duración de la transferencia | **27 s** |
| Caudal efectivo | **≈ 7,4 KB/s** |
| Segmentos `ZeroWindow` / `Window Update` | **275 de 1390 (19,8 %)** |

### Sorpresa 1 — pedir 2048 no es anunciar 2048

La ventana máxima fue **≈ 1460**, no 2048. El núcleo **reserva parte del buffer
para estructuras internas** y anuncia sólo el resto. `SO_RCVBUF` es una
**solicitud**, no el número que viaja en el campo `Window`.

### Sorpresa 2 — el emisor "termina" antes que la transferencia

> **El control de flujo frena al TCP del emisor, no a su aplicación.**

Mientras haya lugar en el **buffer de envío del socket** (`SO_SNDBUF`, del orden
de los MB), `sendall()` **retorna al instante** y los bytes quedan encolados en
el núcleo, saliendo a cuentagotas. El programa imprime `enviados 200000 bytes`
en milisegundos **mientras la transferencia real recién empieza**.

**Consecuencia metodológica:** medir con `time` sobre el emisor **da un número
sin sentido**. La duración se lee de la captura, o se mide en el receptor, que
es donde la transferencia efectivamente termina.

*(Nos equivocamos con esto la primera vez y el número del informe no cerraba.)*

## Dos temas que suelen caer con esto

### El campo Window es de 16 bits
Máximo **65 535 B**. Para ventanas mayores existe la opción **Window Scale**,
negociada **sólo en el handshake**, que multiplica el valor por una potencia de
2. Si un ejercicio dice *"sin escalado de ventana"*, te está pidiendo que
verifiques que el número **entra en 16 bits**.

### Silly Window Syndrome
Si la aplicación leyera de a pocos bytes, el receptor anunciaría ventanas
minúsculas y la red se llenaría de segmentos con 40 B de encabezado para 1 B de
datos. Se evita con la **solución de Clark** (el receptor no anuncia ventana
nueva hasta tener libre un MSS o media ventana) y el **algoritmo de Nagle** (el
emisor acumula y manda de a un MSS).

## En Wireshark

```
tcp.analysis.zero_window || tcp.analysis.window_update
```

*Statistics → TCP Stream Graphs → **Window Scaling***, en el sentido
**n34 → n33**. Dibuja la ventana cerrándose y abriéndose durante los 27 s.

---

[← 27.f puerto cerrado](TP2-12-27f-Puerto-cerrado) · [Siguiente: 27.h congestión →](TP2-14-27h-Control-de-congestion)
