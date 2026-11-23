# Los errores que cometimos

Esta es la página que más nos sirvió para entender. Las cinco fallas reales que tuvimos,
qué síntoma daban, cómo las encontramos y qué aprendimos de cada una.

Si algo no te anda, probablemente sea una de estas.

---

## 1. Rutas fantasma de CORE

**Síntoma.** Aparecían rutas a `10.0.x.x` que nosotros nunca configuramos, y el tráfico se
iba por lugares raros.

**Causa.** CORE arranca por defecto los daemons de ruteo dinámico (**zebra**, **ospfd**) y
les asigna un direccionamiento automático. El enunciado pedía ruteo **estático**.

**Cómo lo vimos.** `ip route show` mostraba líneas con `proto zebra` al final. Esa marca
dice quién puso la ruta: `kernel` es el sistema, `static` somos nosotros, `zebra` es el
daemon.

**Solución.** En el script de configuración, antes de todo:

```bash
killall -q zebra ospfd ospf6d bgpd ripd
ip route flush proto zebra
ip -6 route flush proto zebra
```

**Lo que aprendimos.** Mirar siempre el campo `proto` de las rutas. Te dice de dónde salió
cada una.

---

## 2. Las redes de tránsito no eran alcanzables

Este fue el bueno, y terminó mejorando el diseño.

**Síntoma.** Desde n1, `ping 16.0.5.129` daba **100% de pérdida**. Pero esto sí andaba:

```bash
ping -I 16.0.2.1 16.0.5.129     # forzando la IP de origen
```

**El razonamiento.** Si cambiando la **IP de origen** el ping funciona, entonces el camino
de **ida** está bien. Lo que falla es la **vuelta**.

Cuando n1 pingea sin forzar nada, el kernel elige como origen la IP de la interfaz de
salida: `16.0.6.1`, que pertenece a una red punto a punto `/30`. El destino respondía a esa
dirección, pero **los spines solo tenían rutas a las LAN**, no a los `/30`. Descartaban la
respuesta.

**Solución.** Agregar rutas hacia las redes de tránsito. Pero en vez de 16 rutas por spine,
notamos que los dos enlaces de cada leaf habían quedado **contiguos y alineados**:

```
16.0.6.0/30  +  16.0.6.4/30   =   16.0.6.0/29
```

Con **8 rutas sumarizadas** en lugar de 16.

**Lo que aprendimos.** Dos cosas grandes:

- Un ping que falla no significa que el camino esté roto. Hay **dos** caminos: ida y vuelta.
  El `-I` los separa.
- Una red tiene que ser alcanzable **en los dos sentidos** para que algo funcione. Y los
  enlaces entre routers también son redes.

---

## 3. Pingear la propia IP

**Síntoma.** "Anda todo bien" cuando en realidad no habíamos probado nada.

**Causa.** Con 14 routers y 5 interfaces por spine, nos pasó varias veces de pingear la
dirección de la interfaz desde la que estábamos parados.

**Cómo detectarlo:**

| Lo que ves | Qué es |
|---|---|
| `time=0.02 ms` y `ttl=64` | **te pingeaste a vos mismo** — ni salió al cable |
| `time=0.1–0.2 ms` y `ttl=64` | cruzaste un cable, el destino está en tu segmento |
| `ttl=63` | hay **un** router en el medio |
| `ttl=59` | hay **cinco** |

**Lo que aprendimos.** El TTL de la respuesta te dice cuántos routers cruzaste. Y un tiempo
de 0,02 ms es físicamente imposible si el paquete salió de la máquina.

---

## 4. La dirección link-local borrada

Este nos tuvo trabados un buen rato y es el más interesante.

**Síntoma.** **IPv4 funcionaba perfecto e IPv6 estaba completamente muerto sobre el mismo
cable.** El `ping6` al gateway devolvía:

```
From 1600:0:0:5::10 icmp_seq=1 Destination unreachable: Address unreachable
```

**Cómo lo leímos.** El `From` era **la propia dirección de n34**. O sea: el error lo generó
el mismo host, no la red. Eso significa que el host **no logró resolver la MAC del próximo
salto** y abortó.

**La pista.** Comparando `ip -6 addr show` de distintas interfaces:

```
tun6:  inet6 1600:0:0:ffff::1/64 scope global
       inet6 fe80::1000:622/64 scope link      ← tiene link-local
eth1:  inet6 1600:0:0:5::1/64 scope global     ← NO tiene
```

**La causa.** Nuestra función del script hacía:

```bash
ip addr flush dev "$1"
```

**`ip addr flush` sin `-4` borra las dos familias**, incluida la `fe80::` que el kernel
había generado solo. Y no la regenera mientras la interfaz siga levantada.

**Por qué rompe IPv6.** NDP depende de la link-local. Sin ella, el host no puede emitir ni
procesar Neighbor Solicitations, y por lo tanto no resuelve ninguna dirección.

**Solución.** Limpiar solo lo que hay que limpiar:

```bash
ip -4 addr flush dev "$1"
ip -6 addr flush dev "$1" scope global    # mantiene la fe80::
```

**Lo que aprendimos.** Que **toda** interfaz IPv6 operativa tiene una `fe80::`, y si no la
tiene, algo está mal. Es lo primero que hay que mirar cuando IPv6 no anda.

---

## 5. El bridge filtrando el multicast de NDP

**Síntoma.** Incluso con la link-local arreglada, n34 seguía sin ver a spine1 por IPv6.
Pero IPv4 andaba.

**Cómo lo encontramos.** `tcpdump` **en los dos extremos a la vez**:

```
en n34:    IP6 1600:0:0:5::10 > ff02::1:ff00:1: neighbor solicitation, who has 1600:0:0:5::1
en spine1: 0 packets captured
```

El paquete **salía** y **no llegaba**. Con eso quedaba descartado todo lo que fuera
configuración de los nodos: el problema estaba **en el medio**.

**La causa.** Los switches de CORE son **bridges de Linux**, que pueden descartar el
multicast IPv6 por *MLD snooping*.

**Por qué IPv4 sí andaba.** Porque **ARP usa broadcast** (`ff:ff:ff:ff:ff:ff`), que el
bridge inunda siempre, mientras que **NDP usa multicast** (`33:33:ff:..`), que queda sujeto
a filtrado. La diferencia conceptual entre ARP y NDP, convertida en una falla real.

**Solución.** Cargar los vecinos de forma estática:

```bash
ip -6 neigh replace 1600:0:0:5::1 lladdr 00:00:00:aa:00:0a dev eth0
```

Una vez que cada lado sabe la MAC del otro, los paquetes van en **unicast** y el bridge los
reenvía sin drama.

**Lo que aprendimos.** `tcpdump` en los dos extremos es **la** técnica para saber si un
problema es del emisor, del receptor o del camino. Y que una limitación del entorno bien
diagnosticada vale más que una captura linda.

---

## El método, en general

Mirando los cinco casos juntos, siempre fue lo mismo:

1. **Separar ida de vuelta.** `ping -I` cambia la IP de origen sin tocar nada más.
2. **Capturar en los dos extremos.** Dice si el paquete sale, si llega, o ninguna de las dos.
3. **Comparar contra algo que sí funciona.** IPv4 andando e IPv6 no, sobre el mismo cable,
   acota muchísimo.
4. **Leer los mensajes de error con atención.** `From <mi propia IP>` no es lo mismo que
   `From <el router>`. Esa palabra cambiaba todo el diagnóstico.
5. **Probar por tramos.** Gateway primero, después el siguiente salto, después el destino.
   El primero que falla es donde está el problema.

---

## Tabla rápida: si algo no anda

Para tener a mano mientras configurás, sin leer toda la página:

| Síntoma | Qué correr |
|---|---|
| El ping no pasa de un router | `sysctl -w net.ipv4.ip_forward=1` |
| Pasa en un sentido y no en el otro | `sysctl -w net.ipv4.conf.all.rp_filter=0` |
| IPv6 no atraviesa un router | `sysctl -w net.ipv6.conf.all.forwarding=1` |
| IPv6 sigue sin pasar | `ip6tables -P FORWARD ACCEPT` |
| Aparecen rutas raras `proto zebra` | `killall zebra ospfd` + `ip route flush proto zebra` |
| Ping a una IP inexistente da **Time Exceeded** | **hay un bucle de ruteo** — revisá las defaults |
| IPv4 anda pero IPv6 no, en el mismo cable | falta la **link-local `fe80::`** → caso 4 |
| El NDP sale pero no llega al otro lado | el **bridge filtra el multicast** → caso 5 |
| `ttl=64` y `time=0.02 ms` | **te estás pingeando a vos mismo** → caso 3 |
