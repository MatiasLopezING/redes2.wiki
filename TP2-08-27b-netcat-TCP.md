# 27.b) Interoperar con netcat (TCP)

> *Hacer interactuar los dos programas desarrollados con la herramienta (netcat),
> por ejemplo el cliente contra: `nc -N -l 8000 > /tmp/file-out` o el servidor
> recibiendo desde: `cat /tmp/file-in | nc -N SERVERIP 8000`.*

## Las dos direcciones

```bash
# nuestro emisor contra netcat
#   n33:
nc -N -l 8000 > /tmp/file-out
#   n34:
python3 tcp_send.py 16.0.5.130 8000 /tmp/file-in
```

```bash
# netcat contra nuestro receptor
#   n33:
python3 tcp_recv.py 8000 /tmp/file-out
#   n34:
cat /tmp/file-in | nc -N 16.0.5.130 8000
```

Las **cuatro combinaciones** posibles funcionaron, con hash coincidente.

| Flag | Qué hace |
|---|---|
| `-l` | modo escucha (servidor) |
| `-N` | **cerrar la mitad de escritura (mandar el FIN) al terminar la entrada** |

## Por qué interoperan

> Ninguno define un protocolo de aplicación propio: los dos escriben y leen **un
> flujo de bytes TCP sin estructura**.

## 🎯 La única condición: alguien tiene que mandar el FIN

`tcp_send.py` lo hace con `shutdown(SHUT_WR)`; netcat con **`-N`**. **Los dos
producen exactamente el mismo segmento FIN.**

> **Si olvidás el `-N`, netcat queda colgado para siempre.** No es un bug: TCP
> entrega **bytes**, no "archivos", y no tiene forma de decir dónde termina uno.

### La diferencia con el 26.b, que es el punto del inciso

| | UDP ([26.b](TP2-04-26b-netcat-UDP)) | TCP (acá) |
|---|---|---|
| ¿El receptor termina solo? | **No** — hay que cortarlo a mano | **Sí** |
| ¿Por qué? | el fin es una convención **privada** de cada aplicación | el FIN es **parte del protocolo** |

En UDP nuestro datagrama vacío no significa nada para netcat. En TCP el FIN
significa lo mismo para los dos, **porque está en el RFC**.

> Esa es, en una frase, la diferencia entre un *stream* y un *mensaje*: TCP te da
> bytes, no te dice dónde empieza y termina "una cosa" — pero **sí te dice cuándo
> no hay más**. Delimitar *adentro* del flujo sigue siendo trabajo de la
> aplicación: con una longitud al principio, o con un separador.

## Si preguntan

- *"¿Y si quisieran mandar dos archivos por la misma conexión?"* → Ahí el FIN ya
  no alcanza, porque cierra la conexión entera. Habría que definir un protocolo:
  longitud + contenido, longitud + contenido. Es lo que hace HTTP con
  `Content-Length`.
- *"¿`-N` y `shutdown(SHUT_WR)` son lo mismo?"* → Producen el mismo FIN. La
  diferencia es que `shutdown` deja el socket pudiendo **recibir**, que es lo que
  permite observar el `FIN_WAIT_2` del [27.e](TP2-11-27e-Estados-TCP).

---

[← 27.a Programas TCP](TP2-07-27a-Programas-TCP) · [Siguiente: 27.c inetd →](TP2-09-27c-inetd)
