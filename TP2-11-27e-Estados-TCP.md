# 27.e) Los estados: SYN_SENT, FIN_WAIT_2 y TIME_WAIT

> *Chequear los servicios activos y ver los Estados. Generar los estados
> SYN_SENT, TIME_WAIT, FIN_WAIT2, para que sean visibles con la herramienta `ss`
> o `netstat`. ¿En qué estado queda el que hace el cierre activo? ¿Con cuántos
> segmentos se cerró la conexión? ¿Existen otras variantes de cierre? Investigar
> el valor del 2MSL en la plataforma sobre la cual está haciendo los tests.*

El inciso tiene **cuatro preguntas**. Están respondidas al final, pero primero
hay que generar los estados.

## El diagrama del cierre

```
Cierre ACTIVO (n34)             Cierre PASIVO (n33)
  FIN_WAIT_1   ──FIN──►
               ◄──ACK──          CLOSE_WAIT   ← acá PUEDE SEGUIR MANDANDO
  FIN_WAIT_2
               ◄──FIN──          LAST_ACK
  TIME_WAIT    ──ACK──►          CLOSED
  (2 × MSL)
  CLOSED
```

| Estado | Qué significa |
|---|---|
| `SYN_SENT` | mandé el SYN, espero el SYN+ACK |
| `ESTABLISHED` | conexión abierta |
| `FIN_WAIT_2` | cerré mi lado, el otro todavía no cerró el suyo |
| `CLOSE_WAIT` | el otro cerró, **yo todavía no** (si queda colgado acá, falta un `close()` en el código) |
| `TIME_WAIT` | cerré yo; espero **2×MSL** antes de liberar |
| `LAST_ACK` | mandé mi FIN, espero el último ACK |

> ⚠️ **No es "el cliente".** Es **el extremo que hace el cierre activo**. Suele
> coincidir con el cliente, pero no tiene por qué: si el servidor cierra primero,
> el `TIME_WAIT` queda del lado del servidor.

---

## 1 · Generar `SYN_SENT`

Hay que lograr que el SYN **no sea contestado**. Se bloquea el puerto:

```bash
# n33
iptables -A INPUT -p tcp --dport 8000 -j DROP
# n34
nc 16.0.5.130 8000 &
ss -tan | grep 8000
```

```
SYN-SENT  0  1  16.0.0.10:59016  16.0.5.130:8000
```

**El `Send-Q` en 1** es el SYN pendiente de confirmación. Es el detalle que
confirma que el segmento salió y nadie lo acusó.

> Se usa `-j DROP` y no `-j REJECT` a propósito: `DROP` **descarta en silencio**,
> `REJECT` devolvería un ICMP o un RST y la conexión fallaría en vez de quedar
> esperando.

## 2 · Generar `FIN_WAIT_2` (y `CLOSE_WAIT` del otro lado)

Hay que lograr que un extremo cierre y **el otro tarde en cerrar**:

```bash
# n33 — recibe y se duerme 60 s SIN cerrar
python3 -c 'import socket,time; s=socket.socket(); s.bind(("",8000)); s.listen(1);
            c,_=s.accept(); print(c.recv(1024)); time.sleep(60)'
# n34
echo Hola | nc -N 16.0.5.130 8000 &
ss -tan | grep 8000
```

```
FIN-WAIT-2  0  0  16.0.0.10:38900  16.0.5.130:8000
```

**Y al mismo tiempo, en n33, ese mismo socket figura `CLOSE-WAIT`.**

> 🎯 **Verlos juntos es la mejor demostración de que TCP es full-duplex.** n34 ya
> no manda nada, pero la conexión **no está cerrada**: n33 todavía podría
> transmitir. Cada sentido se cierra por su cuenta.

## 3 · Generar `TIME_WAIT` y medir el 2MSL

```bash
# n33
python3 tcp_recv.py 8000 /tmp/file-out
# n34
python3 tcp_send.py 16.0.5.130 8000 /tmp/file-in
ss -tan | grep 8000
```

```
TIME-WAIT  0  0  16.0.0.10:35224  16.0.5.130:8000
```

### Para qué existe el `TIME_WAIT`

Dos razones, y conviene decir las dos:

1. **Garantizar que el último ACK llegue.** Si se pierde, el otro extremo
   retransmite su FIN y este **todavía está ahí para contestarlo**. Si hubiera
   liberado el socket, respondería un `RST` y el otro cerraría con error.
2. **Absorber segmentos retrasados.** Si un segmento viejo anduviera dando
   vueltas por la red y llegara tarde, podría colarse en una conexión nueva
   entre el mismo par de sockets. Esperar 2×MSL garantiza que ya murió.

### 🔑 El 2MSL en la plataforma

> **En Linux vale 60 segundos y está FIJO EN EL KERNEL** (`TCP_TIMEWAIT_LEN`).
> **No hay ningún sysctl que lo cambie.**

**La trampa clásica:** `net.ipv4.tcp_fin_timeout` **no es el 2MSL**. Es el
timeout de `FIN_WAIT_2` — cuánto espera el kernel el FIN del otro extremo antes
de abandonar. Son cosas distintas, y leer ese parámetro para responder este
inciso es un error.

**Entonces la única forma de determinarlo es cronometrarlo:**

```bash
t0=$(date +%s)
while ss -tan | grep -q TIME-WAIT; do sleep 1; done
echo "TIME_WAIT duro $(( $(date +%s) - t0 )) segundos"
```

**Resultado medido: 61 segundos** = los 60 reales + 1 de granularidad del bucle.

> El cronómetro hay que arrancarlo **apenas se cierra la conexión**. Si se lanza
> tarde, mide sólo lo que le queda al socket y da un valor menor — nos pasó.

### El efecto práctico: `SO_REUSEADDR`

Mientras el socket está en `TIME_WAIT`, ese par (IP, puerto) sigue ocupado. Por
eso al relanzar un servidor aparece `Address already in use`. La opción
**`SO_REUSEADDR`** permite ligarse igual, y por eso está en `tcp_recv.py`.

---

## Las cuatro respuestas del enunciado

**¿En qué estado queda el que hace el cierre activo?**
En **`TIME_WAIT`**, durante 2×MSL.

**¿Con cuántos segmentos se cerró la conexión?**
En **3**. Conceptualmente son **cuatro acciones** —TCP es full-duplex y cada
sentido cierra por separado— pero el que recibe el primer FIN no tiene más datos
y **junta su ACK con su propio FIN** (*piggybacking*). Los números finales son
idénticos en los dos casos, porque cada FIN consume exactamente un número
(ver los números reales en el [27.a](TP2-07-27a-Programas-TCP)).

**¿Existen otras variantes de cierre?**

| Variante | Cómo |
|---|---|
| **Medio cierre** (*half-close*) | un extremo cierra sólo su escritura con `shutdown(SHUT_WR)` y sigue recibiendo. **Es lo que hace `tcp_send.py`** |
| **Cierre simultáneo** | los dos mandan `FIN` a la vez; ambos pasan por `CLOSING` antes de `TIME_WAIT` |
| **Cierre abrupto** (*abortivo*) | un **`RST`**: un solo segmento, sin confirmación, se descartan los buffers y **no se pasa por `TIME_WAIT`** |

**¿Cuánto vale el 2MSL?**
**60 s**, fijos en `TCP_TIMEWAIT_LEN`. Medidos: 61 s.

---

[← 27.d discard y echo](TP2-10-27d-discard-y-echo) · [Siguiente: 27.f puerto cerrado →](TP2-12-27f-Puerto-cerrado)
