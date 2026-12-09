# Los errores que cometimos y las trampas de la herramienta

Lo que salió mal de verdad, por qué, y cómo nos dimos cuenta. Son los que más
sirven para no repetirlos.

## 1 · Medir la duración con `time` sobre el emisor

**El error.** Para el [27.g](TP2-13-27g-Control-de-flujo) cronometramos el
programa emisor. Dio **0,041 s** — un número que contradecía todo lo demás.

**Por qué.** El buffer de envío del socket (`SO_SNDBUF`) son unos **4 MB**. Con
un archivo de 200 000 bytes, `sendall()` los copia al kernel y **retorna al
instante**. El programa termina mientras la transferencia recién empieza.

> **El control de flujo frena al TCP del emisor, no a su aplicación.**

**Cómo se arregla.** La duración se lee **de la captura**, o se mide en el
receptor, que es donde la transferencia efectivamente termina.

## 2 · Mirar el gráfico de Wireshark en el sentido equivocado

**El error.** El gráfico *Window Scaling* salía **plano**, como si no pasara nada.

**Por qué.** Estábamos viendo el sentido **n33 → n34**, que sólo lleva ACK. La
barra de estado decía `→ 279 pkts, 0 bytes`.

**Cómo se arregla.** Botón **`Switch Direction`**. El sentido correcto es **el
que lleva bytes**: la barra tiene que decir `N pkts, 2xx kB`.

## 3 · Lanzar `inetd` en la VM en vez de en el nodo

**El error.** Levantamos el `inetd` del [27.c](TP2-09-27c-inetd) en una terminal
de la máquina virtual. Sólo quedó escuchando el puerto 7, y desde n33 no se
llegaba a nada.

**Por qué.** Cada nodo de CORE es un ***network namespace* independiente**. Un
demonio lanzado en la VM escucha en las interfaces de la VM.

**Y de regalo:** el `apt install` que probamos **dentro del nodo** falló entero
—el namespace no resuelve DNS— y encima era innecesario: `inetutils-inetd` ya
estaba instalado.

## 4 · Escribir la configuración en `/tmp`

**El error.** `cat > /tmp/inetd.conf` desde el nodo: **`Permiso denegado`**.
Y peor: la prueba *pareció* funcionar, porque el archivo que la VM había creado
antes seguía ahí.

**Por qué.** En CORE los nodos **comparten el sistema de archivos** pero **no la
red**. `/tmp` está montado desde la VM y no es escribible desde el namespace.

**Cómo se arregla.** Escribirla en el directorio de trabajo del propio nodo
(`/tmp/pycore.<id>/n34.conf`) y lanzarla con `inetd "$PWD/inetd.conf"`.

> Es la asimetría de CORE en una frase: **filesystem compartido, red separada.**

## 5 · Arrancar el cronómetro del 2MSL tarde

**El error.** El bucle que mide el `TIME_WAIT` dio **1 segundo**.

**Por qué.** Lo lanzamos cuando el socket ya llevaba ~55 s en `TIME_WAIT`. Midió
sólo la cola.

**Cómo se arregla.** Encadenar la transferencia y el cronómetro **en la misma
línea**, sin hueco:

```bash
python3 tcp_send.py ... ; t0=$(date +%s); while ss -tan | grep -q TIME-WAIT; do sleep 1; done; echo $(( $(date +%s) - t0 ))
```

Y no cortarlo: **son 60 s de silencio, y ese silencio es el resultado.**

---

## Trampas de Wireshark

| Síntoma | Causa | Solución |
|---|---|---|
| `Statistics → TCP Stream Graphs` en **gris** | no hay ningún paquete TCP seleccionado | hacer clic en una fila TCP primero |
| El gráfico es **una línea plana** | estás en **el sentido sin datos** | `Switch Direction` |
| `[TCP Previous segment not captured]` sin pérdida configurada | **se lo perdió Wireshark**, no la red | no confundir artefactos de captura con pérdidas reales |
| El `ZeroWindow` no aparece | la captura arrancó **después** de la transferencia | arrancar Wireshark **antes** de lanzar los programas |
| No se encuentra la interfaz | el nombre `veth…` **cambia en cada sesión** de CORE | botón derecho sobre el nodo → Wireshark → `eth0` |

### Filtros que usamos

```
udp || icmp                                             → 26.c, el Port Unreachable
udp.port == 8000                                        → 26.d, el datagrama
tcp.port == 8000                                        → 27.a, la sesión completa
tcp.port == 7 || tcp.port == 9                          → 27.d, discard y echo
tcp.analysis.zero_window || tcp.analysis.window_update  → 27.g, control de flujo
tcp.analysis.flags                                      → 27.h, retransmisiones
```

## Higiene entre pruebas

El error más probable de todos es **arrastrar estado de la prueba anterior**:

```bash
tc qdisc del dev eth0 root                      # sacar el netem
iptables -D INPUT -p tcp --dport 8000 -j DROP   # sacar la regla
pkill -f _recv.py ; pkill -x nc                 # matar lo que quedó vivo
```

Un `netem` olvidado hace que la prueba siguiente dé lentísima sin motivo
aparente, y una regla de `iptables` olvidada hace que nada conecte.

---

[← 27.h congestión](TP2-14-27h-Control-de-congestion) · [Siguiente: preguntas de coloquio →](TP2-16-Preguntas-de-coloquio)
