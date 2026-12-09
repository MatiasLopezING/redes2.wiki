# 26.c) Sin servidor, estados y pérdida

> *Intentar enviar datos antes de que el server esté corriendo y ver cómo notifica
> esto el stack TCP/IP. Ver con `ss` o `netstat` los estados comparar al usar
> netcat. Ver qué sucede si se agrega pérdida a alguno de los enlaces por los
> cuales pasa el tráfico.*

Son **tres pruebas distintas** en un solo inciso. Conviene tenerlas separadas.

---

## 1 · Enviar a un puerto donde no hay nadie

### Qué pasa, paso a paso

1. El datagrama **sale** y **llega** a la máquina destino.
2. UDP ve que **no hay socket ligado a ese puerto**.
3. **Descarta el datagrama** y le pide a ICMP que avise.
4. Vuelve un **ICMP tipo 3, código 3** — *Destination Unreachable / Port Unreachable*.

### Lo que se capturó

```
1   16.0.0.10  → 16.0.5.130   UDP    Len=38
2   16.0.5.130 → 16.0.0.10    ICMP   Destination unreachable (Port unreachable)
3   16.0.0.10  → 16.0.5.130   UDP    Len=0      ← la marca de fin
4   16.0.5.130 → 16.0.0.10    ICMP   Destination unreachable (Port unreachable)
```

**Dos observaciones que valen el inciso entero:**

**a) El emisor imprimió `enviados 38 bytes` sin ningún error.** `sendto()` **no
falla**. UDP no espera confirmación de nada, así que para la aplicación la
operación salió bien. El aviso vuelve **después y de forma asincrónica**.

**b) Hay un ICMP por cada datagrama.** No uno por "sesión", porque **no hay
sesión**: UDP no tiene estado y cada datagrama se descarta por separado.

El ICMP devuelve adentro la **cabecera IP y la cabecera UDP del datagrama
original** — así el emisor podría saber *cuál* fue rechazado.

### ¿Y la aplicación se entera alguna vez?

**Sólo si el socket hizo `connect()`.** En Linux, un socket UDP conectado
asocia el ICMP a ese socket y el próximo `sendto()` o `recvfrom()` falla con
`ConnectionRefusedError`. Sin `connect()`, el ICMP queda en el kernel y **la
aplicación nunca se entera**.

Nuestro `udp_send.py` no hace `connect()`: por eso no vio nada.

### El contraste con TCP

| | Quién avisa | Cómo |
|---|---|---|
| **UDP** a puerto cerrado | **ICMP** (capa de red) | tipo 3 código 3 |
| **TCP** a puerto cerrado | **el propio TCP** | segmento `RST, ACK` |

UDP **no tiene forma de avisar por sí mismo**: no tiene flags de control. Por
eso el aviso lo da un protocolo de otra capa. Ver [27.f](TP2-12-27f-Puerto-cerrado).

---

## 2 · Los estados en `ss`, y la comparación con netcat

```bash
# con nuestro receptor
python3 udp_recv.py 8000 /tmp/file-out &
ss -u -a -n | grep 8000

# con netcat
nc -u -l 8000 > /dev/null &
ss -u -a -n | grep 8000
```

**Los dos muestran exactamente lo mismo:**

```
UNCONN   0   0   0.0.0.0:8000   0.0.0.0:*
```

| Estado | Significa |
|---|---|
| `UNCONN` | hay un socket UDP ligado a un puerto, esperando |
| *(no hay más)* | **UDP no tiene estados de conexión** |

### Por qué da igual qué programa sea

Porque el estado no es una propiedad del programa sino **del socket**, y un
socket UDP sólo puede estar ligado o no ligado. **No hay nada que establecer,
así que no hay nada que registrar.**

### Y TCP, para comparar

```bash
python3 tcp_recv.py 8000 /tmp/file-out &
ss -t -a -n | grep 8000
```

```
LISTEN   0   1   0.0.0.0:8000   0.0.0.0:*
```

Y durante una conexión aparecen `ESTAB`, `FIN-WAIT-2`, `CLOSE-WAIT`,
`TIME-WAIT`… toda una máquina de estados, que es justo lo que se explora en el
[27.e](TP2-11-27e-Estados-TCP).

> **La conclusión del inciso:** la tabla de estados del sistema operativo es el
> reflejo directo de si el protocolo es orientado a conexión o no.

---

## 3 · Agregar pérdida al enlace

```bash
tc qdisc add dev eth0 root netem loss 30%
```

`netem` es la disciplina de cola de Linux que emula condiciones de red: retardo,
pérdida, duplicación, reordenamiento. Acá descarta el 30 % de lo que sale por
`eth0` de n34.

### Lo que se midió

| | |
|---|---|
| Archivo | 102 400 bytes (100 datagramas de 1024) |
| El emisor reportó | `enviados 102400 bytes` |
| El receptor escribió | **76 800 bytes** = 75 de los 100 datagramas |
| SHA-256 | **distinto** |

**UDP no reaccionó de ninguna manera.** No hay retransmisión, no hay detección,
no hay reordenamiento. El archivo llegó **mutilado y sin aviso**, y los dos
extremos terminaron convencidos de que todo salió bien.

> **Por qué 75 y no 70:** `netem` descarta con probabilidad 30 % **paquete a
> paquete**. 75 de 100 es una muestra, no una garantía.

### La fragilidad que quedó a la vista

En esa corrida **el datagrama de fin sobrevivió**, por azar. Si se hubiera
perdido —tenía un 30 % de probabilidad— el receptor se habría quedado en
`recvfrom()` **para siempre**.

### El contraste con TCP

Con **20 %** de pérdida, TCP entregó el archivo **con el hash idéntico**
(ver [27.h](TP2-14-27h-Control-de-congestion)). Tardó 250 veces más, pero
entregó el archivo exacto.

> **En una sola prueba, para qué sirve una capa de transporte confiable.**

---

## Si preguntan

- *"¿Cómo harían UDP confiable?"* → Numerando los datagramas, con ACK y
  retransmisión por timeout. Es decir, reimplementando TCP arriba de UDP. Es
  exactamente lo que hace **QUIC**, y lo hace en espacio de usuario para poder
  evolucionar sin esperar al kernel.
- *"¿Por qué alguien usaría UDP entonces?"* → Cuando retransmitir no sirve: en
  **VoIP y streaming** un paquete viejo ya no vale, mejor perderlo que esperarlo.
  En **DNS** una pregunta y una respuesta son más baratas que un handshake. En
  **DHCP** todavía no hay IP, así que no puede haber conexión.

---

[← 26.b netcat](TP2-04-26b-netcat-UDP) · [Siguiente: 26.d el datagrama →](TP2-06-26d-Datagrama-UDP)
