# 26.b) Interoperar con netcat (UDP)

> *Hacer interactuar los dos programas desarrollados con la herramienta (netcat),
> por ejemplo el cliente contra: `nc -u -l 8000 > /tmp/file-out` o el servidor
> recibiendo desde: `cat /tmp/file-in | nc -u SERVERIP 8000`.*

## Qué demuestra el inciso

Que nuestros programas **hablan UDP y nada más que UDP**. Si interoperan con una
herramienta que no conoce nuestro código, es porque no inventamos ningún
protocolo de aplicación propio.

## Las dos direcciones

```bash
# nuestro emisor contra netcat
#   n33:
nc -u -l 8000 > /tmp/file-out
#   n34:
python3 udp_send.py 16.0.5.130 8000 /tmp/file-in
```

```bash
# netcat contra nuestro receptor
#   n33:
python3 udp_recv.py 8000 /tmp/file-out
#   n34:
cat /tmp/file-in | nc -u 16.0.5.130 8000
```

| Flag | Qué hace |
|---|---|
| `-l` | modo escucha (servidor) |
| `-u` | usar UDP en lugar de TCP |

En las dos direcciones el hash SHA-256 coincidió con el original.

## Por qué interoperan

> Ninguno de los dos define un formato de aplicación: los dos escriben y leen
> **la carga útil cruda del datagrama**. Lo único que hay que compartir es la IP
> y el puerto.

## 🎯 Lo que el inciso realmente enseña

**La interoperabilidad se rompe exactamente en un punto: el fin de archivo.**

Cuando netcat es el que recibe, o el que manda, **no participa de nuestra
convención**:

- `nc -u -l 8000` **nunca termina solo**: no sabe que un datagrama vacío
  significa EOF. Hay que cortarlo con `Ctrl+C`.
- `cat ... | nc -u` **no manda el datagrama vacío** al terminar, así que nuestro
  `udp_recv.py` se queda esperando en `recvfrom()` indefinidamente.

En los dos casos **el archivo llegó completo y con el hash correcto** — los
datos interoperan perfecto. Lo que no interopera es **saber cuándo terminaron**.

> Esta es la demostración más limpia de que **el fin de archivo no es parte de
> UDP**: es una convención privada de cada aplicación, y dos aplicaciones
> distintas no tienen por qué compartirla.

**Compará con el [27.b](TP2-08-27b-netcat-TCP):** ahí la misma prueba sobre TCP
termina sola en las dos direcciones, porque el FIN **sí** es parte del protocolo.

## Si preguntan

- *"¿Entonces su programa está mal?"* → No. El criterio es nuestro, está
  documentado y es determinístico. Lo que la prueba muestra es que **UDP no
  impone ninguno**, así que dos implementaciones distintas se entienden en los
  datos pero no en el fin.
- *"¿Cómo lo harían interoperable de verdad?"* → Habría que definir un protocolo
  de aplicación y que las dos partes lo implementen. Es lo que hacen TFTP o DNS
  sobre UDP: cada uno tiene su propio formato de mensaje con su propio
  delimitador.

---

[← 26.a Programas UDP](TP2-03-26a-Programas-UDP) · [Siguiente: 26.c sin servidor →](TP2-05-26c-Sin-servidor-estados-y-perdida)
