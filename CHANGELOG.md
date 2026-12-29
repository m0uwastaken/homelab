# Registro de cambios

[← Volver al README](README.md)

Cómo ha ido evolucionando el homelab, de lo más reciente a lo más antiguo. Las versiones anteriores de cada parte siguen descritas aquí aunque ya se hayan sustituido.

## 3–26 de diciembre de 2026: arranque en orden y avisos con prioridad

- **Docker espera a los discos** (3-dic). Es el arreglo de fondo de lo que pasó el 27 de noviembre: un añadido a `docker.service` (`Wants` y `After` sobre los montajes) hace que los contenedores no arranquen antes que el disco de datos.
- **Cambio de NVMe** (9-dic). El disco rápido pasa a ser un NVMe de 128 GB. Como es pequeño, la carpeta temporal de las descargas se va al disco grande. Beszel vigila su desgaste, porque es un disco muy usado.
- **duberr daba por fallidos torrents que sí habían entrado** (18-dic). qBittorrent 5.2 responde con JSON al añadir un torrent, y no con el `Ok.` de antes. Corregido.
- **El filtro por país admite varios países** (22-dic). El script que genera la configuración de Caddy trabaja ahora con una lista, no solo con España.
- **Panel de avisos con prioridades** (24-dic). Sustituye al widget de notificaciones de Homarr: cada aviso lleva un color según su prioridad y los críticos se quedan fijados arriba hasta marcarlos como vistos.
- **Vigilante de versiones** (26-dic). Un script sin IA mira cada hora si hay versiones nuevas de los proyectos que sigo y avisa al móvil. Solo lee: no descarga ni instala nada.

## 26 de noviembre – 2 de diciembre de 2026: duberr aprende a buscar solo, Homarr estrena estética y el PC se enciende desde el panel

- **duberr, que ahora busca el castellano él solo y hasta agotar todas las fuentes** (1-dic). Hasta ahora, si Sonarr no encontraba un episodio con castellano, el episodio se quedaba esperando. Ahora un hilo propio, que no frena las mezclas, lo persigue:
  - **Busca por texto en todos los indexadores a la vez**, con el título de Sonarr, los títulos alternativos y **el título en español sacado de Wikidata** (series como «Gravity Falls» o «Los pingüinos de Madagascar» no aparecían nunca con el título original).
  - **Reconoce él mismo lo que encuentra:** episodios sueltos, rangos, «Cap.105» y **packs de temporada**; distingue castellano de latino y de subtitulado, y descarta lo desproporcionado.
  - **Pide la mejor fuente que no haya probado** (Usenet antes que torrent con semillas) con su propia categoría, para no mezclarse con las descargas normales, y si el torrent ya estaba en el cliente, lo adopta en vez de duplicarlo.
  - **Vigila a largo plazo:** un torrent lento pero que avanza se queda el tiempo que haga falta; si pasa 12 horas sin semillas ni pares, o 36 sin avanzar, lo descarta y prueba otra fuente. Los fallos pasajeros (límites de velocidad de un indexador, DNS, un servicio caído) **no cuentan como fuente mala**: se reintenta.
  - **Avisa una sola vez** al móvil cuando a una serie no le queda nada que probar, y sigue mirando cada 72 horas. Con una serie de 40 episodios pendientes, **40/40 pedidos** el primer día.
- **duberr, reintentos automáticos de sincronización** (29-nov). Antes, si un episodio no cuadraba, había que pulsar «Reintentar» con ajustes más suaves, o corregir un desfase constante a mano. Ahora lo hace solo, hasta tres escalones, y solo avisa cuando se acaban. Un desfase que cambia por tramos sigue pidiendo alinearlo a mano.
- **duberr, vídeos «duales» sin etiquetas** (1-dic). Algunos AVI traen dos pistas de audio sin decir cuál es cuál. Ahora compara cada pista con el original del episodio, en ventanas de 5 segundos: el original sale idéntico en un 95–99 % y el doblaje en un 0–5 %, así que se queda con el doblaje. Si no está claro, no guarda nada.
- **Homarr con la estética del PC** (2-dic). Tablero, fondo y tarjetas pasan al estilo **Synthwave Minimal** que usa mi ordenador: acento magenta neón, secundario cian, tipografía monoespaciada y mayúsculas espaciadas en los títulos. Todo el cambio vive en el *Custom CSS* del propio tablero y en los dos colores y el radio del tema; el CSS anterior («aurora») queda guardado para volver atrás. Más en [Homarr](docs/05-panel-homarr.md#estética-synthwave-minimal-2-dic).
- **encenderr, un servicio nuevo para encender el PC desde el panel** (2-dic). Un botón envía el paquete de Wake-on-LAN, avisa al móvil cuando el ordenador responde (o si no ha arrancado en tres minutos) y, ya encendido, puede abrir Claude en él. Un pequeño agente en el PC, sin puertos abiertos, comunica con el servidor por latidos. Solo LAN y Tailscale, y está integrado en Homarr.
- **Docker arrancaba antes que el disco de datos** (27-nov). Tras un reinicio, once contenedores vieron la carpeta de datos vacía (la de debajo del montaje, porque el disco tardó un minuto más en montarse): qBittorrent con todo en «Missing Files», Sonarr y Radarr con «Missing root folder». No se perdió nada y se arregló reiniciando esos contenedores. **El vigía ahora detecta esta situación concreta** y avisa con la orden exacta de reinicio. Que Docker espere al montaje quedó resuelto el 3 de diciembre.
- **Un vídeo que iba a otra velocidad** (26-nov). Dos episodios de un MKV de origen venían marcados a 23,976 fps cuando eran de 29,97: el vídeo duraba 51:47 y el audio 41:26. Se reempaquetaron **sin recodificar** con `mkvmerge` fijando la duración de fotograma. Para encontrar casos así: comparar la última marca de tiempo del vídeo y la del audio con `ffprobe`.
- **Una serie entera, episodio a episodio** (26-nov). 38 episodios con imagen Bluray, castellano, inglés, latino etiquetado y subtítulos, mezclados con duberr y comprobados uno a uno. Me dejó lecciones útiles para duberr (qué hacer con un doblaje que va por escalones y con lo que ya se ha sembrado en un tracker).

## 23 de noviembre de 2026: disco de datos de 10 TB

- **La biblioteca se muda** del Toshiba de 1 TB a un WD Elements de 10 TB. La copia se hizo por USB y el mismo día pasó a SATA, en el hueco del anterior. El Toshiba queda guardado, intacto, por si acaso.
- **Los discos, por su identificador:** las letras (`sda`, `sdb`…) cambian al reiniciar, así que Beszel los busca ahora por `by-id`.

## 17–19 de noviembre de 2026: moubot crece, IA gratuita y Jackett arreglado

- **IA gratuita para todo el homelab:** monté FreeLLMAPI, un servicio que junta en una sola API los niveles gratuitos de varios proveedores (Groq, Google AI Studio, NVIDIA y OpenRouter) y pasa al siguiente cuando uno se queda sin cuota. Habla el mismo idioma que las APIs de OpenAI y de Anthropic, así que lo pueden usar a la vez el chat, los agentes y las herramientas de línea de órdenes.
- **Lo que aprendí probándolo:** Groq responde en 0,2–0,6 s, pero su límite de tokens por minuto se agota tras dos o tres preguntas seguidas. Los modelos rápidos de Google devolvían a menudo «demasiada demanda» (503) y algunos de NVIDIA se quedaban en cola más de 25 s. Por eso el orden de relevo importa: primero Groq, luego OpenRouter, Google y NVIDIA. Y en vez de dejar que el servicio elija solo, fijé los modelos concretos que responden rápido.
- **moubot, el chat del homelab, rehecho:**
  - **Modo Gratis con herramientas:** en vez de recibir un extracto fijo del estado, el modelo puede consultar por su cuenta, solo leyendo, el estado de los contenedores y los discos, el pipeline de descargas (sin nombres), los errores de los logs de una lista cerrada, los informes y mi propia documentación.
  - **Índice de la documentación:** la documentación del homelab está troceada por secciones en un índice de búsqueda de texto completo (SQLite FTS5) que no sale del servidor y se rehace solo cuando cambia un archivo. Sin embeddings: para unos 100 KB en castellano, la búsqueda por palabras basta y no depende de nada.
  - **Las reglas del homelab siempre en el contexto:** en las primeras pruebas, a la pregunta «¿por qué no se actualiza qBittorrent?» un modelo recomendó actualizarlo, cuando está fijado a propósito porque la versión siguiente cuelga la web. Ahora las reglas viajan con cada pregunta y la respuesta es la correcta.
  - **Memoria:** las conversaciones se guardan en el servidor 30 días, se recuperan al recargar y lo antiguo se resume solo. Si una conversación pasa de un modo a otro, el nuevo modelo recibe lo hablado.
  - **Modo Auto:** elige el modo con reglas fijas, sin gastar IA en decidir: consultas → gratis; leer archivos → un modelo pequeño; razonar → uno grande; pedir un cambio → directamente al modo con escritura (con PIN).
  - **Uso a la vista:** un indicador con las respuestas por modo y por proveedor, el tiempo de respuesta y el coste de los modelos de pago a precio de lista.
- **El modo con escritura, más útil y igual de seguro:** reinicia, levanta y reconstruye servicios sin preguntar, pero borrar, mover y copiar pasan por un guardián que revisa cada ruta. Solo deja borrar en carpetas de temporales y copias, y nunca con comodines, órdenes encadenadas ni archivos de claves. Sigue sin poder tirar el stack, borrar volúmenes ni usar `sudo`. Dos tropiezos por el camino:
  - Una orden aprobada con el botón se seguía denegando: la herramienta solo deja escribir dentro de su carpeta de trabajo, aunque la orden esté permitida. Hubo que declarar aparte las carpetas de datos.
  - Para mirar dentro de un contenedor pedía `docker exec`, que está prohibido porque permite cualquier cosa y vuelca contraseñas. Ahora tiene una herramienta propia de solo lectura (variables, red, volúmenes, procesos y archivos de configuración) que tapa los secretos.
- **Orden:** 167 copias de seguridad de archivos editados (las que hago antes de cada cambio) movidas a una carpeta aparte, con la misma ruta y un manifiesto para deshacer. Ya no estorban en las búsquedas.
- **Jackett, arreglado:** los cuatro indexadores llevaban casi un día fallando con errores de proxy y conexiones cortadas a mitad. Las webs respondían bien por el proxy (WARP), así que el problema no era la salida. Con el proxy en modo SOCKS5, Jackett monta un puente interno que era el que cortaba; el contenedor de WARP acepta también proxy HTTP en el mismo puerto, y con ese cambio volvieron los resultados.

## 19 de noviembre de 2026: AdGuard Home reparte el DHCP

- **Por qué:** el router del operador no permite cambiar sus DNS, así que el bloqueo de anuncios había que configurarlo aparato por aparato. Solución: apagar el DHCP del router y que lo haga AdGuard Home, que entrega a cada aparato su propia IP como DNS.
- **IP estática de verdad:** hasta entonces el servidor la tenía por DHCP, con una reserva en el router. Pasó a estar fijada en el propio sistema (netplan), imprescindible porque ahora es él quien reparte las IPs. Se aplicó con `netplan try`, que vuelve atrás solo si se pierde la red.
- **AdGuard en modo host:** el servidor DHCP necesita ver los broadcast de la red local y desde la red interna de Docker no los ve. Al pasar a modo host hubo que fijar en qué IP escucha el DNS (para no chocar con el DNS del propio Ubuntu) y mover el panel a su puerto.
- **Cortafuegos:** hizo falta abrir el puerto 67/udp. La regla general de «toda la red local» no lo cubre, porque la petición inicial de un aparato que aún no tiene IP sale desde `0.0.0.0`.
- **Dos reservas estáticas** (servidor y PC), el mismo rango que usaba el router y la puerta de enlace sigue siendo el router.
- **Un detalle:** el botón «Comprobar si hay servidores DHCP» de AdGuard no sirve dentro de Docker (no puede saber si la IP es estática y solo enseña un aviso rojo, falso). Lo verifiqué por el registro de AdGuard y con `ipconfig /all` en el PC: concesión del servidor, puerta de enlace correcta y `nslookup` de un dominio de anuncios devolviendo `0.0.0.0`.
- **El riesgo:** si el servidor se cae, la casa se queda sin DHCP. Los aparatos conservan su IP hasta que caduca la concesión (24 h) y la salida de emergencia es volver a encender el DHCP del router.

## 11 de noviembre de 2026: primeros servicios propios y agentes

- **subrr:** traduce los subtítulos que ya traen mis series y películas cuando Bazarr no encuentra ninguno, con una cadena de motores de traducción y OCR para subtítulos de imagen. Arreglo del día: al desactivar «saltar si el audio ya está en el idioma», los episodios que se habían saltado vuelven a la cola solos. Más en [Servicios propios](docs/15-servicios-propios.md#subrr-subtítulos-traducidos).
- **duberr:** busca el audio en castellano, lo mide contra el original y lo mezcla con la mejor imagen disponible, sin recodificar y con deshacer durante 14 días. Más en [Servicios propios](docs/15-servicios-propios.md#duberr-el-audio-en-castellano).
- **querr (WIP):** buscador de restaurantes con reparto, en pareja; por ahora solo funciona bien con Just Eat porque el resto de cadenas protege sus APIs.
- **Los tres son herramientas personales** desarrolladas con Claude Code (vibecoding) y tendrán su propio repo más adelante.
- **Agentes (en desarrollo):** vigía sin IA con avisos al móvil, vigilancia del pipeline de descargas, subagentes y supervisor con Claude en solo lectura (apagado). Más en [Agentes](docs/16-agentes.md).

## 3 de noviembre de 2026: CrowdSec, a prueba

- **Consola web de CrowdSec** (plan gratuito): el servidor inscrito; hizo falta reiniciar CrowdSec para que empezara a sincronizar. Una alerta de prueba con una IP de documentación llegó a la consola.
- **Tráfico normal:** las visitas desde el móvil con datos se analizaron sin saltar ninguna alerta.
- **Homarr reorganizado:** apps en una columna a la izquierda y un **panel de CrowdSec** nuevo arriba, con las alertas de 24 h y 7 días, las IPs bloqueadas ahora y las últimas alertas en castellano. Captura del tablero actualizada; las alertas que se ven son de mis propios escáneres. Más en [Homarr](docs/05-panel-homarr.md#cómo-está-ahora-3-nov).
- **Escáner externo** contra mi propio dominio: 51 rutas en 53 segundos, todas con 403 por el filtro por país, y aun así CrowdSec marcó la IP como maliciosa (5 alertas, 4 decisiones). Más en [Acceso remoto y seguridad](docs/03-acceso-remoto-y-seguridad.md#consola-web-y-prueba-con-un-escáner-3-nov).

## 2 de noviembre de 2026: CrowdSec, socket de Docker y una reacción en cadena

- **Primera noche completa de copias, todas correctas:** configuraciones (311 MB, 0 fallos), fotos (8,3 GB sin miniaturas, con el volcado de su base de datos), archivos (867 MB, con el suyo) y la copia cifrada, ya con 2 copias. El disco de copias, sin desconexiones ese día. Más en [Copias de seguridad](docs/12-copias-de-seguridad.md#la-primera-noche-completa-2-nov).
- **CrowdSec:** Caddy escribe sus accesos en JSON (rotando a 20 MB × 5); CrowdSec 1.8.2 los analiza junto con los registros de Jellyfin, y Caddy se recompila con el módulo de CrowdSec, con versiones fijadas (2.11.7 y v0.14.1). Si CrowdSec se cae, el tráfico sigue pasando. Probado con una IP bloqueada a propósito (403) y desbloqueada (200). Añadido a Homarr. Más en [Acceso remoto y seguridad](docs/03-acceso-remoto-y-seguridad.md#crowdsec-bloqueo-automático-2-nov).
- **docker-socket-proxy:** Beszel deja de montar el socket de Docker y pasa a leer a través de un proxy local que solo permite consultas; crear, reiniciar, borrar o ejecutar devuelve 403.
- **Una reacción en cadena en las descargas:** al activar las mejoras automáticas, *Completion* (tolerancia 0 %) rechazaba cada descarga y el gestor de series bajaba de calidad en cada intento: 17 rechazos en ~15 minutos. Perfil reordenado para no bajar nunca de 1080p a 720p y papelera de 30 días activada. No se perdió nada. Más en [Descarga de ISOs](docs/01-descarga-de-isos.md#mejoras-automáticas-una-reacción-en-cadena-2-nov).
- **Importación manual con hardlinks** de 12 episodios que el gestor de series no veía, y tres episodios sin audio en castellano sustituidos (los antiguos, 30 días en la papelera).
- **8 torrents (125 GB) protegidos:** sacados de la biblioteca con un script que deja un hardlink en su sitio y comprueba inodo y tamaño antes de enlazar. 0 bytes extra.

## 1 de noviembre de 2026: Copias fuera de casa, fotos y archivos

- **Copia cifrada fuera de casa** de las configuraciones con restic y rclone: cada noche, 7 diarias y 4 semanales, verificación de una muestra del 5 % los domingos y acceso a la nube limitado a sus propios archivos. Autorizada a mano con `curl` (el servidor no tiene navegador). Más en [Copias de seguridad](docs/12-copias-de-seguridad.md).
- **Immich** (fotos) y **Nextcloud** (archivos), solo por Tailscale; datos en el disco grande, bases de datos en el SSD fuera de los volúmenes; copias diarias al disco de copias con volcados de base de datos. Más en [Fotos y archivos](docs/13-fotos-y-archivos.md).
- **Disco de copias inestable:** dos desconexiones USB. Vigilancia cada minuto con aviso al móvil, Beszel por identificador y copias que no se ejecutan sin el disco montado. Causa aún sin resolver.
- **Jellyfin en la tele LG:** no cargaba; se retiró el plugin Home Screen Sections. Más en [Reproducción multimedia](docs/02-reproduccion-multimedia.md#la-tele-lg-que-dejó-de-cargar-1-nov).
- **Comprobado:** la primera regeneración automática de la lista de IPs de España (4.326 rangos) recargó Caddy sin cortes.

## 31 de octubre de 2026: Asentar el servidor

- **RAM ampliada a 16 GB** (2 × 8 GB DDR4-2400 en doble canal), probada con el diagnóstico de Dell y `memtester`.
- **Discos en su sitio definitivo:** SSD en la bahía óptica, datos por SATA y copias por USB, con la prueba SMART larga del disco de copias superada.
- **Conflicto de IP en Docker** que tumbaba Caddy tras un reinicio: resuelto separando el rango automático de las IPs fijas.
- **46,4 GiB recuperados** volviendo a unir con `jdupes` los hardlinks que perdió la copia, tras medir en solo lectura y probar las opciones en una carpeta temporal.
- **Copia diaria** movida al disco de copias, comprobada con `diff`.
- **Claude Code en el servidor** con Remote Control como servicio de systemd, `CLAUDE.md`, lista de tareas y sin acceso a los archivos de secretos. Más en [Servidor](docs/08-servidor-nuevo.md#claude-code-en-el-servidor).
- **Panel de descargas:** las X rojas falsas, arregladas. **Jellyfin:** tone mapping activado.

## 30–31 de octubre de 2026: Mudanza al OptiPlex

El homelab deja el PC con Windows y pasa a un servidor dedicado. **Sobre el papel es un paso atrás en hardware, pero rinde mucho mejor:** las descargas por Usenet pasan de ~10 a **84,9 MB/s**, el vídeo se transcodifica con la gráfica integrada y los mismos servicios caben con holgura en 8 GB. Y, después de una semana con el PC personal encendido día y noche sufriendo con todos los contenedores, por fin lo puedo apagar. Más en [Servidor](docs/08-servidor-nuevo.md).

- **Preparación (30-oct):** USB de Ubuntu Server 26.04.1 con la huella de la ISO comprobada, llegada del OptiPlex e instalación en el SSD sin LVM.
- **Mudanza (30–31 oct):** `instalar-servidor.sh`; 391 GB copiados sin errores (125 MB/s, 56 min); exportación final en Windows; el servidor hereda la IP fija del PC; `restaurar.sh` con 17 configuraciones y **21 contenedores** arriba; el servidor pasa a ser `homelab` en Tailscale y el PC, `pc`.
- **Comprobaciones:** Homarr en verde, Jellyfin desde fuera, avisos al móvil y **Quick Sync** funcionando (gráfica al ~34 % con una transcodificación forzada).
- **Ajustes de la mudanza:** zona horaria, servicio de Caddy de Windows parado a mano, cortafuegos abierto a las redes de Docker (también en el kit), huella del agente de Beszel, versión de qBittorrent fijada y caché de NZBGet ajustada a 8 GB. Más en [Lo aprendido](docs/08-servidor-nuevo.md#lo-que-aprendí-en-la-mudanza).
- **Seguridad:** contraseñas de todos los servicios aleatorias otra vez y en KeePassXC; administrador de Jellyfin sin acceso remoto; el PC con IP fija y su agente de Beszel abierto solo al servidor.
- **AdGuard Home** como DNS, con HaGeZi Pro y DoH hacia fuera, publicado solo en la IP de casa del servidor para convivir con el DNS de Ubuntu y con Tailscale. El router del operador no deja repartirlo, así que se configura en cada aparato. Más en [AdGuard Home](docs/11-dns-adguard-home.md).
- **Homepage retirado:** Homarr queda como único panel.
- **Provisional:** el disco de datos va por USB hasta que llegue el adaptador para la bahía óptica; el disco de copias aún no está montado.

## 29 de octubre de 2026: Acceso privado con Tailscale

- **Todo el homelab menos Jellyfin por Tailscale**, instalado en el sistema (no en Docker), con el nombre fijo `homelab` y una regla de firewall que solo admite el rango de Tailscale. Hasta ahora, todo lo que no fuera Jellyfin solo se podía usar desde casa. Más en [Tailscale](docs/09-acceso-privado-tailscale.md).
- Los enlaces del panel, de los avisos y de las alertas de Beszel pasan de la IP de casa al nombre de Tailscale.
- **Kit de mudanza:** el servidor instala Tailscale con SSH y toma el nombre `homelab` al restaurar; el PC con Windows pasa a llamarse `pc`.

## 28 de octubre de 2026: TV en directo y la prueba del disco

- **TV en directo** en Jellyfin con un sintonizador nativo y guía, sin publicar las listas (llevan credenciales). Más en [Reproducción multimedia](docs/02-reproduccion-multimedia.md#tv-en-directo).
- **Prueba con NZBGet nativo en Windows:** fuera de Docker Desktop y en el mismo disco, la velocidad pasa de ~10 a 15–25 MB/s. Confirma que el freno es la capa de Docker y el disco SMR, no el PC. Más en [Servidor nuevo](docs/08-servidor-nuevo.md#la-prueba-28-oct).
- **Homarr:** diagnosticado el `ETIMEDOUT` de las notificaciones (timeout de 250 ms de Node con la latencia de WSL2) y su arreglo con `NODE_OPTIONS`.

## 27 de octubre de 2026: Monitorización, contraseñas y alarma

- **Añadido Beszel** para monitorizar recursos: hub en Docker, agente para los contenedores y agente nativo en Windows, con alertas por ntfy y widgets en Homarr. Más en [Monitorización](docs/07-monitorizacion-beszel.md).
- **Tablero de Homarr terminado:** tema "aurora / glass", diseño base de 1200 px y 14 columnas, paneles de descargas arriba, estado de las máquinas, notificaciones, indexadores, reproducciones y lista de apps con puntos de estado. Más en [Homarr](docs/05-panel-homarr.md).
- **Indexadores reorganizados:** fuera los duplicados y los que fallaban en cada búsqueda, detectados con el widget de Homarr.
- **Kit de mudanza:** Beszel incluido; el script de restauración detecta los discos del servidor para la salud SMART.
- **Contraseñas:** todas las de los servicios cambiadas por otras únicas en **KeePassXC**, con un mapa de dónde vive cada una; borradas las copias `.bak` que aún tenían contraseñas. Más en [Contraseñas](docs/03-acceso-remoto-y-seguridad.md#contraseñas-keepassxc).
- **Plan de seguridad por fases** (CrowdSec, docker-socket-proxy, copia fuera de casa, red separada). Más en [Plan](docs/03-acceso-remoto-y-seguridad.md#plan-de-seguridad-por-fases).
- **Añadido Home Assistant** con HACS y la integración **Verisure OWA** para la alarma de casa: panel con alarma, cámaras e historial; usuario propio, 2FA y nunca publicado. Más en [Domótica](docs/10-domotica-home-assistant.md).
- **Documentación:** explicado por qué pasar del PC al OptiPlex no es un paso atrás aunque tenga menos CPU y RAM: el acceso a disco a través de Docker Desktop y que el PC es mi ordenador personal. Más en [Servidor nuevo](docs/08-servidor-nuevo.md#por-qué-no-es-un-paso-atrás).

## 26 de octubre de 2026: Homarr sustituye a Homepage

- **Añadido Homarr v2** como panel principal (puerto 7575). Homepage, el panel usado hasta entonces, sigue funcionando en paralelo.
- **Paneles propios de descargas** (`/nzb` y `/torrents`) en el servicio de avisos, pensados para meterlos en Homarr como iFrame, con fondo transparente y estilo cristal.
- **Arreglados los avisos** de qBittorrent y NZBGet, que llevaban días sin llegar: cambio en el inicio de sesión de qBittorrent 5.2 y dos líneas estropeadas en el script. Más en [Avisos](docs/06-avisos-y-paneles.md#arreglos-del-26-de-octubre).
- Las notificaciones del móvil abren Homarr en lugar de Homepage.
- **Kit de mudanza:** exporta también la configuración de Homarr.
- **Incidente:** borrado accidental de los archivos sueltos de la carpeta del homelab; recuperados los compose, perdidos algunos scripts antiguos.

## 25 de octubre de 2026: Primera versión de esta documentación

Estado del homelab en ese momento:

- **Pila completa en Docker Desktop (Windows):** gestores de biblioteca, Prowlarr y auxiliares, clientes de descarga (Usenet y BitTorrent), Decluttarr, Jellyfin, Seerr, Bazarr y Questarr.
- **Panel:** Homepage, con un widget por servicio y la página "Actividad" incrustada.
- **Avisos al móvil** por ntfy y página "Actividad", en un servicio propio en Python.
- **Acceso remoto** a Jellyfin con Caddy y DuckDNS: solo España, rutas de administración y de bots bloqueadas, alertas de seguridad. Caddy pasó de Docker a servicio de Windows para ver la IP real.
- **Subtítulos** sincronizados automáticamente con Bazarr y ffsubsync, con un script para resincronizar en lote.
- **Servidor nuevo** (Dell OptiPlex 7060 SFF) comprado, discos revisados con SMART y kit de mudanza probado.

## Antes del 25 de octubre de 2026: Puesta en marcha

- **Mediados de octubre:** primera versión de la pila en Docker Desktop. Problemas de rutas (`/downloads` frente a `/data`), del puerto del cliente de BitTorrent y de configuración de Decluttarr.
- **Jellyfin publicado en internet**, primero con Caddy dentro de Docker. Al revisarlo se vio que internet parecía la red de casa y se cerró con reglas en Caddy y las redes de Jellyfin.
- **22 de octubre:** disco C: casi lleno por el disco virtual de Docker (54 GB recuperados), límite de RAM para WSL2 y primera regla de Decluttarr desactivada.
- **23 de octubre:** kit de mudanza probado en el PC real (14 volúmenes, 207 MB).
- **24 de octubre:** Jellyfin con aspecto de plataforma de streaming (plugins y tema), con la compatibilidad revisada aparato por aparato; revisión SMART de los discos del servidor nuevo.
- **Parche** en la extensión *Completion* de NZBGet, que revisaba el archivo equivocado y estropeaba descargas buenas.
