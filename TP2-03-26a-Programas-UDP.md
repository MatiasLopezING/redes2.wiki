# 26.a) Programas UDP de envío y recepción

> *Programar en el lenguaje de su elección mediante la API socket un programa UDP
> que pueda enviar un archivo y luego otro programa que pueda recibirlo. Correrlo
> desde el host n34 y enviar información hacia el n33.*

## Qué hay que resolver, en realidad

Mandar bytes por UDP son tres llamadas y se acabó. El inciso parece trivial, y
el punto está escondido: **¿cómo sabe el receptor que el archivo terminó?**

En TCP eso viene gratis. En UDP **hay que inventarlo**, y justificarlo.

## Los programas, línea por línea

```python
# emisor — udp_send.py
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
with open(ruta, "rb") as f:
    while (bloque := f.read(1024)):
        s.sendto(bloque, (ip, puerto))
s.sendto(b"", (ip, puerto))          # ← la marca de fin
```

```python
# receptor — udp_recv.py
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("", puerto))
while True:
    datos, origen = s.recvfrom(2048)
    if not datos:                     # ← llegó la marca de fin
        break
    f.write(datos)
```

**No hay `connect()`, ni `listen()`, ni `accept()`.** El socket UDP es un buzón
ligado a un puerto, no un extremo de conexión: no hay nada que establecer.

| | UDP | TCP |
|---|---|---|
| Tipo de socket | `SOCK_DGRAM` | `SOCK_STREAM` |
| El servidor hace | `bind()` → `recvfrom()` | `bind()` → `listen()` → `accept()` → `recv()` |
| El cliente hace | `sendto()` | `connect()` → `sendall()` → `shutdown()` |

## El criterio de fin de archivo

> **UDP no tiene fin de flujo.** Cada datagrama es independiente, no hay FIN y
> el receptor no tiene forma de distinguir *"todavía no llegó nada"* de
> *"no va a llegar nada más"*.

Elegimos un **datagrama de longitud cero**. El receptor lo reconoce porque
`recvfrom()` devuelve una cadena vacía (`b''`).

**Hay que poder defender la elección**, porque no es la única:

| Alternativa | Por qué no |
|---|---|
| **Timeout** — si no llega nada en N segundos, terminar | Hay que elegir N. Corto, corta transferencias lentas; largo, hace esperar de gusto. No es determinístico. |
| **Longitud al principio** — primer datagrama con el tamaño total | Funciona, pero si ese datagrama se pierde no hay transferencia. |
| **String mágico** — un `"FIN"` al final | Falla si el archivo contiene ese texto. Hay que escapar. |
| **Datagrama vacío** ✅ | Determinístico y no colisiona con el contenido: un archivo nunca produce un datagrama de 0 bytes en el medio. |

### Su debilidad, que hay que admitir

**Si el datagrama de fin se pierde, el receptor queda bloqueado en `recvfrom()`
para siempre.** Lo vimos pasar: en la prueba con pérdida del
[26.c](TP2-05-26c-Sin-servidor-estados-y-perdida) sobrevivió de casualidad.

Una marca de fin **sin ACK ni timeout no es confiable**. Hacerla confiable
significaría numerar, confirmar y retransmitir — es decir, **reimplementar TCP
en la aplicación**. Que es literalmente lo que hace **QUIC**.

## Lo que se midió

| | |
|---|---|
| Archivo | 102 400 bytes (100 datagramas de 1024) |
| Enviados | 102 400 |
| Recibidos | 102 400 |
| SHA-256 | **coincidente** |

Sin pérdida en el enlace, UDP entrega perfecto. El problema no es que pierda
siempre: es que **cuando pierde, no avisa**.

## Si preguntan

- *"¿Por qué bloques de 1024?"* → Entra cómodo en la MTU de 1500 sin fragmentar.
  Un datagrama UDP mayor a la MTU se fragmenta en IP, y **si se pierde un
  fragmento se pierde el datagrama entero**.
- *"¿Llegan en orden?"* → No hay garantía. Se escriben **en orden de llegada**,
  no de envío. En nuestra topología llegaron ordenados porque hay un solo
  camino, pero no es algo con lo que se pueda contar.

---

[← Sockets y netcat](TP2-02-Sockets-y-netcat) · [Siguiente: 26.b netcat →](TP2-04-26b-netcat-UDP)
