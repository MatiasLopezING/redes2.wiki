# Sockets, nuestros programas y netcat

## La API de sockets en dos columnas

```
            UDP                              TCP
  ──────────────────────────   ──────────────────────────────────
  socket(AF_INET,SOCK_DGRAM)   socket(AF_INET,SOCK_STREAM)

  servidor:                    servidor:
    bind()                       bind()
    recvfrom()                   listen()
                                 accept()      ← bloquea hasta que llega un SYN
                                 recv()

  cliente:                     cliente:
    sendto()                     connect()     ← dispara el handshake
                                 sendall()
                                 shutdown()    ← manda el FIN
```

**La diferencia de fondo:** en UDP el socket es un buzón; en TCP es un
**extremo de conexión**. Por eso TCP necesita `connect()`/`accept()` y UDP no.

## Nuestros cuatro programas

Viven en [`tp3/src/`](https://github.com/MatiasLopezING/redes2). Python 3, sin
dependencias.

| Programa | Punto | Corre en |
|---|---|---|
| `udp_send.py` / `udp_recv.py` | 26.a | n34 → n33 |
| `tcp_send.py` / `tcp_recv.py` | 27.a | n34 → n33 |

### Las tres decisiones de diseño

**1. UDP: datagrama vacío como fin de archivo.**
UDP no tiene cierre, así que el EOF hay que inventarlo a nivel aplicación.
En TCP no hace falta: el FIN hace que `recv()` devuelva vacío.

**2. TCP: `shutdown(SHUT_WR)` en lugar de solo `close()`.**
Envía el **FIN** y deja la conexión en **medio cierre** — este extremo ya no
manda pero sigue pudiendo recibir. Es lo que:
- hace que interopere con `nc -N`;
- permite observar `FIN_WAIT_2` de un lado y `CLOSE_WAIT` del otro.

**3. TCP: el modo `--lento`.**
`SO_RCVBUF` chico + demora entre lecturas ≈ **10 KB/s**. La aplicación no
consume, el buffer se llena, la ventana cae a 0 y aparece el `ZeroWindow`.
Es la forma de forzar el **control de flujo** a voluntad.

```python
# el corazón del receptor TCP
while True:
    bloque = c.recv(4096)
    if not bloque:        # ← esto ES el FIN
        break
    f.write(bloque)
```

## netcat: el mismo protocolo, otra implementación

```bash
# TCP
nc -N -l 8000 > /tmp/file-out          # servidor
cat /tmp/file-in | nc -N <IP> 8000     # cliente

# UDP
nc -u -l 8000 > /tmp/file-out          # servidor
cat /tmp/file-in | nc -u <IP> 8000     # cliente
```

| Flag | Qué hace |
|---|---|
| `-l` | modo escucha (servidor) |
| `-u` | usar UDP en vez de TCP |
| `-N` | **cerrar la mitad de escritura (FIN) al terminar la entrada** |

### Por qué interoperan con nuestros programas

> Ninguno de los dos define un protocolo de aplicación propio: los dos escriben
> y leen **un flujo de bytes TCP puro**. Por eso son intercambiables en
> cualquier combinación.

Lo único que hay que coordinar es **quién cierra y cuándo**. `tcp_send.py` hace
`shutdown(SHUT_WR)` y `nc -N` cierra su mitad de escritura: ambos producen el
mismo FIN. **Sin ese FIN el receptor queda bloqueado en `recv()` para siempre**,
porque no tiene forma de saber que el archivo terminó.

Eso es, en una frase, la diferencia entre un *stream* y un *mensaje*: TCP te da
bytes, no te dice dónde empieza y termina "una cosa". Delimitarlos es trabajo
de la aplicación — con un FIN, con una longitud al principio, o con un
separador.

## Herramientas de diagnóstico

```bash
ss -tan                    # conexiones TCP y sus estados
ss -tulnp                  # qué servicios escuchan (TCP y UDP) y qué proceso
ss -u -a -n                # sockets UDP (solo UNCONN: no hay estados)

tcpdump -ni eth0 'tcp port 8000' -w captura.pcap
tcpdump -ni any 'icmp[icmptype] == 3'     # port/protocol unreachable
```

Dentro de CORE, todo va precedido de `vcmd`:

```bash
vcmd -c /tmp/pycore.*/n33 -- ss -tan
```

## Servicios de prueba del `inetd`

| Servicio | Puerto | Qué hace |
|---|---|---|
| **echo** | 7 | devuelve todo lo que recibe |
| **discard** | 9 | lee y tira todo, no responde nada |
| **daytime** | 13 | devuelve la hora y cierra |
| **chargen** | 19 | genera caracteres sin parar |

Sirven para estudiar TCP sin ruido de aplicación: con `discard` ves solo el
flujo en un sentido; con `echo`, los dos.

---

[← Conceptos base](TP2-01-Conceptos-base) · [Siguiente: 26.a Programas UDP →](TP2-03-26a-Programas-UDP)
