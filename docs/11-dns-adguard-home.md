# DNS de la red: AdGuard Home

[← Volver al README](../README.md)

Desde el **31 de octubre de 2026**, el servidor tiene **AdGuard Home**: un DNS propio que bloquea anuncios, rastreadores y dominios maliciosos para todos los aparatos que lo usan, y que resuelve hacia fuera **cifrado** (DNS over HTTPS).

![Panel de AdGuard Home: un 25 % de las consultas bloqueadas en las primeras 24 horas](../images/adguard.png)

La captura es de las primeras 24 horas, solo con el PC apuntando a AdGuard: **2.996 consultas, 763 bloqueadas (25 %)**, casi todas telemetría y anuncios, con un tiempo medio de respuesta de 8 ms.

**Por qué AdGuard y no Pi-hole:** bloquean lo mismo con las mismas listas, pero AdGuard trae de serie el DNS cifrado hacia fuera (DoH/DoT) y reglas más flexibles. Además, Homarr tiene un widget para él.

## Cómo está montado

```mermaid
flowchart LR
    PC["PC"] -->|"DNS :53"| AG["AdGuard Home<br/>(IP de casa del servidor)"]
    MOV["iPhone / iPad"] -->|"DNS :53"| AG
    AG -->|"anuncios y rastreadores"| X["0.0.0.0"]
    AG -->|"DoH cifrado"| UP["Quad9 · Cloudflare"]
    subgraph SRV["Servidor"]
        AG
        RES["systemd-resolved<br/>127.0.0.53"]
        TS["Tailscale<br/>MagicDNS"]
    end
```

| Ajuste | Valor | Por qué |
|---|---|---|
| Panel web | Puerto **3002** del servidor | En modo host no hay puertos que mapear: el panel escucha directamente en el suyo |
| DNS | Escucha **solo en la IP de casa del servidor**, puerto 53 TCP/UDP | Ubuntu ya usa el 53 en `127.0.0.53` (systemd-resolved). Así no hay que desactivarlo ni se toca el DNS del propio servidor ni MagicDNS de Tailscale |
| `net.ipv4.ip_nonlocal_bind=1` | En `sysctl` | Para que el contenedor arranque aunque la IP de red llegue un poco después de Docker al encender |
| Servidores de subida | Quad9 y Cloudflare por **DNS over HTTPS**, en paralelo | Consultas cifradas hacia fuera y la respuesta del más rápido |
| Arranque | `9.9.9.9` y `1.1.1.1` | Solo para resolver los nombres de los servidores DoH |
| DNS inverso privado | El router de casa | Para ver nombres de aparatos en lugar de IPs |
| Lista de bloqueo | **HaGeZi Pro** | Buen equilibrio entre bloqueo y pocos falsos positivos. Más adelante, probar Pro++ |

Los volúmenes de AdGuard entran solos en la **copia diaria** de configuraciones, porque la copia recoge todos los volúmenes del proyecto. También está incluido en el kit de mudanza.

**Comprobado:** `nslookup doubleclick.net <IP-del-servidor>` devuelve `0.0.0.0`, es decir, bloqueado.

## Para toda la casa: AdGuard reparte el DHCP (19-nov)

Lo normal sería que el router repartiera AdGuard como DNS por DHCP. **El router del operador no lo permite:** ni el DNS que reparte ni el suyo propio se pueden cambiar ("los configura el operador"). Al principio lo configuré a mano, aparato por aparato.

Desde el 19 de noviembre, el DHCP del router está apagado y lo reparte **AdGuard Home**: cada aparato que se conecta recibe la IP, la puerta de enlace y el DNS con bloqueo, sin tocar nada en él. Para eso hizo falta:

- **IP estática de verdad** en el servidor (netplan), porque ahora es él quien reparte las IPs.
- **AdGuard en modo host**, para que vea los broadcast de la red local. El DNS sigue escuchando solo en la IP de casa del servidor.
- **Abrir el puerto 67/udp** en el cortafuegos: la petición de un aparato que aún no tiene IP sale desde `0.0.0.0` y la regla de la red local no la cubre.
- **Dos reservas**, para el servidor y el PC.

El detalle está en el [registro de cambios](../CHANGELOG.md#19-de-noviembre-de-2026-adguard-home-reparte-el-dhcp).

## Limitaciones

- Un bloqueo por DNS **no quita los anuncios de YouTube o Twitch**, ni los que van dentro de las propias apps: se sirven desde los mismos dominios que el contenido.
- **Si el servidor se apaga, la casa se queda sin DNS ni DHCP.** Los aparatos conservan su IP hasta que caduca la concesión (24 h), y la salida de emergencia es volver a encender el DHCP del router.

## En Homarr

Integración con el panel de AdGuard y widget **DNS Hole** con las consultas y el porcentaje bloqueado.
