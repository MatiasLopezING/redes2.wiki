# 27.c) `inetd`, el super servidor

> *En el nodo n34 levantar con el super daemon `inetd` algunos servicios extras,
> como tcp echo, discard y otros. Chequear los servicios TCP y UDP activos.*

## Qué problema resuelve

Antes de `inetd`, cada servicio de red era **un demonio corriendo todo el
tiempo**, ocupando memoria aunque nadie lo usara. En una máquina con veinte
servicios, veinte procesos dormidos.

`inetd` invierte el modelo: **un solo proceso escucha en todos los puertos** y,
cuando llega una conexión, decide qué hacer.

| | Qué hace |
|---|---|
| **Servicio interno** (`echo`, `discard`, `daytime`, `chargen`) | lo atiende **él mismo**, sin lanzar nada |
| **Servicio externo** (ftp, telnet…) | **lanza el binario bajo demanda** y le pasa el socket |

Por eso se llama *super servidor*: es el portero de todos los servicios.

## El archivo de configuración

```
echo     stream tcp nowait root internal
echo     dgram  udp wait   root internal
discard  stream tcp nowait root internal
discard  dgram  udp wait   root internal
daytime  stream tcp nowait root internal
daytime  dgram  udp wait   root internal
```

| Columna | Qué significa |
|---|---|
| `echo` | **nombre del servicio** — el puerto sale de `/etc/services` |
| `stream` / `dgram` | TCP o UDP |
| `nowait` / `wait` | ver abajo |
| `root` | con qué usuario se atiende |
| `internal` | lo atiende `inetd` mismo, no hay binario externo |

### `nowait` vs `wait`

- **`nowait` (TCP):** `inetd` acepta la conexión y **sigue escuchando**
  inmediatamente. Puede atender varias conexiones a la vez.
- **`wait` (UDP):** como no hay conexión que aceptar, `inetd` le **entrega el
  socket** al manejador y **espera** a que termine antes de volver a escuchar.

Esa diferencia es consecuencia directa de que TCP sea orientado a conexión y UDP
no.

### Dónde sale el puerto

De **`/etc/services`**, que mapea nombre → puerto/protocolo:

```
echo     7/tcp
echo     7/udp
discard  9/tcp
daytime 13/tcp
```

`inetd.conf` nombra los servicios **por nombre**, no por número.

## Cómo se levanta y se comprueba

```bash
inetd "$PWD/inetd.conf"
ss -atunp | grep -E ':7 |:9 |:13 '
```

```
udp  UNCONN  0.0.0.0:7    users:(("inetd",pid=60,fd=8))
udp  UNCONN  0.0.0.0:9    users:(("inetd",pid=60,fd=10))
udp  UNCONN  0.0.0.0:13   users:(("inetd",pid=60,fd=12))
tcp  LISTEN  0.0.0.0:7    users:(("inetd",pid=60,fd=7))
tcp  LISTEN  0.0.0.0:9    users:(("inetd",pid=60,fd=9))
tcp  LISTEN  0.0.0.0:13   users:(("inetd",pid=60,fd=11))
```

> **La evidencia está en el `pid`: los seis sockets son del MISMO proceso
> (`pid=60`), cada uno con su descriptor de archivo distinto.** Eso es,
> literalmente, un super servidor.

Y se ve también que **TCP y UDP son espacios de puertos separados**: el puerto 7
aparece dos veces, una en cada protocolo, y no hay conflicto.

## ⚠️ Dos trampas de CORE

**1. Hay que levantarlo DENTRO del nodo.** Cada nodo de CORE es un
***network namespace* independiente**. Un `inetd` lanzado en la máquina virtual
escucha en las interfaces **de la VM**, no en las de n34, y desde n33 no se
llega a nada.

**2. La configuración no va en `/tmp`.** Ese directorio está **compartido con la
VM** y no es escribible desde el namespace del nodo (`Permiso denegado`). Hay
que escribirla en el **directorio de trabajo del propio nodo**,
`/tmp/pycore.<id>/n34.conf`, y lanzarla con la ruta completa.

> Los nodos de CORE **comparten el sistema de archivos** pero **no la red**. Esa
> asimetría explica las dos trampas de una sola vez.

## Si preguntan

- *"¿Sigue usándose `inetd`?"* → Poco. Hoy **systemd socket activation** hace lo
  mismo con mejor integración, y `xinetd` fue el reemplazo intermedio. Pero la
  idea —escuchar centralizado y lanzar bajo demanda— es la misma.
- *"¿Para qué sirven `echo` y `discard`?"* → Para **estudiar TCP sin ruido de
  aplicación**. Con `discard` ves el flujo en un solo sentido; con `echo`, en los
  dos. Es exactamente lo que explota el [27.d](TP2-10-27d-discard-y-echo).

---

[← 27.b netcat](TP2-08-27b-netcat-TCP) · [Siguiente: 27.d discard y echo →](TP2-10-27d-discard-y-echo)
