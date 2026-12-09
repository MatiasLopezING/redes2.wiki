# 27.a) Programas TCP y la sesión completa

> *Programar en el lenguaje de su elección mediante la API socket un programa TCP
> que pueda enviar un archivo y luego otro programa que pueda recibirlo. Correrlo
> desde el host n34 y enviar información hacia el n33.*

Es el inciso más cargado del TP: acá se ve **una sesión TCP entera**, de la
apertura al cierre, con los números a la vista.

## Los programas

```python
# emisor — tcp_send.py
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((ip, puerto))                   # ← dispara el handshake
with open(ruta, "rb") as f:
    while (bloque := f.read(4096)):
        s.sendall(bloque)
s.shutdown(socket.SHUT_WR)                # ← manda el FIN
s.close()
```

```python
# receptor — tcp_recv.py
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("", puerto)); s.listen(1)
c, origen = s.accept()                    # ← bloquea hasta que llega un SYN
while True:
    bloque = c.recv(4096)
    if not bloque:                        # ← esto ES el FIN
        break
    f.write(bloque)
```

### Tres decisiones a defender

**1. `sendall()` y no `send()`.** `send()` puede escribir **menos bytes de los
pedidos** y devuelve cuántos escribió; `sendall()` reintenta hasta completar el
bloque. Usar `send()` sin mirar el retorno es un bug clásico.

**2. `shutdown(SHUT_WR)` y no sólo `close()`.** Envía el **FIN** y deja la
conexión en **medio cierre**: este extremo ya no manda, pero **sigue pudiendo
recibir**. `close()` liberaría todo de una.

**3. `SO_REUSEADDR`.** Permite relanzar el servidor sin esperar que expire el
`TIME_WAIT` de la conexión anterior (ver [27.e](TP2-11-27e-Estados-TCP)).

### El fin de archivo, gratis

Acá **no hay que inventar nada**. El FIN hace que `recv()` devuelva una cadena
vacía, y eso **es** la señal. Es la diferencia exacta con el
[26.a](TP2-03-26a-Programas-UDP).

---

## Las 4 reglas de SEQ y ACK

Son las que resuelven cualquier diagrama de intercambio, en el parcial y en la
captura.

> **1.** `SEQ` = el número del **primer byte de datos** del segmento. Si no lleva
> datos, es el próximo que mandaría.
> **2.** `ACK` = el **próximo byte que espero** recibir. Es **acumulativo**.
> **3.** **SYN y FIN consumen 1** número aunque no lleven datos. Un **ACK puro no
> consume ninguno**.
> **4.** Mi `SEQ` avanza con **lo que yo mando**; mi `ACK` con **lo que el otro
> manda**. Nunca se mezclan.

La regla 4 es la que desatasca los ejercicios: **cada lado lleva dos contadores
independientes**.

## Apertura: three-way handshake

```
 1  A→B   SYN        Seq=ISNa
 2  B→A   SYN,ACK    Seq=ISNb   Ack=ISNa+1
 3  A→B   ACK        Seq=ISNa+1 Ack=ISNb+1
```

**Si no te dan el ISN, se saca del SYN+ACK:** `ISN = Ack − 1`. Si el segundo
segmento dice `Ack=5000`, el ISN de A era **4999** y su primer byte de datos es
el 5000.

**Siempre son 3** porque el que recibe el SYN quiere abrir en los dos sentidos a
la vez, así que **combina su SYN con el ACK**.

### Por qué el ISN es aleatorio
Si arrancara en 0, un atacante podría adivinar los números e inyectar segmentos
en una conexión ajena (*TCP sequence prediction*). También evita que segmentos
viejos de una conexión anterior entre el mismo par de sockets se acepten como
válidos.

### Ejemplo resuelto

`ISN A = 4999` · `ISN B = 1999` · la columna Datos viene dada.

| # | Dir | Flags | Seq | Ack | Datos | Cómo sale |
|---|---|---|---|---|---|---|
| 1 | A→B | SYN | 4999 | — | 0 | el ISN; sin flag ACK el campo no se usa |
| 2 | B→A | SYN,ACK | 1999 | 5000 | 0 | `4999+1`, el SYN consumió uno |
| 3 | A→B | ACK | 5000 | 2000 | 0 | cierra el handshake |
| 4 | A→B | PSH,ACK | **5000** | 2000 | 500 | ⚠️ **mismo Seq que el 3**: el ACK puro no consumió |
| 5 | B→A | PSH,ACK | 2000 | 5500 | 300 | `5000+500`; y manda lo suyo (*piggyback*) |
| 6 | A→B | PSH,ACK | 5500 | 2300 | 300 | `2000+300` |
| 7 | A→B | PSH,ACK | 5800 | **2300** | 200 | ⚠️ el Ack **se repite**: B no mandó nada nuevo |
| 8 | B→A | ACK | **2300** | 6000 | 0 | ⚠️ el Seq de B avanza con **lo de B**; `5800+200` |

**Chequeo final:** todo byte enviado tiene que quedar reconocido.
A manda `5000–5999` → B acusa 6000 ✓. B manda `2000–2299` → A acusa 2300 ✓.

### Números relativos
```
relativo = absoluto − ISN de ese lado
```
Wireshark resta el ISN y arranca en 0. Si el primer segmento de datos muestra
`Seq=1`, son **relativos**. No se mezclan con absolutos en la misma tabla.

---

## 🔬 La sesión que capturamos

Archivo de **200 000 bytes** de n34 a n33, SHA-256 coincidente en los dos
extremos.

| Fase | Segmentos | Flags |
|---|---|---|
| Establecimiento | 3 | `SYN` · `SYN,ACK` · `ACK` |
| Transferencia | 139 | `PSH,ACK` del emisor · `ACK` del receptor |
| Cierre | **3** | `FIN,ACK` · `FIN,ACK` · `ACK` |

**Opciones negociadas en el handshake:** `MSS=1460`, `SACK_PERM`, `Window Scale`,
`Timestamps`. Se negocian **sólo en el SYN y el SYN+ACK**; después ya no viajan.

### El cierre, con los números reales

```
292   48890 → 8000   [FIN, ACK]  Seq=200001  Ack=1
293   8000 → 48890   [FIN, ACK]  Seq=1       Ack=200002
294   48890 → 8000   [ACK]       Seq=200002  Ack=2
```

Esta captura **verifica la teoría sin tener que creerle a nadie**:

- Se transmitieron 200 000 bytes, numerados **del 1 al 200 000**.
- El **FIN ocupa el 200 001** → se lo reconoce con **`Ack=200002`**. Ahí está la
  prueba de que **el FIN consume un número de secuencia**.
- n33 **nunca envió datos**: su `Seq` quedó clavado en **1** toda la sesión. Su
  propio FIN ocupa ese 1 → se lo reconoce con **`Ack=2`**.
- Son **3 segmentos pero 4 acciones**: n33 juntó su ACK con su FIN.

> Si alguna vez dudás de cómo avanzan los contadores, mirá este cierre: cada lado
> mueve su `Seq` con **lo que él mandó** y su `Ack` con **lo que recibió**.

El cierre en detalle, con los estados, está en el [27.e](TP2-11-27e-Estados-TCP).

## Retransmisión

Al vencer el **RTO**, el emisor retransmite **desde el primer byte no
reconocido**, no desde donde se quedó. Si el último ACK fue `601`, retransmite
con `Seq=601` aunque ya hubiera mandado hasta el 1600: **TCP no deja huecos**.

Y el emisor **sigue mandando** después del segmento perdido: se entera recién
cuando vence el timer o le llegan 3 ACK duplicados.

---

[← 26.d el datagrama](TP2-06-26d-Datagrama-UDP) · [Siguiente: 27.b netcat →](TP2-08-27b-netcat-TCP)
