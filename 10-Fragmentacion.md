# g) Fragmentación

> *Modificar los MTU para ver la fragmentación.*

## Qué es el MTU

El **MTU** (*Maximum Transmission Unit*) es el tamaño máximo de datos que una tecnología de
enlace puede llevar en una sola trama. En Ethernet son **1500 bytes**.

El problema: un paquete IP puede tener hasta 65.535 bytes y puede tener que atravesar
enlaces con MTU distintos. ¿Qué pasa cuando no entra?

**En IPv4 el router lo parte en fragmentos. En IPv6 no — y esa diferencia es el inciso.**

## IPv4: fragmenta el router

Cuando un router tiene que reenviar un datagrama más grande que el MTU de la interfaz de
salida, lo **divide**. Cada fragmento viaja como un datagrama IP independiente, con su
propia cabecera, y **solo el destino final los reensambla** — los routers del camino nunca
reensamblan.

### Los tres campos

| Campo | Qué hace |
|---|---|
| **Identification** | 16 bits. **El mismo en todos los fragmentos** de un datagrama. Es lo que permite agruparlos. |
| **MF** (More Fragments) | 1 bit. Vale 1 en todos menos el último. Así el destino sabe cuándo terminó. |
| **Fragment Offset** | 13 bits. Dónde empieza este trozo dentro del original. |
| **DF** (Don't Fragment) | 1 bit. Si está en 1, el router **no puede** fragmentar: descarta y devuelve ICMP 3/4. |

### Por qué el offset va en unidades de 8 bytes

Esto se pregunta siempre.

El campo tiene **13 bits**: `2^13 = 8192` valores. Pero un datagrama puede tener hasta
**65.535** bytes. Con 13 bits no alcanza para direccionar byte por byte.

La solución fue medir en **bloques de 8 bytes**: `8192 × 8 = 65.536`. Justo.

**Consecuencia práctica:** el tamaño de cada fragmento (salvo el último) **tiene que ser
múltiplo de 8**.

> ⚠️ **Wireshark muestra el offset ya multiplicado por 8**, en bytes. Si el campo vale 72,
> Wireshark muestra 576. Si te preguntan el valor del campo, es **72**.

### Lo que hicimos

Bajamos el MTU a **600** en el enlace entre n24 y n33, y mandamos desde n11 un datagrama
de 1428 bytes:

```bash
ip link set eth0 mtu 600                 # en n24 y en n33
ping -c2 -s 1400 -M dont 16.0.5.130      # desde n11
```

`-M dont` desactiva el bit **DF**. Sin eso el router descartaría en lugar de fragmentar.

**La cuenta:**

```
MTU 600  −  20 (cabecera IP)  =  580 bytes de datos
580 redondeado al múltiplo de 8 inferior  =  576
Datos totales: 1400 + 8 (ICMP) = 1408
1408 = 576 + 576 + 256   →  TRES fragmentos
```

Y eso es exactamente lo que apareció:

| Fragmento | Total Length | Offset (campo) | Offset (Wireshark) | MF |
|---|---|---|---|---|
| 1 | 596 | 0 | 0 | 1 |
| 2 | 596 | **72** | 576 | 1 |
| 3 | 276 | **144** | 1152 | **0** |

> Los dos extremos tienen que tener el MTU bajo. Si solo bajás el de n24, la respuesta de
> n33 llega con 1428 bytes a una interfaz de 600 y se descarta: el ping da 100% de pérdida.

### Por qué la fragmentación es mala

Aunque funciona, se evita:

- Si **se pierde un solo fragmento**, se pierde el datagrama entero y hay que retransmitir
  todo
- El destino tiene que **guardar** los fragmentos mientras espera los que faltan — memoria,
  y un vector de ataque
- Fragmentar y reensamblar **cuesta CPU**

Por eso lo moderno es **Path MTU Discovery**: el origen manda con DF=1, y si algún router
no puede pasarlo devuelve ICMP 3/4 diciendo cuál es el MTU. El origen achica y reintenta.

## IPv6: fragmenta solo el origen

IPv6 tomó nota y **le prohibió a los routers intermedios fragmentar**.

Si un datagrama IPv6 no entra en el próximo enlace, el router **lo descarta** y devuelve
**ICMPv6 Packet Too Big (tipo 2)** indicando el MTU que sí entra. Es el **origen** el que
tiene que achicar.

Cuando el origen fragmenta, no usa campos de la cabecera fija —IPv6 no los tiene— sino una
**cabecera de extensión Fragment**, con `Next Header = 44`:

```
[ Cabecera IPv6, Next Header: 44 ]
[ Fragment Header: offset, M, Identification, Next Header: 58 ]
[ ICMPv6 ]
```

Las cabeceras de extensión son una idea central de IPv6: en vez de una cabecera variable
con opciones adentro, hay una cabecera fija de 40 bytes y una **cadena** de cabeceras
opcionales, cada una apuntando a la siguiente.

**Y el MTU mínimo de IPv6 es 1280 bytes.** Todo enlace que lleve IPv6 tiene que soportar al
menos eso, así que por debajo de 1280 directamente no se fragmenta: no hace falta.

### Lo que hicimos

No tuvimos que configurar nada: **el túnel ya tiene MTU 1480** (1500 − 20 de la cabecera
IPv4 externa). Mandamos desde spine1 un paquete más grande:

```bash
ping6 -c2 -s 1500 -M dont 1600:0:0:6::1
```

`40 + 8 + 1500 = 1548` contra 1480. Resultado: **2 fragmentos**, de 1432 y 76 bytes.

```
Internet Protocol Version 6
    Next Header: Fragment Header for IPv6 (44)
▼ Fragment Header for IPv6
    Next header: ICMPv6 (58)
    Offset: 179 (1432 bytes)
    More Fragments: No
```

Otra vez el mismo detalle: el campo vale **179**, Wireshark muestra **1432** (179 × 8).

**Lo importante:** acá el que fragmenta es **spine1, el origen**. En el caso IPv4 el que
fragmentó fue **n24, un router del camino**. Esa es toda la diferencia.

## El resumen

| | IPv4 | IPv6 |
|---|---|---|
| ¿Quién fragmenta? | origen **y routers intermedios** | **solo el origen** |
| ¿Dónde van los campos? | en la cabecera fija | **cabecera de extensión (44)** |
| Si no entra en un router | el router lo parte | **ICMPv6 Packet Too Big (tipo 2)** |
| MTU mínimo | 68 bytes | **1280 bytes** |
| Unidad del offset | **8 bytes** | **8 bytes** |
