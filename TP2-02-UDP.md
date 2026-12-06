# UDP: lo mínimo que se puede hacer

UDP agrega a IP solamente tres cosas: **puertos**, una **longitud** y un
**checksum**. Ocho bytes. No hay conexión, no hay estado, no hay memoria.

## Qué significa "sin conexión"

No hay handshake ni cierre. El primer datagrama sale de una; si el receptor no
está, nadie se entera hasta que vuelve un ICMP.

```
socket()  →  sendto()  →  (nada más)
socket()  →  bind()    →  recvfrom()
```

Comparado con TCP, **no existen** `connect()`, `listen()` ni `accept()`:
no hay nada que establecer.

## El problema del fin de archivo

> **UDP no tiene fin de flujo.** El receptor no tiene forma de saber que no
> viene nada más: cada datagrama es independiente y no hay FIN.

En TCP, el FIN hace que `recv()` devuelva vacío y eso **es** la señal. En UDP
hay que **inventarla a nivel aplicación**. En nuestros programas se usa un
**datagrama de longitud cero** como marca de fin:

```python
# emisor
s.sendto(b"", (ip, puerto))        # EOF

# receptor
datos, origen = s.recvfrom(2048)
if not datos: break                # llegó el EOF
```

Es una decisión de diseño que hay que justificar: cualquier otra convención
(un string mágico, un encabezado con la longitud total, un timeout) sería
igual de válida. Lo importante es que **UDP no te la da hecha**.

## Enviar sin servidor: el Port Unreachable

Si se manda un datagrama a un puerto donde nadie escucha:

1. El datagrama **llega** a la máquina destino.
2. UDP ve que no hay socket ligado a ese puerto.
3. **Descarta el datagrama** y le pide a ICMP que avise.
4. Vuelve un **ICMP tipo 3 código 3** — *Destination Unreachable / Port Unreachable*.
5. El emisor recibe ese ICMP en el socket; el próximo `sendto()` o `recvfrom()`
   puede fallar con `ConnectionRefusedError` (en Linux, si el socket hizo `connect()`).

```bash
# ver el ICMP
tcpdump -ni any 'icmp and icmp[icmptype] == 3'
```

> **Detalle para el informe:** el `sendto()` del primer datagrama **no falla**.
> UDP no espera confirmación de nada, así que la aplicación cree que envió bien.
> El error, si aparece, llega **de forma asincrónica y tarde**.

## Qué se ve en `ss` / `netstat`

```bash
ss -u -a -n
```

| Estado | Significa |
|---|---|
| `UNCONN` | hay un socket UDP ligado a un puerto, esperando |
| *(nada más)* | **UDP no tiene estados de conexión** |

Esa es la diferencia visible más grande contra TCP, que muestra
`ESTAB`, `TIME_WAIT`, `FIN_WAIT2` y compañía.

## Qué pasa si se agrega pérdida al enlace

**Nada: UDP no reacciona.** Los datagramas perdidos simplemente no llegan.

- El archivo transferido llega **incompleto o corrupto**, y nadie avisa.
- No hay retransmisión, no hay detección, no hay reordenamiento.
- Si los datagramas llegan **desordenados**, se escriben desordenados.

Esto es exactamente lo contrario de lo que pasa en TCP con la misma pérdida
(ver [Flujo y congestión](TP2-04-Flujo-y-congestion)): ahí el archivo llega
**íntegro igual**, y la pérdida se paga en tiempo.

> **La conclusión del punto 26.c:** transferir un archivo con UDP "a secas"
> solo funciona en una red sin pérdidas. Para hacerlo bien habría que
> reimplementar a mano numeración, ACK y retransmisión — es decir, reinventar
> TCP en la aplicación. Que es, literalmente, lo que hace QUIC.

## Lo que se midió en la topología

Transferencias de n34 a n33 al puerto 8000 con `udp_send.py` / `udp_recv.py`.

### El datagrama, campo por campo

Un datagrama con **24 bytes de datos**, abierto en Wireshark:

| Capa | Campo | Valor |
|---|---|---|
| Ethernet | frame on wire | 66 bytes |
| IPv4 | Total Length | 52 |
| IPv4 | Protocol | **17** (UDP) |
| UDP | Source / Destination Port | 55105 → 8000 |
| UDP | **Length** | **32** |
| UDP | Checksum | `0x2c8c` |
| — | Data | 24 bytes |

La cuenta cierra sola, y saber rehacerla **es** entender la encapsulación:

```
24 (datos)  +  8 (cabecera UDP)  =  32    ← campo Length de UDP
32          + 20 (cabecera IP)   =  52    ← Total Length de IP
52          + 14 (Ethernet)      =  66    ← frame on wire
```

> El `Length` de UDP cuenta **la cabecera más los datos**, no sólo los datos.
> Es el error clásico en el parcial.

El datagrama de fin de archivo aparece como `Len=0` y mide **42 bytes**
de frame: 14 + 20 + 8, sin un solo byte de datos.

### Enviar a un puerto sin servidor

38 bytes a un puerto donde nadie escucha:

```
1   16.0.0.10  → 16.0.5.130   UDP    Len=38
2   16.0.5.130 → 16.0.0.10    ICMP   Destination unreachable (Port unreachable)
3   16.0.0.10  → 16.0.5.130   UDP    Len=0      ← la marca de EOF
4   16.0.5.130 → 16.0.0.10    ICMP   Destination unreachable (Port unreachable)
```

`Type: 3` / `Code: 3`, y **un ICMP por cada datagrama**: como UDP no tiene
estado, cada uno se descarta por su cuenta. El ICMP devuelve adentro la
cabecera IP y la UDP del datagrama original, que es como el emisor sabría
cuál se perdió.

Lo importante: el emisor imprimió `enviados 38 bytes` **sin error ninguno**.
`sendto()` no falla.

### Pérdida en el enlace

`tc qdisc add dev eth0 root netem loss 30%` en n34, archivo de 102 400 bytes
(100 datagramas de 1024):

| | |
|---|---|
| Enviados | 102 400 bytes — el emisor no reporta nada raro |
| Recibidos | **76 800 bytes** = 75 de los 100 datagramas |
| SHA-256 | **distinto** |

El archivo llegó **mutilado y sin aviso**. El contraste con TCP al 20 % de
pérdida es total: ahí el hash coincide
(ver [Pruebas TCP medidas](TP2-06-Pruebas-TCP-medidas)).

> **La fragilidad del diseño:** en esta corrida el datagrama de EOF sobrevivió.
> Si se hubiera perdido, el receptor se quedaba en `recvfrom()` **para siempre**.
> Una marca de fin sin ACK ni timeout no es confiable — otra cosa más que TCP
> da hecha.

## Cuándo conviene UDP igual

- **DNS** — una pregunta, una respuesta; retransmitir es más barato que un handshake.
- **Streaming y VoIP** — un paquete viejo no sirve; mejor perderlo que esperarlo.
- **Juegos en red** — la posición de hace 200 ms no interesa.
- **DHCP** — todavía no hay IP, así que no puede haber conexión.

---

[← UDP vs TCP](TP2-01-UDP-vs-TCP) · [Siguiente: la sesión TCP →](TP2-03-TCP-la-sesion)
