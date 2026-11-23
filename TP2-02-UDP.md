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

## Cuándo conviene UDP igual

- **DNS** — una pregunta, una respuesta; retransmitir es más barato que un handshake.
- **Streaming y VoIP** — un paquete viejo no sirve; mejor perderlo que esperarlo.
- **Juegos en red** — la posición de hace 200 ms no interesa.
- **DHCP** — todavía no hay IP, así que no puede haber conexión.

---

[← UDP vs TCP](TP2-01-UDP-vs-TCP) · [Siguiente: la sesión TCP →](TP2-03-TCP-la-sesion)
