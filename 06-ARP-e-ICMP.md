# e) ARP e ICMP

> *Capturar puntualmente el tráfico de n11 hacia n33 y analizar: ARP e ICMP.*

Este inciso parece "sacar una captura y listo", pero adentro está uno de los conceptos más
importantes de la materia: **la diferencia entre capa 2 y capa 3**.

## El problema de fondo

Un host sabe la IP del destino. Pero para poner una trama en el cable necesita una **MAC**,
porque Ethernet no entiende de IP.

Y acá está el punto: **la MAC que necesita no es la del destino final**. Es la del
**próximo equipo** del camino.

## Cómo decide un host si el destino es local

Lo primero que hace n11 antes de mandar nada:

```
Mi IP:       16.0.2.10/24     →  mi red es 16.0.2.0/24
IP destino:  16.0.5.130       →  ¿está en 16.0.2.0/24?
```

Aplica su máscara a las dos direcciones y compara:

- **Si coinciden** → el destino está en mi mismo segmento, le hablo directo
- **Si no coinciden** → está afuera, le tengo que hablar a mi **default gateway**

En nuestro caso no coinciden. Entonces n11 **no busca la MAC de n33**: busca la de
`16.0.2.1`, que es n1, su gateway.

> Esto es lo que más se confunde. n11 **nunca** va a saber la MAC de n33, ni la necesita.

## ARP

**ARP** (*Address Resolution Protocol*, RFC 826) resuelve IP → MAC dentro de un segmento.
No va adentro de IP: viaja **directo sobre Ethernet**, con EtherType `0x0806`.

### El Request

n11 no sabe a quién preguntarle, así que le pregunta **a todos**:

```
Ethernet
  Destination: ff:ff:ff:ff:ff:ff      ← BROADCAST
  Source:      00:00:00:aa:00:03      (n11)
ARP (request)
  Opcode: request (1)
  Sender MAC: 00:00:00:aa:00:03
  Sender IP:  16.0.2.10               ← "yo soy este"
  Target MAC: 00:00:00:00:00:00       ← vacío: es lo que pregunta
  Target IP:  16.0.2.1                ← "¿quién tiene esta IP?"
```

Lo leemos como: *"¿Quién tiene `16.0.2.1`? Avisale a `16.0.2.10`."*

Le llega a **todas** las máquinas del segmento. Las que no son `16.0.2.1` lo descartan.

### El Reply

n1 se da por aludido y responde, pero esta vez **en unicast**: ya sabe la MAC de quien
preguntó, porque venía en el `Sender MAC`.

```
Ethernet
  Destination: 00:00:00:aa:00:03      ← unicast, directo a n11
  Source:      00:00:00:aa:00:02      (n1)
ARP (reply)
  Opcode: reply (2)
  Sender MAC: 00:00:00:aa:00:02       ← "la mía es esta"
  Sender IP:  16.0.2.1
```

**Request en broadcast, reply en unicast.** Ese contraste es la pregunta clásica.

### La caché

Cada máquina guarda lo que aprende en una tabla, para no preguntar cada vez
(`ip neigh show`). Por eso, si querés capturar un ARP limpio, hay que vaciarla primero:

```bash
ip neigh flush all
```

Nos pasó de capturar sin hacer esto y obtener un **ARP unicast de revalidación** en lugar
del broadcast de resolución. La caché estaba caliente y el ping arrancó sin preguntar nada.

## La trama completa, y lo que cambia en cada salto

Ahora n11 puede armar el paquete:

```
[ Ethernet  src=MAC(n11)   dst=MAC(n1)      ]  ← cambia en CADA salto
[ IP        src=16.0.2.10  dst=16.0.5.130   ]  ← NO cambia en todo el camino
[ ICMP      Echo Request, tipo 8            ]
```

En cada router el proceso se repite: se tira la cabecera Ethernet vieja, se arma una nueva
con las MAC del próximo tramo, y la cabecera IP sigue igual (salvo el TTL, que baja 1).

**La IP es de extremo a extremo. La MAC es local a cada enlace.**

Nuestra captura del Echo Request lo muestra en una sola pantalla:

```
Ethernet II, Dst: 00:00:00_aa:00:02      ← la MAC de n1, el gateway
IPv4, Src: 16.0.2.10, Dst: 16.0.5.130    ← la IP de n33, el destino final
```

Si entendés esas dos líneas juntas, entendiste el inciso.

## Cuántos mensajes ARP hay en total

Nuestra captura tiene **cuatro**:

1. n11 pregunta por `16.0.2.1` (broadcast)
2. n1 responde (unicast)
3. n1 pregunta por `16.0.2.10` — necesita la MAC de n11 para devolverle el **Echo Reply**
4. n11 responde

**Dos por cada sentido.** El ARP no es solo de ida: el que responde también tiene que
resolver.

> Y ojo: esos cuatro son **solo en el segmento de n11**. En cada uno de los otros enlaces
> del camino pasa lo mismo por separado.

## Por qué capturamos desde el hub

El segmento de n11 cuelga de **n3, que es un hub**. Un hub repite todo por todos los
puertos, así que podemos capturar desde **cualquier** PC del segmento y vemos el tráfico de
n11 igual.

Si en vez de hub hubiera un switch, no veríamos nada: el switch le manda cada trama solo
a quien corresponde.
