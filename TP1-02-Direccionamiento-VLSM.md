# Direccionamiento y VLSM

Lo primero que resolvimos del TP: repartir el bloque `16.0.0.0/16` entre diez redes de
tamaños distintos.

## Qué significa la barra

Una dirección IPv4 tiene **32 bits**. El `/16` dice cuántos de esos bits son **fijos** (la
parte de red); los que sobran son libres para los hosts.

```
16.0.0.0/16
00010000.00000000 . XXXXXXXX.XXXXXXXX
└──── red, 16 ────┘ └── hosts, 16 ──┘
```

Con 16 bits libres tenemos `2^16 = 65.536` direcciones.

**La regla general:**

$$\text{direcciones} = 2^{(32-p)}$$

$$\text{hosts útiles} = 2^{(32-p)} - 2$$

Restamos 2 porque en cada subred hay dos direcciones que no se pueden asignar a nadie:

- la **dirección de red**, con todos los bits de host en 0 — identifica a la subred
- la **dirección de broadcast**, con todos los bits de host en 1 — le habla a todos

> Ojo con el enunciado: si dice *"una red de 200 hosts"*, necesitás 200 **útiles**. Si dice
> *"50 direcciones"* (como en algunos parciales), el total del bloque ya alcanza y no restás.

## Por qué usamos VLSM

Antes se usaban **clases** fijas (A = /8, B = /16, C = /24). Si necesitabas 300 hosts, te
daban una clase B entera: 65.534 direcciones para usar 300. Un desperdicio enorme.

**VLSM** (*Variable Length Subnet Mask*) permite darle a cada subred **exactamente el
tamaño que necesita**. Es lo que hicimos.

## El procedimiento, paso a paso

### 1. Ordenar de mayor a menor

Esto no es un capricho: es lo que hace que todo quede alineado.

Si empezás por las chicas, te quedan huecos en lugares donde ya no entra un bloque grande.
Yendo de mayor a menor, cada bloque arranca justo donde terminó el anterior y **nunca
quedan huecos**.

### 2. Calcular el prefijo de cada una

Buscás el `n` más chico tal que `2^n - 2 >= hosts`:

| Red | Pide | Potencia | Bits host | Prefijo |
|---|---|---|---|---|
| Net5 | 500 | `2^9 = 512` → 510 útiles ✓ | 9 | **/23** |
| Net1-A | 200 | `2^8 = 256` → 254 ✓ | 8 | **/24** |
| Net1-B | 200 | | 8 | **/24** |
| Net2-A | 100 | `2^7 = 128` → 126 ✓ | 7 | **/25** |
| Net3-A | 100 | | 7 | **/25** |
| Net3-B | 60 | `2^6 = 64` → 62 ✓ | 6 | **/26** |
| Net2-B | 30 | `2^5 = 32` → 30 ✓ | 5 | **/27** |
| Net4-A | 20 | `2^5 = 32` → 30 ✓ | 5 | **/27** |
| Net4-B | 20 | | 5 | **/27** |
| Net6 | 10 | `2^4 = 16` → 14 ✓ | 4 | **/28** |

El prefijo sale de `32 − n`. Para Net5: `32 − 9 = 23`.

### 3. Alinear

**Cada dirección de red tiene que ser múltiplo del tamaño de su propio bloque.** Un `/26`
(64 direcciones) solo puede empezar en `.0`, `.64`, `.128` o `.192`. No puede empezar en
`.100`.

Si no se respeta, la máscara no "recorta" bien y el bloque pisa al vecino.

### 4. Nuestra asignación

```
16.0.0.0/23     →  Net5     (512 dir)
16.0.2.0/24     →  Net1-A   (256)
16.0.3.0/24     →  Net1-B   (256)
16.0.4.0/25     →  Net2-A   (128)
16.0.4.128/25   →  Net3-A   (128)
16.0.5.0/26     →  Net3-B   (64)
16.0.5.64/27    →  Net2-B   (32)
16.0.5.96/27    →  Net4-A   (32)
16.0.5.128/27   →  Net4-B   (32)
16.0.5.160/28   →  Net6     (16)
16.0.6.0/26     →  los 16 enlaces punto a punto, de a /30
```

Total: **1520 de 65.536 direcciones**, el 2,3%. El resto queda libre para crecer.

## Los enlaces punto a punto

Entre dos routers conectados directamente solo hacen falta **dos** direcciones. Usamos
`/30`:

```
2^2 = 4 direcciones  →  red + 2 hosts + broadcast  →  2 útiles
```

Es lo más chico que sirve en IPv4. Los 16 enlaces entran todos en `16.0.6.0/26`
(64 direcciones = 16 × 4).

> El enunciado permitía `/31` también. El `/31` (RFC 3021) usa las 2 direcciones sin
> reservar red ni broadcast, pero no todos los equipos lo soportan. Fuimos por `/30`.

## Net5 y Net6 no tienen punto a punto

Esto lo dedujimos leyendo el enunciado contra la figura, y es una decisión que conviene
poder defender.

Para Net1 a Net4 el enunciado dice *"dos redes de 200 hosts **y las punto a punto con
leaf**"*. Para Net5 dice solo *"una red de 500 hosts"*, sin la aclaración. Y en la figura,
**n15 y n16 son switches, no routers**: un switch no termina un enlace de capa 3.

Conclusión: Net5 y Net6 cuelgan **directamente** de los spines. Por eso son **16** enlaces
punto a punto y no 18.

## Cómo verificar que está bien

Tres chequeos que conviene hacer siempre:

1. **Ningún solapamiento.** El último host de cada bloque tiene que ser menor que la
   dirección de red del siguiente.
2. **Todo alineado.** `dirección de red mod tamaño == 0`.
3. **Cada `/30` da exactamente 2 hosts.**

Nosotros lo verificamos con un script en vez de a mano. Sobre 26 redes, 0 solapamientos.
