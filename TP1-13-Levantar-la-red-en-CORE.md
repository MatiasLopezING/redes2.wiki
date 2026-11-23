# Levantar la red en CORE

Cómo poner la topología a andar, y qué aprendimos sobre lo que CORE guarda y lo que no.

## El procedimiento, en dos pasos

```
1. core-gui &  →  abrir topologia.imn  →  Start ▶
2. sudo bash /media/sf_tpi/tp2/configs/levantar.sh
```

Y listo. El script configura los 25 nodos en unos segundos:

```
Sesión : /tmp/pycore.33079
vcmd   : /usr/local/bin/vcmd

  ✓ n5-spine1
  ✓ n6-spine2
  ...
=== 25 configurados · 0 con problemas ===
```

## Qué guarda el `.imn` y qué no

Esto nos llevó un rato entenderlo, y define cómo quedó organizado todo.

| Se guarda ✅ | No se guarda ❌ |
|---|---|
| Nodos, tipos, posiciones y enlaces | **Rutas** (`ip route add`) |
| **Direcciones de interfaz** (IPv4 e IPv6) | El **túnel** 6in4 |
| **Servicios** activados y desactivados | Los **sysctl** y las reglas de `iptables` |
| | Los vecinos IPv6 estáticos |
| | El **Startup command** del servicio UserDefined |
| | Los **Session Hooks** |

Las dos últimas filas son el punto: **CORE ofrece dos mecanismos para automatizar el
arranque y ninguno de los dos persistió** en nuestra versión. Se cargan, se aplican, el
diálogo los acepta… y al guardar y reabrir no están.

### Lo que sí aprovechamos

**Las direcciones.** Las 53 interfaces de la topología tienen su IP definitiva escrita en
el `.imn`. Al apretar Start cada nodo arranca ya direccionado, incluidas las IPv6 de Net5,
Net6, n34 y n35. Eso es más de la mitad del trabajo, y es gratis.

**Los servicios.** Los 14 routers quedaron con `IPForward` solo —sin `zebra`, `OSPFv2` ni
`OSPFv3`— porque el enunciado pide ruteo estático. Y a las PCs les sacamos `DefaultRoute`,
el servicio que metía una ruta por defecto con el direccionamiento automático de CORE: de
ahí salía la ruta fantasma a `2001:5::1` que nos rompió el IPv6 de n34.

### Lo que no se puede guardar va en el script

Rutas, sysctl y túnel. Son justamente las cosas que conviene tener en un archivo de texto
versionado y no clickeadas en una GUI.

## Cómo funciona `levantar.sh`

La clave es entender algo de CORE: **los nodos no son máquinas virtuales**. Son
*network namespaces* del mismo Linux de la VM. Cada uno expone un socket en
`/tmp/pycore.<sesión>/<nodo>`, y con la herramienta `vcmd` se puede ejecutar un comando
adentro de cualquiera de ellos desde el host:

```bash
vcmd -c /tmp/pycore.33079/n5-spine1 -- bash configurar.sh n5-spine1
```

`levantar.sh` no hace más que eso en un bucle sobre los 25 nodos, en orden: spines, leafs,
routers de LAN y PCs.

```bash
for base in n5 n6 n7 n8 n9 n10 n1 n2 ... n35; do
    sock=$(buscar socket de $base)
    vcmd -c "$sock" -- bash "$SCRIPT" "$(basename "$sock")"
done
```

Y `configurar.sh` se da cuenta solo de qué nodo es, por el hostname:

```bash
case "$NODO" in
    n1|n1-*)       ... ;;
    n5|*spine1*)   ... ;;
```

### Dos detalles que nos hicieron perder tiempo

**Va con `sudo`.** Los sockets de los nodos son de `root`. La primera versión corría sin
`sudo` y fallaba en silencio.

**No escondas los errores.** La primera versión tenía `2>/dev/null`, así que cualquier
falla aparecía como un inocente *"omitido"*. Tardamos en darnos cuenta de que no se estaba
configurando nada. Un script de diagnóstico que oculta los errores no sirve para
diagnosticar.

## Si hay que ir a mano

En `tp2/configs/comandos-manuales.md` está el bloque de cada nodo listo para pegar. Como
las direcciones ya vienen del `.imn`, quedaron cortos:

- Una **PC**: una línea (su ruta por defecto)
- Un **router de LAN**: cinco líneas (sysctl + default)
- Un **spine**: las 17 rutas más el túnel

## Para la defensa

Vale la pena quedarse con el comando a mano en vez de automatizarlo del todo. Si el profe
pregunta cómo se configura, abrir `configurar.sh` y explicarlo bloque por bloque es mucho
mejor que decir *"se configura solo"*. Lo vemos ejecutarse, sabemos qué hace cada línea, y
si algo falla sabemos dónde mirar.
