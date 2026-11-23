# Preguntas de coloquio

Lo que nos parece más probable que pregunten, con la respuesta corta. Si una respuesta no
la entendés, el link te lleva a la explicación larga.

## Sobre el direccionamiento

**¿Por qué asignaron de mayor a menor?**
Para que cada bloque quede alineado a su propio tamaño y no queden huecos donde ya no entra
un bloque grande. → [VLSM](TP1-02-Direccionamiento-VLSM)

**¿Por qué `/30` en los enlaces punto a punto?**
Porque solo hacen falta 2 direcciones útiles, y `/30` da exactamente eso: 4 direcciones
menos la de red y la de broadcast. Es lo más chico que sirve en IPv4. El enunciado permitía
`/31` (RFC 3021), que usa las 2 sin reservar nada, pero no todos los equipos lo soportan.

**¿Por qué Net5 y Net6 no tienen enlace punto a punto?**
Porque el enunciado solo dice *"una red de 500 hosts"*, sin la aclaración *"y las punto a
punto con leaf"* que sí tienen Net1 a Net4. Y en la figura n15 y n16 son **switches**, que
no terminan un enlace de capa 3. Cuelgan directo de los spines. Por eso son 16 enlaces y no 18.

**¿Cuánto del bloque usaron?**
1520 de 65.536 direcciones, el 2,3%. El resto queda libre para crecer.

## Sobre el ruteo

**¿Por qué los spines no tienen ruta por defecto?**
Para que sea **imposible** un bucle. Las defaults van siempre hacia arriba; si el spine
tuviera una, la mandaría hacia abajo y el paquete rebotaría. Sin default, el tráfico
desconocido muere limpio en el spine. → [Ruteo estático](TP1-04-Ruteo-estatico)

**¿Y cómo lo demuestran?**
Con `ping 1.2.3.4`: devuelve **Net Unreachable desde `16.0.6.34`** (spine1), no Time
Exceeded. Time Exceeded sería el síntoma de un bucle.

**¿Por qué hay rutas `/29` en los spines?**
Son las redes de tránsito sumarizadas. Al principio los spines solo conocían las LAN y
descartaban las respuestas dirigidas a las `/30`. Como los dos enlaces de cada leaf quedaron
contiguos y alineados, cada par de `/30` entra en un `/29`: 8 rutas en vez de 16.

**¿Qué pasa si una IP coincide con dos rutas?**
Gana la de **prefijo más largo** (*longest prefix match*), la más específica.

**¿Hace falta un enlace entre spine1 y spine2?**
No. Net1 a Net4 cuelgan de leafs conectados a los dos spines. El único par que cruza es
Net5 ↔ Net6, y va por leaf1.

## Sobre ARP e ICMP

**Cuando n11 pingea a n33, ¿de quién pide la MAC?**
De **n1, su gateway** — no de n33. n33 está en otra subred, así que n11 nunca va a saber su
MAC ni la necesita. → [ARP e ICMP](TP1-06-ARP-e-ICMP)

**¿Cuántos mensajes ARP hay?**
**Cuatro** en el segmento de n11: n11 pregunta, n1 responde, y después n1 pregunta por n11
para devolverle el Echo Reply, y n11 responde. Dos por sentido.

**¿Qué cambia en cada salto y qué no?**
La **MAC** se reescribe en cada enlace. La **IP** de origen y destino no cambia nunca. El
TTL baja 1 por router.

**¿Por qué el Request es broadcast y el Reply unicast?**
Porque el que pregunta no sabe a quién preguntarle, pero el que responde ya conoce la MAC
del otro: venía en el campo `Sender MAC` del Request.

**¿Por qué pudieron capturar desde otra PC?**
Porque el segmento cuelga de un **hub**, que repite todo a todos. Con un switch no se podría.

## Sobre traceroute

**¿Cómo descubre el camino?**
Manda sondas con **TTL creciente**. Cada router que agota el TTL devuelve un **ICMP Time
Exceeded** revelando su dirección. → [Traceroute](TP1-07-Traceroute-por-dentro)

**¿Por qué UDP a puerto 33434?**
Porque es un puerto donde seguro no hay nadie escuchando. Así, cuando la sonda por fin
llega entera, el destino responde **Port Unreachable (3/3)** en vez de Time Exceeded, y eso
marca el final.

**¿Diferencia con Windows?**
`tracert` usa **ICMP Echo** en vez de UDP, y el destino responde **Echo Reply** en vez de
Port Unreachable.

**¿Por qué el ICMP de error tiene TTL 64 si el original llegó a 0?**
Porque es un datagrama **nuevo**, generado por el router. Si reusara el original, nunca
llegaría de vuelta.

## Sobre IPv6

**¿Por qué `/64` si Net6 tiene 10 hosts?**
Porque en IPv6 el `/64` es la unidad de subred: los últimos 64 bits son el Interface ID y no
se subnetean. SLAAC lo necesita así para generar la dirección desde la MAC.
→ [IPv6 y túnel](TP1-03-IPv6-y-tunel)

**¿Por qué un túnel y no doble pila?**
Con doble pila había que configurar IPv6 en los 2 spines **y** en los leafs del camino. Con
el túnel tocamos **solo 2 nodos** y los leafs siguen siendo routers IPv4 comunes.

**¿Qué es el protocolo 41?**
El número que identifica **IPv6 encapsulado en IPv4** en el campo `Protocol` de la cabecera
IPv4. Es lo que hace que spine2 sepa que tiene que desencapsular.

**¿Por qué la MTU del túnel es 1480?**
1500 de Ethernet menos los 20 bytes de la cabecera IPv4 externa.

**¿Por qué el Hop Limit no baja aunque pase por leaf1?**
Porque para IPv6 **leaf1 no existe**: lo que leaf1 rutea es un paquete IPv4. El túnel entero
es un solo salto IPv6.

**¿Qué reemplaza a ARP en IPv6?**
**NDP**, dentro de ICMPv6: Neighbor Solicitation (**135**) y Neighbor Advertisement (**136**).
Usa multicast solicited-node en vez de broadcast. → [ICMPv6 y NDP](TP1-08-ICMPv6-y-NDP)

**¿Por qué NDP usa Hop Limit 255?**
Porque el Hop Limit solo puede bajar. Si llega con 255, es imposible que haya cruzado un
router: garantiza que el mensaje es del mismo enlace.

**¿Por qué cargaron vecinos estáticos?**
Porque el bridge que emula el switch en CORE filtra el multicast de NDP. Lo comprobamos con
`tcpdump`: el NS salía del host y no llegaba al router. Es una limitación del emulador.

## Sobre NAT

**¿Qué campos reescribe?**
IP de origen, puerto de origen (o `id` ICMP), y **los dos checksums**: el de IP y el de
TCP/UDP. → [NAT](TP1-09-NAT)

**¿Por qué cambia el checksum de TCP si NAT es de capa 3?**
Porque TCP y UDP calculan su checksum sobre un **pseudo-header** que incluye las direcciones
IP. Si cambia la IP, cambia el checksum.

**¿Cómo prueban que la traducción ocurrió?**
Comparando las capturas de los dos lados de n24: el **`id` ICMP y el `seq` son idénticos** y
solo cambia la IP de origen (`192.168.0.10` → `16.0.6.29`).

**¿Por qué el contador de la regla marca 13 y no 60?**
Porque cuenta **conexiones, no paquetes**. La tabla `nat` se consulta solo para el primer
paquete de cada flujo; el resto lo traduce `conntrack`.

**¿Qué rompe NAT?**
Conexiones entrantes sin port forwarding, protocolos que llevan IP en el payload (FTP activo,
SIP), e IPsec en modo AH.

**¿IPv6 necesita NAT?**
No. Hay direcciones de sobra y cada equipo puede tener la suya.

## Sobre fragmentación

**¿Por qué el offset va en unidades de 8 bytes?**
Porque el campo tiene 13 bits (`2^13 = 8192`) y un datagrama puede tener 65.535 bytes.
`8192 × 8 = 65.536`. Por eso cada fragmento, salvo el último, es múltiplo de 8.
→ [Fragmentación](TP1-10-Fragmentacion)

**¿Cuántos fragmentos dio y por qué?**
Tres. Con MTU 600: `600 − 20 = 580`, redondeado a múltiplo de 8 da 576 bytes por fragmento.
`1408 = 576 + 576 + 256`.

**¿Qué campos permiten reensamblar?**
`Identification` (igual en todos), `More Fragments` (0 en el último) y `Fragment Offset`.

**Diferencia principal con IPv6.**
En IPv4 fragmenta **cualquier router del camino**. En IPv6 **solo el origen**: el router
descarta y devuelve **Packet Too Big (tipo 2)**. Además IPv6 usa una **cabecera de extensión
(44)** en lugar de campos de la cabecera fija, y su MTU mínimo es **1280**.

**En su captura IPv6, ¿quién fragmentó?**
**spine1, el origen.** En la IPv4 fragmentó **n24, un router intermedio**. Esa es la
diferencia, demostrada.

## Preguntas sueltas

**¿Cuántos dominios de broadcast hay?**
Uno por cada LAN colgada de switch o hub, más uno por cada enlace entre routers. Los hubs y
switches **no** cortan broadcast; solo el router. → [Conceptos base](TP1-01-Conceptos-base)

**¿Por qué spine-leaf?**
Distancia constante entre cualquier par de puntos, y redundancia: si cae un spine, la red
sigue. Es lo que se usa en datacenters.

**¿Por qué ruteo estático y no OSPF?**
Porque lo pedía el enunciado. De hecho tuvimos que **matar** los daemons zebra/ospfd que
CORE arranca solos, y limpiar las rutas que habían dejado.
