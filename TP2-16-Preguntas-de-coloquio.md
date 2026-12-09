# Preguntas de coloquio — Capa de Transporte

Lo que pueden preguntar, con la respuesta corta. Si una respuesta no se entiende,
el link lleva al desarrollo.

## Generales

**¿Qué agrega la capa de transporte sobre la de red?**
IP deja el paquete **en una máquina**; transporte lo deja **en un proceso**, y
decide con qué garantías. El mecanismo es la **multiplexación por puerto**.

**¿Qué es UDP, en una frase?**
**IP + puertos + un checksum.** Ocho bytes. Nada más.

**¿Por qué sigue existiendo UDP si TCP es mejor?**
Porque TCP no es mejor, es **distinto**. Todo lo que agrega se paga en estado,
memoria y retardo. Cuando retransmitir no sirve —VoIP, streaming, juegos— o
cuando el intercambio es una pregunta y una respuesta —DNS—, UDP gana.

**¿Qué asumen de la capa de red?**
Los dos asumen **nada**: IP es *best effort*. UDP le pasa ese modelo a la
aplicación; TCP construye confiabilidad encima.

**¿Cómo sabe IP si lo de adentro es TCP o UDP?**
El campo **`Protocol`** (IPv4) o **`Next Header`** (IPv6): **6** es TCP, **17**
UDP, 1 ICMP, 58 ICMPv6, 41 IPv6 encapsulado.

**¿Dos aplicaciones pueden usar el puerto 8000 a la vez?**
Sí, si una es TCP y la otra UDP: son **espacios de puertos distintos**.

## UDP

**¿Cómo sabe el receptor que terminó el archivo?** → [26.a](TP2-03-26a-Programas-UDP)
**No lo sabe.** Hay que inventar la señal a nivel aplicación. Nosotros usamos un
**datagrama de longitud cero**.

**¿Y si esa marca se pierde?**
El receptor queda bloqueado **para siempre**. Una marca de fin sin ACK ni
timeout **no es confiable**.

**¿Qué pasa si mandás a un puerto donde no hay nadie?** → [26.c](TP2-05-26c-Sin-servidor-estados-y-perdida)
Vuelve un **ICMP tipo 3 código 3** (*Port Unreachable*), **uno por cada
datagrama**. Y **`sendto()` no falla**: para la aplicación salió todo bien.

**¿La aplicación se entera?**
Sólo si el socket hizo **`connect()`**. Si no, el ICMP queda en el kernel.

**¿Qué estados muestra `ss` para UDP?**
Sólo **`UNCONN`**. No hay estados de conexión porque **no hay conexión**.

**¿Cuánto mide el datagrama UDP más chico?** → [26.d](TP2-06-26d-Datagrama-UDP)
**8 bytes**, sólo el encabezado.

**El campo `Length` de UDP, ¿qué cuenta?**
**Encabezado + datos.** 24 bytes de datos → `Length = 32`.

**¿El checksum de UDP es obligatorio?**
En IPv4 **no**; en IPv6 **sí**, porque IPv6 eliminó el checksum de cabecera.

## TCP — la sesión

**¿Por qué el handshake son 3 y no 4?** → [27.a](TP2-07-27a-Programas-TCP)
Porque el que recibe el SYN quiere abrir en los dos sentidos a la vez y
**combina su SYN con el ACK**.

**¿Por qué el ISN es aleatorio?**
Para que no se puedan **adivinar los números de secuencia** e inyectar segmentos
en una conexión ajena, y para que segmentos viejos no se acepten como válidos.

**Si no me dan el ISN, ¿cómo lo saco?**
Del SYN+ACK: **`ISN = Ack − 1`**.

**¿El FIN consume número de secuencia?**
**Sí**, igual que el SYN. Un **ACK puro no consume ninguno**.
Prueba: 200 000 bytes → FIN en 200 001 → `Ack=200002`.

**¿Con cuántos segmentos se cierra una conexión?** → [27.e](TP2-11-27e-Estados-TCP)
Son **4 acciones** pero normalmente viajan en **3 segmentos**, porque el que
recibe el primer FIN junta su ACK con su propio FIN.

**¿En qué estado queda el que cierra activamente?**
En **`TIME_WAIT`**, durante **2×MSL**.

**¿Para qué sirve el `TIME_WAIT`?**
Para poder **retransmitir el último ACK** si se pierde, y para **absorber
segmentos retrasados** de la conexión vieja.

**¿Cuánto vale el 2MSL en Linux?**
**60 s**, fijos en el kernel (`TCP_TIMEWAIT_LEN`). **No se configura por
sysctl.** ⚠️ `tcp_fin_timeout` **no es** el 2MSL: es el timeout de `FIN_WAIT_2`.

**¿Qué es el medio cierre?**
`shutdown(SHUT_WR)`: cierro **mi escritura** y sigo pudiendo recibir. Es lo que
permite ver `FIN_WAIT_2` de un lado y `CLOSE_WAIT` del otro.

**Si un socket queda clavado en `CLOSE_WAIT`, ¿qué pasa?**
Es un **bug de la aplicación**: falta un `close()`.

## TCP — puerto cerrado

**¿Cómo avisa TCP que el puerto está cerrado?** → [27.f](TP2-12-27f-Puerto-cerrado)
Con un segmento **`RST, ACK`**, en el acto. La aplicación lo ve como
`Connection refused`.

**¿Por qué TCP usa RST y UDP necesita ICMP?**
Porque TCP **tiene flags de control** y puede expresar el rechazo dentro del
protocolo. UDP sólo tiene puertos, longitud y checksum: **no tiene cómo
decirlo**.

**¿Qué diferencia hay entre puerto cerrado y puerto filtrado?**
**Cerrado** → `RST`, error inmediato. **Filtrado** (firewall en `DROP`) →
silencio, el cliente queda en **`SYN_SENT`**.

## TCP — flujo y congestión

**¿Cuál es la diferencia entre control de flujo y de congestión?** → [27.g](TP2-13-27g-Control-de-flujo)
**Flujo protege al receptor** (`rwnd`, lo anuncia él en el campo `Window`).
**Congestión protege a la red** (`cwnd`, lo infiere el emisor de las pérdidas).
El emisor manda **`min(cwnd, rwnd)`**.

**¿El campo `Window` lleva `cwnd`?**
**Nunca.** Lleva `rwnd`. `cwnd` no viaja en ningún encabezado.

**¿Cómo se calcula `rwnd`?**
`buffer − bytes recibidos y no leídos por la aplicación`.

**¿El ACK avanza aunque la aplicación no lea?**
**Sí.** TCP confirma lo que entró al **buffer del kernel**, no lo que la
aplicación consumió.

**¿Qué es el ZeroWindowProbe y por qué existe?**
Segmentos de 1 byte que preguntan si ya hay lugar. Existen para evitar un
**deadlock**: si el `Window Update` se perdiera y el emisor esperara pasivo,
nadie hablaría más.

**¿Hasta cuánto llega la ventana?**
El campo son **16 bits** → 65 535. Más que eso requiere **Window Scale**,
negociada **sólo en el handshake**.

**¿Qué pasa si agregás pérdida al enlace?** → [27.h](TP2-14-27h-Control-de-congestion)
Se activa el **control de congestión**, no el de flujo: el receptor sigue
leyendo a full y no baja su ventana.

**¿Cómo detecta el emisor la congestión?**
**3 ACK duplicados** → Fast Retransmit, `cwnd` a la mitad.
**Timeout** → `cwnd = 1` y vuelta a Slow Start.

**¿Por qué la reacción es distinta?**
3 ACK duplicados significan que **algo sigue llegando**: la red está
congestionada pero viva. Un timeout significa que **no llega nada**.

**Dado un gráfico de `cwnd`, ¿cómo sé qué control actúa?**
**Toda caída = congestión. Toda meseta sin pérdida previa = flujo**, y la meseta
**es** el valor de `rwnd`.

**¿Con 5 % de pérdida cuánto se demora más?**
**Nada apreciable.** Con RTT de 0,17 ms el Fast Retransmit repara antes de que
venza ningún timer. El costo fue **151 segmentos en lugar de 139**. La penalidad
temporal aparece al 20 %, cuando vencen RTO de **200 ms**.

## Las comparaciones que más caen

| Pregunta | Respuesta en una línea |
|---|---|
| Puerto cerrado: UDP vs TCP | ICMP 3/3 (capa de red) vs `RST,ACK` (el propio TCP) |
| Fin de archivo: UDP vs TCP | convención de la aplicación vs el FIN del protocolo |
| Pérdida 20–30 %: UDP vs TCP | archivo **corrupto y sin aviso** vs archivo **exacto, 250× más lento** |
| Estados en `ss`: UDP vs TCP | sólo `UNCONN` vs máquina de estados completa |
| `rwnd` vs `cwnd` | lo anuncia el receptor vs lo infiere el emisor |
| 3 ACK duplicados vs timeout | `cwnd/2` vs `cwnd=1` |

---

[← Errores y trampas](TP2-15-Errores-y-trampas) · [Volver al inicio](Home)
