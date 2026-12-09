# 26.d) Formato del datagrama UDP y su encapsulación

> *Para las pruebas anteriores capturar tráfico y ver el formato de los datagramas
> UDP y como se encapsulan en IP.*

## El encabezado: 8 bytes, cuatro campos

```
┌────────────────┬────────────────┬──────────┬──────────┐
│ Puerto origen  │ Puerto destino │ Longitud │ Checksum │
│    16 bits     │    16 bits     │ 16 bits  │ 16 bits  │
└────────────────┴────────────────┴──────────┴──────────┘
```

Es **fijo**: no hay opciones, no hay offset variable. Comparar con TCP, que son
20 bytes mínimo y hasta 60 con opciones.

| Campo | Para qué |
|---|---|
| **Puerto origen** | a dónde contestar. Puede ir en 0 si no se espera respuesta |
| **Puerto destino** | **demultiplexación**: a qué proceso entregarlo |
| **Longitud** | encabezado **+** datos, en bytes |
| **Checksum** | cubre pseudo-encabezado + encabezado + **datos** |

## 🔑 La cuenta que hay que saber rehacer

De nuestra captura, un datagrama con **24 bytes de datos**:

| Capa | Campo | Valor |
|---|---|---|
| Ethernet | frame on wire | **66** bytes |
| IPv4 | Total Length | **52** |
| IPv4 | Protocol | **17** (UDP) |
| UDP | Source → Destination Port | 55105 → 8000 |
| UDP | **Length** | **32** |
| UDP | Checksum | `0x2c8c` |
| — | Data | 24 bytes |

```
24 (datos)  +  8 (cabecera UDP)  =  32    ← campo Length de UDP
32          + 20 (cabecera IP)   =  52    ← Total Length de IP
52          + 14 (Ethernet)      =  66    ← frame on wire
```

> ⚠️ **El error clásico:** el `Length` de UDP cuenta **el encabezado más los
> datos**, no sólo los datos. Si en un parcial te dan "un datagrama con 100 bytes
> de datos", su `Length` es **108**.

Los 14 bytes de Ethernet son 6 de MAC destino + 6 de MAC origen + 2 de EtherType.

### El datagrama de fin

El que marca el EOF aparece como **`Len=0`** y mide **42 bytes** de trama:
`14 + 20 + 8`, los tres encabezados **sin un solo byte de datos**. Es la prueba
de que el encabezado UDP está siempre, haya o no carga útil.

## La encapsulación, en una frase por capa

1. La aplicación entrega los datos al socket.
2. **UDP** agrega sus 8 bytes con los puertos → queda el *datagrama de usuario*.
3. **IP** agrega sus 20 bytes con las direcciones y pone **`Protocol = 17`** →
   queda el *datagrama IP*.
4. **Ethernet** agrega sus 14 bytes con las MAC → queda la *trama*.

```
[ Ethernet 14 ][ IP 20 ][ UDP 8 ][ datos ]
                 ↑         ↑
         Protocol=17   Puerto destino
         demultiplexa  demultiplexa
         a UDP         al proceso
```

> **Hay dos demultiplexaciones encadenadas.** El campo `Protocol` de IP elige el
> protocolo de transporte; el **puerto destino** de UDP elige el proceso. Por eso
> dos aplicaciones pueden usar el mismo puerto si una es TCP y la otra UDP: son
> espacios de puertos **distintos**.

## El checksum de UDP

Cubre tres cosas: el **pseudo-encabezado**, el encabezado UDP y **los datos**.

El pseudo-encabezado mete las **direcciones IP de origen y destino** en la
cuenta, aunque no formen parte de UDP. Así se detecta un datagrama entregado a
la máquina equivocada. Mide 12 bytes en IPv4 y 40 en IPv6.

| | ¿Obligatorio? |
|---|---|
| UDP sobre **IPv4** | **opcional** — puede ir en 0 |
| UDP sobre **IPv6** | **obligatorio** |

> **Por qué cambió en IPv6:** IPv6 **eliminó el checksum de cabecera**. Si UDP
> tampoco lo calculara, nadie verificaría las direcciones de extremo a extremo.

## Si preguntan

- *"¿Cuál es el datagrama UDP más chico posible?"* → 8 bytes: sólo el encabezado.
  Es el que usamos como marca de fin.
- *"¿Y el más grande?"* → El campo `Length` son 16 bits → 65 535 bytes teóricos.
  En la práctica lo limita la MTU: pasar de 1500 obliga a **fragmentar en IP**, y
  si se pierde un fragmento se pierde el datagrama entero.
- *"¿Dónde se ve que es UDP y no TCP?"* → En `Protocol = 17` del encabezado IP.
  TCP es 6, ICMP 1, ICMPv6 58.

---

[← 26.c sin servidor](TP2-05-26c-Sin-servidor-estados-y-perdida) · [Siguiente: 27.a Programas TCP →](TP2-07-27a-Programas-TCP)
