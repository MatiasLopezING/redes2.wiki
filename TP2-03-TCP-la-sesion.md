# La sesión TCP: apertura, números y cierre

Todo lo que hay que saber para leer —o completar— un diagrama de intercambio.

## Las 4 reglas

> **1.** `SEQ` = el número del **primer byte de datos** que lleva ese segmento.
> Si no lleva datos, es el próximo que mandaría.
> **2.** `ACK` = el **próximo byte que espero** recibir. Es **acumulativo**.
> **3.** **SYN y FIN consumen 1** número aunque no lleven datos.
> Un **ACK puro no consume ninguno**.
> **4.** Mi `SEQ` avanza con **lo que yo mando**; mi `ACK` con **lo que el otro
> manda**. Nunca se mezclan.

La regla 4 es la que resuelve los diagramas: cada lado lleva **dos contadores
independientes**.

## Apertura — three-way handshake

```
 1  A→B   SYN        Seq=ISNa
 2  B→A   SYN,ACK    Seq=ISNb   Ack=ISNa+1
 3  A→B   ACK        Seq=ISNa+1 Ack=ISNb+1
```

**Si no te dan el ISN**, se saca del SYN+ACK: `ISN = Ack − 1`.
Si el segundo segmento dice `Ack=5000`, el ISN de A era **4999** y su primer
byte de datos es el 5000.

Son **siempre 3** porque el que recibe el SYN quiere abrir en los dos sentidos
a la vez, así que combina su SYN con el ACK.

### Por qué el ISN es aleatorio
Si arrancara siempre en 0, un atacante podría adivinar los números de secuencia
e inyectar segmentos en una conexión ajena (*TCP sequence prediction*). También
evita que segmentos viejos de una conexión anterior entre el mismo par de
sockets sean aceptados como válidos.

## Ejemplo resuelto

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

**Chequeo:** todo byte enviado tiene que quedar reconocido.
A manda `5000–5999` (1000 B) → B acusa 6000 ✓. B manda `2000–2299` → A acusa 2300 ✓.

## Números relativos (lo que muestra Wireshark)

```
relativo = absoluto − ISN de ese lado
```

Wireshark resta el ISN y arranca en 0. Si el primer segmento de datos muestra
`Seq=1`, son **relativos**; si te dan un ISN explícito, son **absolutos**.
No se mezclan en la misma tabla.

## Retransmisión

Al vencer el **RTO**, el emisor retransmite **desde el primer byte no
reconocido**, no desde donde se quedó. Si el último ACK fue `601`, retransmite
con `Seq=601` aunque ya hubiera mandado hasta el 1600: **TCP no deja huecos**.

Y notá que el emisor **sigue mandando** después del segmento perdido — se
entera recién cuando vence el timer o le llegan 3 ACK duplicados.

## Cierre: ¿3 o 4 segmentos?

**En teoría son 4.** TCP es **full-duplex**: cada sentido se cierra por
separado. Cerrar significa *"yo no tengo más nada que mandar"*, no
*"terminemos los dos"*.

```
1.  A → B   FIN        "no mando más"
2.  B → A   ACK        "recibido"
       ── medio cierre: A ya no manda, pero B SÍ PUEDE ──
3.  B → A   FIN        "yo tampoco"
4.  A → B   ACK        "recibido"
```

**En la práctica se ven 3**, porque si B no tiene nada más que mandar junta su
ACK con su FIN en el mismo segmento:

```
1.  A → B   FIN, ACK   Seq=2101  Ack=21
2.  B → A   FIN, ACK   Seq=21    Ack=2102     ← 2101+1, el FIN consumió uno
3.  A → B   ACK        Seq=2102  Ack=22       ← 21+1
```

**Son 4 acciones; a veces viajan en 3 segmentos.** Los números finales son
idénticos en los dos casos, porque cada FIN consume exactamente un número.

> **Abrir siempre son 3, cerrar puede ser 4**: el SYN+ACK siempre se puede
> combinar, pero uno de los extremos puede querer cerrar antes que el otro.

## Los estados

```
Cliente (cierre activo)         Servidor (cierre pasivo)
  FIN_WAIT_1   ──FIN──►
               ◄──ACK──          CLOSE_WAIT   ← acá puede seguir mandando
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
| `CLOSE_WAIT` | el otro cerró, **yo todavía no** (si queda colgado acá, hay un bug: falta un `close()`) |
| `TIME_WAIT` | cerré yo; espero **2×MSL** antes de liberar |
| `LAST_ACK` | mandé mi FIN, espero el último ACK |

**El que hace el cierre activo queda en `TIME_WAIT`.** Dura `2×MSL` para
absorber segmentos retrasados y garantizar que el último ACK llegue: si se
perdiera, el otro retransmite su FIN y este extremo todavía está ahí para
contestarlo.

En Linux el `2×MSL` vale **60 s** y está **fijo en el kernel** (`TCP_TIMEWAIT_LEN`):
no hay sysctl que lo cambie. Ojo con la trampa clásica —
`net.ipv4.tcp_fin_timeout` **no es** el 2MSL, es el timeout de `FIN_WAIT_2`.
La única forma de medirlo sobre la plataforma es cronometrarlo:

```bash
ss -tan | grep -E 'TIME-WAIT|FIN-WAIT|SYN-SENT'    # ver los estados

t0=$(date +%s)                                      # medir el 2MSL
while ss -tan | grep -q TIME-WAIT; do sleep 1; done
echo "TIME_WAIT duro $(( $(date +%s) - t0 )) segundos"
```

> El cronómetro hay que arrancarlo **apenas se cierra la conexión**. Si se
> lanza tarde, mide sólo lo que le queda al socket y da un valor menor.

## Variantes de cierre

| Variante | Cómo |
|---|---|
| **Cierre normal** | `FIN` en los dos sentidos (3 o 4 segmentos) |
| **Cierre abrupto** | **`RST`** — un solo segmento, sin confirmación, se descarta lo que haya en los buffers |
| **Cierre simultáneo** | los dos mandan `FIN` a la vez; ambos pasan por `CLOSING` |

## Puerto cerrado: el RST

Conectarse a un puerto donde no hay proceso escuchando:

```
A → B   SYN
B → A   RST, ACK        ← rechazo inmediato
```

TCP **sí puede avisar por sí mismo** (a diferencia de UDP, que necesita ICMP),
porque el RST es parte del propio protocolo. La aplicación lo ve como
`ConnectionRefusedError`.

---

[← UDP](TP2-02-UDP) · [Siguiente: flujo y congestión →](TP2-04-Flujo-y-congestion)
