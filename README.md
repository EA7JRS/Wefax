# Wefax

Receptor de radiofacsímil meteorológico (WEFAX, cartas del tiempo por onda corta) por software para Linux, con SDRplay, RTL-SDR, HackRF One o un KiwiSDR de la red. Sigue el horario de las estaciones, sintoniza solo cada emisión y guarda cada carta como imagen.

Wefax · © 2026 Manuel - EA7JRS · GPL-3.0-or-later · parte del ecosistema APRS LoRa+ · hermano de [Navtex](https://github.com/EA7JRS/Navtex)

[![Donar con PayPal](https://img.shields.io/badge/Donar-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/ea7jrs)

> **Aviso.** Este programa es una ayuda. No sustituye a los equipos ni a las publicaciones oficiales, y las cartas recibidas pueden llegar incompletas o deformadas.

> **Estado: versión 0.9.0, en construcción.** Están hechos el descodificador, el programa receptor, la interfaz web, los servicios y una lista de 21 estaciones con sus horarios. **Falta** lo más importante: la prueba con una señal real del aire. El detalle está en [Estado](#estado).

📘 [Normas que contempla](docs/NORMAS.md) · 📝 [Historial de cambios](CHANGELOG.md) · 🏷️ [Notas de la 0.9.0](docs/releases/v0.9.0.md)

## Vista previa

![Carta de prueba descodificada](docs/img/carta_prueba.png)

*Carta de prueba, no recibida del aire: la genera el propio proyecto (`test/make_recording.c`) como la entregaría un receptor, con ruido (10 dB) y el receptor 350 Hz fuera de frecuencia, y la descodifica `wefaxreceiver`. Nunca se ha emitido.*

### Interfaz web

![Cartas recibidas](docs/img/web_cartas.png)

*Las tres cartas son la carta de prueba de arriba, descodificada por `wefaxreceiver` y guardada con el título «MUESTRA» para la captura; el receptor no estaba en marcha. Nada de eso se recibió del aire.*

![Horario de las próximas 24 horas](docs/img/web_horario.png)

![Estaciones](docs/img/web_estaciones.png)

La cabecera es la de la WebUI de APRS LoRa+, con la versión debajo del nombre. Tiene las pestañas **Cartas**, **Horario** y **Estaciones** y, a la derecha, cuatro botones:
- pantalla completa;
- **Configuración** (la rueda): el equipo, lo que se recibe, la predicción de propagación, «Mi posición» y, al final, Acerca de con la tarjeta de actualización;
- **Aspecto**: Automático (de serie: claro de día y oscuro de noche, por el sol en la posición del receptor), Claro, Oscuro o Nocturno, este con la paleta táctica de S.A.T.-APRS+ (ámbar, rojo, verde o azul nocturno), como en Navtex;
- idioma, español o inglés.

## Qué hace

| Función | Detalle |
| :--- | :--- |
| Descodifica el radiofacsímil | Índice de cooperación 576 y 288; 60, 90, 120 y 240 líneas por minuto; negro y blanco a ±400 Hz del centro (±425 Hz en las estaciones que lo usan) |
| Encuentra sola cada carta | Tono de inicio (300 o 675 Hz), enfasado y tono de parada (450 Hz); sin tono de parada, la carta acaba al perderse la señal o al cumplirse su hora |
| Corrige el error del receptor | Mide en el tono de inicio cuánto se desvía de frecuencia el receptor (un RTL-SDR puede irse 700 Hz en 14 MHz) y, en el enfasado, el error de su reloj, para que la carta no salga inclinada |
| Cuatro tipos de receptor | SDRplay (RSP1A, RSP1B, RSP2, RSPdx, RSPdx-R2), RTL-SDR (muestreo directo, conversor integrado o externo), HackRF One (desde 1 MHz) y KiwiSDR por la red |
| Sigue el horario | En modo servicio sintoniza cada emisión de las estaciones elegidas un minuto antes. También puede quedarse en una frecuencia fija |
| Comparte el receptor con Navtex | Puede usar un equipo propio o turnarse con [Navtex](https://github.com/EA7JRS/Navtex): le pide que suelte el receptor antes de cada emisión y se lo devuelve al acabar |
| Guarda las cartas | Imágenes PNG con su fecha, estación, frecuencia y título; lista en una base de datos SQLite |
| Interfaz web | Con la cabecera de la WebUI de APRS LoRa+ (logotipo, versión bajo el nombre y raya de color), botón de pantalla completa y [actualización desde la propia página](#actualizar-desde-la-página). Cartas recibidas con visor, carta en curso, horario de las próximas 24 horas con casilla por emisión, estaciones y ajustes del receptor. Claro, oscuro y noche; español e inglés. Sin contraseña: solo en una red de confianza |
| Solo onda corta | No recibe imágenes de satélite: el WEFAX de los geoestacionarios ya no se emite y lo que hay hoy (LRPT, HRIT) es digital, otro sistema |
| Posición propia | La del GPS (gpsd, como Navtex) o la que se escriba, en Configuración (el botón de la rueda). Con ella las estaciones salen por distancia, con su rumbo, y la frecuencia «automática» se elige según sea de día o de noche en el camino |
| Ayuda para leer la carta | Isobaras, viento, frentes, tipos de carta y escala Beaufort, en la pestaña Cartas |
| Predicción de propagación | Con VOACAP instalado (opcional), calcula para cada estación, frecuencia y hora la fiabilidad del circuito hasta su posición, elige con ella la frecuencia y la enseña en 24 horas. Sin él, sigue la regla de día y noche |
| Descodifica grabaciones | Para probar y para repasar una recepción dudosa |

## Estado

Hecho y comprobado en el PC (`make check`, 266 comprobaciones):

- el descodificador, con señales generadas por las propias pruebas: las cuatro velocidades, los dos índices, ruido, error de reloj de ±60 ppm, receptor 700 Hz fuera de frecuencia, tono de inicio corto, señal que se pierde;
- la cadena entera, de las muestras del receptor a la imagen PNG;
- la base de datos, el horario (con una lista de estaciones inventada para la prueba) y los ajustes;
- el programa `wefaxreceiver` descodificando una grabación generada;
- el receptor KiwiSDR contra un KiwiSDR de pega hecho para la prueba (conexión, sintonía, muestras, carta, «ocupado», contraseña mala, corte);
- el receptor HackRF sin HackRF: el filtro que reduce sus muestras y una emisión entera de 8 bits, con ruido y una emisora fuerte donde se plegaría sobre el canal;
- la interfaz web en un navegador, con una base de datos de muestra (las capturas de arriba).

Comprobado en un equipo real (Debian 13, con la API de SDRplay y librtlsdr): compila, pasa `make check`, se instala, los servicios arrancan y la interfaz se abre desde la red local. El 23-11-2026, con la versión 0.4.0 en ese equipo y VOACAP instalado, la predicción de propagación contesta. La 0.5.0 (HackRF) solo se ha compilado en el PC de desarrollo, contra libhackrf 2023.01.1.

**Sin probar:**

- una señal real del aire, con ningún receptor. El programa compila con RTL-SDR; la parte de SDRplay compila, pero **no se ha usado todavía con un receptor**;
- **un HackRF de verdad**: compila contra su librería y la cadena pasa las pruebas con una emisión generada, pero no se ha abierto ninguno;
- **un KiwiSDR de verdad**: el protocolo está leído del cliente de referencia (kiwiclient), pero no se ha conectado a ninguno;
- el turno con Navtex contra un Navtex en marcha;
- **la lista de estaciones contra el original**: se transcribió con un lector automático y no se ha cotejado línea a línea. Las de EE. UU. salen del horario en texto de cada estación (limpio, una fila por carta) y Tokio del horario de la propia JMA; las demás, del PDF mundial de la NOAA, más propenso a errores, y varias con datos antiguos (Seúl y Bangkok de 2009, Chile de 2010, Sídney de 2014, Pevek de 1997). Compruebe una hora antes de fiarse de ella.

**Sin hacer todavía:**

- la posición de los transmisores de las estaciones nuevas (Asia, Chile, Australia, Canadá): es la de la ciudad que da nombre a la estación, no la del transmisor;
- **Kagoshima y Kyodo News** no son estaciones meteorológicas (pesca y prensa): la fuente no da su velocidad ni qué va en cada frecuencia;
- **Atenas y Múrmansk son dudosas**: de Atenas no está claro si las frecuencias publicadas (4481 y 8105 kHz) son el centro del canal o la portadora (la lista usa 4482,9 y 8106,9, como dice la NOAA); de Múrmansk la propia NOAA duda de que siga emitiendo, y las frecuencias salen de otra lista;
- el enfasado simétrico (mitad blanco, mitad negro) se reconoce, pero se supone que la línea empieza donde el negro pasa a blanco: no he podido leer la recomendación ni hay una señal real con que comprobarlo, así que una carta así puede salir desplazada media línea (lo dice en sus datos: «fase simétrica»);
- la onda larga (Pevek, 148 kHz) no se ha probado, y no todos los equipos bajan hasta ahí.

## Qué hace falta

- Un equipo con Linux (hecho en Debian 13).
- Un receptor que llegue a onda corta (2 a 23 MHz): **SDRplay** con su API 3.15 o posterior, o **RTL-SDR** con muestreo directo (Nooelec NESDR SMArt v5, RTL-SDR Blog V3), conversor integrado (RTL-SDR Blog V4) o conversor externo; o un **HackRF One** (recibe desde 1 MHz, sin conversor); o un **KiwiSDR** de la red, el suyo o uno con permiso de su dueño, sin ningún equipo enchufado ni librería (véase [KiwiSDR](#kiwisdr)).
- Una antena de onda corta (con un KiwiSDR, la antena es la suya).

### Dependencias y librerías

| Paquete de Debian | Para qué | ¿Obligatorio? |
| :--- | :--- | :--- |
| `git`, `build-essential`, `autoconf`, `automake` | Descargar y compilar | Sí |
| `zlib1g-dev` | zlib: comprime las imágenes PNG | Sí |
| `libcjson-dev` | cJSON: la lista de estaciones y la API | Sí |
| `libsqlite3-dev` | SQLite: ajustes y lista de cartas | Sí |
| `libmicrohttpd-dev` | GNU libmicrohttpd: el servidor de la interfaz web | Sí |
| `librtlsdr-dev` | Receptores RTL-SDR | Solo con RTL-SDR |
| `libhackrf-dev` | Receptor HackRF One | Solo con HackRF |
| API de SDRplay 3.15 o posterior | Receptores SDRplay; se baja de [sdrplay.com/api](https://www.sdrplay.com/api/) | Solo con SDRplay |

## Instalación

> **Con qué usuario.** Todas las órdenes de este apartado se dan con **su usuario normal**, no como `root`: las que necesitan permisos de administrador llevan `sudo` delante, y las que no lo llevan no lo necesitan. No abra una sesión de root (`sudo su`, `su -`): `git` protesta en una carpeta que no es suya, `~` deja de ser su carpeta, y los servicios quedarían a nombre de `root`. En cada paso se dice quién lo hace.

| Paso | Quién |
|---|---|
| 1. Dependencias | `sudo` |
| 2. Descargar el código | `sudo` solo para crear `/opt/wefax-src`; el `git clone`, su usuario |
| 3. Compilar · 4. Comprobar | su usuario |
| 5. Instalar los programas | `sudo` |
| 6. Montar los servicios | `sudo` (el servicio corre con su usuario, no con `root`) |
| Actualizar | `git pull` y compilar, su usuario; `make install` y reiniciar, `sudo` |

**1. Dependencias.** *(con `sudo`)* Instala el compilador y las librerías de la tabla de arriba. Las librerías de RTL-SDR y HackRF solo hacen falta si va a usar esos equipos; instalarlas todas no estorba. Si va a usar un SDRplay, instale **antes** su API (se baja de [sdrplay.com/api](https://www.sdrplay.com/api/)): sin ella el programa se compila sin SDRplay.

```bash
sudo apt install git build-essential autoconf automake zlib1g-dev libcjson-dev libsqlite3-dev libmicrohttpd-dev librtlsdr-dev libhackrf-dev curl
```

*Ha ido bien si* acaba sin errores (`0 actualizados…` o la lista de lo instalado).

**2. Descargar el código.** *(su usuario; `sudo` solo para crear la carpeta)* Va en `/opt/wefax-src`, a nombre de su usuario. No en `/opt/Wefax`: esa es la carpeta de la interfaz instalada y de los datos, y se crea sola en el paso 5.

```bash
sudo mkdir -p /opt/wefax-src && sudo chown "$USER" /opt/wefax-src
git clone https://github.com/EA7JRS/Wefax.git /opt/wefax-src
cd /opt/wefax-src
```

*Ha ido bien si* `ls` enseña `configure.ac`, `receiver`, `web_server` y `tools`. **Todos los pasos siguientes se dan desde esta carpeta.**

**3. Compilar.** *(su usuario, sin `sudo`)* La primera orden prepara la compilación, la segunda mira qué librerías hay y la tercera compila. En una Raspberry Pi tarda uno o dos minutos.

```bash
autoreconf -i && automake --add-missing; autoreconf
./configure
make
```

*Ha ido bien si* `./configure` acaba con una línea como `receivers: SDRplay yes, RTL-SDR yes, HackRF yes` (compruebe que su equipo dice `yes`; si dice `no`, falta su librería del paso 1: instálela y repita este paso) y `make` termina sin la palabra `Error`.

**4. Comprobar (opcional).** *(su usuario)* Pasa las pruebas del descodificador, la cadena hasta la imagen, la base de datos y el horario. No toca la instalación ni necesita radio.

```bash
make check
```

*Ha ido bien si* el resumen dice `# FAIL:  0`.

**5. Instalar los programas.** *(con `sudo`)* Copia los dos programas a `/usr/local/bin` y la interfaz web, las cartas y la base de datos a `/opt/Wefax`. Si ya había una instalación, conserva sus datos.

```bash
sudo make install
```

*Ha ido bien si* existe `/opt/Wefax/build/index.html`.

**6. Montar los servicios.** *(con `sudo`)* Crea los servicios de systemd, los deja a nombre de **su usuario** (el que ejecuta `sudo`; nunca `root`), los arranca y los deja puestos para cada arranque del equipo. También anota de qué carpeta se actualizará con el botón de la página. Se puede repetir cuantas veces haga falta: no borra nada y conserva `/etc/default/wefax`.

```bash
sudo sh tools/instalar-servicios.sh
```

*Ha ido bien si* al final dice `wefax-web: active` y `wefax-receiver: active`, y «Actualización desde la página (Configuración): sí, desde /opt/wefax-src». Si dice que el cortafuegos no abre el puerto, da también la orden para abrirlo.

**7. El puerto.** La página queda en el **8081**. Si ese puerto ya lo usa otro programa (Navtex usa de serie el 8080 y Wefax el 8081), cámbielo en `/etc/default/wefax` (línea `WEB_PORT=`) y reinicie: `sudo systemctl restart wefax-web`. Si hay cortafuegos, ábralo a su red local (ponga su rango: `10.0.0.0/8`, `172.16.0.0/12` o `192.168.0.0/16`):

```bash
sudo ufw allow from 192.168.0.0/16 to any port 8081 proto tcp
```

**8. Abrir la interfaz:** `http://<equipo>:8081/` desde cualquier equipo de la red. Elija las estaciones en la pestaña **Estaciones**. El equipo se elige en **Configuración** (el botón de la rueda de la cabecera); allí mismo se marca **Encendido** y, si no hay GPS, se escribe la posición. Hasta entonces el receptor no toca ningún equipo.

**Si algo no arranca:** `systemctl status wefax-web --no-pager` y `journalctl -u wefax-receiver -n 30 --no-pager` dicen por qué.

### Comprobar la instalación

Un guion repasa todo y dice qué está bien y qué falta: los paquetes para compilar, los programas y sus librerías, el receptor (API de SDRplay, equipos enchufados), la carpeta de datos, la carpeta del código y su versión, los servicios, el puerto y la versión que responde la página. Solo lee, no cambia nada y no enseña contraseñas, así que su salida se puede pegar tal cual para pedir ayuda.

```bash
cd /opt/wefax-src
sh tools/comprobar.sh
```

Con su usuario, sin `sudo`. Cada línea sale como `[ OK ]`, `[AVISO]` (no impide funcionar, o es opcional) o `[FALTA]` (hay que arreglarlo; la propia línea dice cómo), y al final hay un resumen.

### Actualizar

Hay dos formas, y hacen lo mismo: el botón de la página (Configuración > **Actualización**, véase [Actualizar desde la página](#actualizar-desde-la-página)) o estas órdenes. La primera vez que se pasa de una versión sin botón, hay que hacerlo a mano.

Desde la carpeta del código y **con su usuario**, no como `root`; solo los pasos 4 a 6 llevan `sudo`:

```bash
cd /opt/wefax-src
```

1. **Bajar lo nuevo:**

   ```bash
   git pull
   ```

   Debe listar los archivos que cambian, o decir «Ya está actualizado».

2. **Compilar:**

   ```bash
   autoreconf -i && automake --add-missing; autoreconf
   ./configure && make
   ```

3. **Comprobar (opcional):** `make check`.

4. **Instalar:**

   ```bash
   sudo make install
   ```

5. **Servicios:** repítalo siempre; no cuesta nada y recoge cualquier cambio de los servicios.

   ```bash
   sudo sh tools/instalar-servicios.sh
   ```

6. **Reiniciar:**

   ```bash
   sudo systemctl restart wefax-web wefax-receiver
   ```

7. **Comprobar la versión:** recargue la página con Ctrl+F5; la versión se lee bajo el nombre, en la cabecera. Desde el terminal (con su puerto, si lo cambió): `curl -s http://127.0.0.1:8081/api/about` responde `{"version":"…"}`.

Las cartas y los ajustes se conservan: la actualización solo sustituye los programas y la interfaz.

**Fallos corrientes al actualizar**

| Lo que sale | Por qué | Qué hacer |
|---|---|---|
| `fatal: no es un repositorio git` | Está en `/opt/Wefax` (los datos), no en la carpeta del código | `cd /opt/wefax-src` |
| `make: No hay ninguna regla para construir el objetivo 'install'` | Lo mismo: esa carpeta no tiene el código | `cd /opt/wefax-src` |
| `fatal: detected dubious ownership` | Está como `root` en una carpeta de su usuario | Salga de root (`exit`) y repita con su usuario |
| *Buscar actualización* dice «el servidor respondió 500», o no se guardan mensajes o ajustes | Se instaló desde una sesión de root y `/opt/Wefax` quedó a nombre de `root`: el servicio, que corre con su usuario, no puede escribir | `ls -ld /opt/Wefax` lo enseña. Arreglo: `sudo chown $USER /opt/Wefax /opt/Wefax/charts` (o `sudo sh tools/instalar-servicios.sh` desde la carpeta del código). En adelante, instale con su usuario y `sudo`: los instaladores avisan si se lanzan desde una sesión de root |
| `sudo: tools/instalar-servicios.sh: command not found` | Falta `sh` delante (en versiones antiguas el guion no era ejecutable) | `sudo sh tools/instalar-servicios.sh` |
| Sigue saliendo la versión anterior | No se reiniciaron los servicios, o el navegador guarda la página vieja | Paso 6 y Ctrl+F5; si no, `make clean && make` y repita desde el 4 |
| `git pull` dice que hay cambios locales | Se tocó algún archivo del código | `git status` los enseña; `git stash` los aparta |

**Si el código está en la propia `/opt/Wefax`** (instalaciones muy antiguas): a mano funciona, pero el botón de la página no. `git status` enseña como archivos sin seguir `Wefax.db`, `build/`, `charts/`, `itshfbc/` y `propagacion.json`: son sus datos, la interfaz instalada y VOACAP. No los borre ni use `git clean`.

### Si el código está en otra carpeta

Las instalaciones anteriores lo tienen en la carpeta personal (`~/Wefax`). Para llevarlo a `/opt/wefax-src` sin perder nada, con su usuario (no como `root`: `~` sería `/root`):

```bash
sudo mv ~/Wefax /opt/wefax-src
cd /opt/wefax-src
sudo sh tools/instalar-servicios.sh
```

La última orden anota la carpeta nueva para el botón de actualizar de la página. Los datos de `/opt/Wefax` no se tocan.

### Desinstalar

Con su usuario, desde la carpeta del código; las dos órdenes llevan `sudo`.

```bash
sudo sh tools/instalar-servicios.sh --quitar     # para y retira los servicios
sudo make uninstall                              # quita los programas de /usr/local/bin
```

`/opt/Wefax` (cartas y ajustes) y `/etc/default/wefax` no se borran: quítelos a mano si ya no los quiere.

## Actualizar desde la página

En **Configuración** (el botón de la rueda), al final, hay una tarjeta **Actualización**: *Buscar actualización* mira en GitHub si hay una versión nueva y *Actualizar ahora* la descarga, la compila, la instala y reinicia los servicios. La página se recarga sola al acabar. Es lo mismo que los pasos de [Actualizar](#actualizar), sin terminal.

- **Cómo funciona.** La interfaz web no tiene privilegios y no actualiza nada: solo deja una petición en `/opt/Wefax/actualizar.pedido`. systemd (`wefax-update.path`) la ve y arranca como root el ayudante `/usr/local/share/wefax/actualizar.sh`, que hace el trabajo y lo va contando en `/opt/Wefax/actualizacion.json`; el detalle de la compilación queda en `/opt/Wefax/actualizacion.log`. El código se descarga y se compila con el dueño de la carpeta del código; solo la instalación va como root.
- **Aviso y actualización automática** (como en la WebUI del iGate APRS LoRa+). En la misma tarjeta: *Avisar cuando haya una versión nueva* (encendido de serie) y *Modo* **Manual** (de serie) o **Automática**, con su franja horaria (de serie de 03:00 a 05:00, hora local del equipo; puede cruzar la medianoche; con las dos horas iguales no hay franja y no instala). Con el aviso o el modo automático, el servidor web pide al ayudante que mire en GitHub a los dos minutos de arrancar y cada seis horas; si hay versión nueva, lo dice arriba en Cartas. En automático pide instalarla dentro de la franja, con el reloj del equipo en hora, y no lo intenta dos veces con la misma versión: si falla, queda la anterior y la tarjeta dice por qué. Al instalar se reinician los servicios y la carta que se esté recibiendo en ese momento se pierde: por eso la franja. Ajustes `update.notify` (`on` / `off`), `update.mode` (`manual` / `auto`), `update.from` y `update.to` (0 a 23); cambiarlos no hace resintonizar al receptor.
- **Qué hace falta.** Que el código sea un clon de git y haber ejecutado desde su carpeta `sudo sh tools/instalar-servicios.sh` con esta versión o una posterior (la primera vez, a mano: es lo que monta el ayudante). Internet.
- **De dónde actualiza.** Solo de la carpeta y del origen de git que había al montar los servicios, y de la rama en la que esté. Si en la carpeta hay cambios propios, no los pisa: lo dice y no actualiza.
- **El código, fuera de la carpeta de datos.** Si el código está dentro de `/opt/Wefax`, el botón se niega: la interfaz web puede escribir ahí, y un código que ella pudiera tocar no debe compilarse e instalarse como root. Clónelo en otra carpeta (por ejemplo `/opt/wefax-src`) y ejecute desde ella `tools/instalar-servicios.sh`.
- **Sin contraseña.** Como el resto de la página: cualquiera de la red puede pulsar el botón. Lo único que consigue es instalar la última versión publicada y reiniciar los servicios (lo que se esté recibiendo en ese momento se pierde).
- **Si falla** (sin red, no compila), sigue en marcha la versión anterior y la tarjeta dice por qué.

**Probado** con repositorios de pega (al día, versión nueva, cambios propios, origen cambiado, código dentro de la carpeta de datos, y una actualización entera desde el navegador, sin instalar). **Sin probar en un equipo con systemd**: las unidades `wefax-update.path` y `wefax-update.service` no se han ejecutado todavía.

## Servicios

| Servicio | Qué hace |
| :--- | :--- |
| `wefax-web` | La interfaz web y la API, en el puerto 8081 |
| `wefax-receiver` | El receptor: siempre en marcha, pero no toca ningún equipo hasta que se enciende en la web |
| `wefax-update.path`, `wefax-update.service` | La [actualización desde la página](#actualizar-desde-la-página): el segundo solo arranca cuando se pide, y es el único que va como `root` |
| `wefax-manchas.timer` | Una vez al día lee de la NOAA el número de manchas solares para VOACAP (necesita Internet y `curl`) |

La interfaz web y el receptor no se ejecutan como `root`. El puerto, la dirección de escucha y el gpsd de la interfaz web están en `/etc/default/wefax`. Navtex usa el puerto 8080 y Wefax el 8081: pueden convivir en el mismo equipo. Si cambia los puertos (`WEB_PORT` en cada `/etc/default`), dígale a Navtex dónde está Wefax (`NAVTEX_WEFAX_PORT` en `/etc/default/navtex`) y ponga el puerto nuevo de Navtex en *Receptor > Compartir el equipo con Navtex*.

**Receptor compartido.** Un equipo solo lo puede usar un programa a la vez. Si el receptor dice «Sin equipo», lo tiene otro programa (Navtex, SDRconnect, SDR++) o está desconectado; lo reintenta cada 15 segundos. Desde la 0.8.0 el estado nombra al que puede tenerlo («puede tenerlo SDRconnect»); es una pista sacada de los programas en marcha, no una certeza. Con [Navtex](https://github.com/EA7JRS/Navtex) puede turnarse solo: en Configuración, «Compartir el equipo con Navtex».

**SDRconnect y el CAT del rotor.** SDRconnect tiene dos programas sobre el mismo SDRplay: el modo servidor (`SDRconnect --server`, puerto 50000) y la API WebSocket (`SDRconnect_headless --websocket_port=5454`), que es la que usa el CAT de [APRS LoRa+ Rotor](https://github.com/EA7JRS/APRS-LoRa-Plus-Rotor). Ninguno puede ir a la vez que un receptor de Wefax con ese SDRplay: si el rotor contesta `catset: rejected`, lo más probable es que Wefax tenga el receptor y SDRconnect esté parado. Para tenerlo todo a la vez, Wefax necesita otro receptor (RTL-SDR, HackRF o KiwiSDR). Detalle en [CAT.md del rotor](https://github.com/EA7JRS/APRS-LoRa-Plus-Rotor/blob/main/docs/CAT.md#sdrconnect-en-linux-sin-pantalla-dos-programas-y-dos-puertos).

Registro en vivo: `journalctl -u wefax-receiver -f`

## Comandos

### Servicios

| Comando | Qué hace |
| :--- | :--- |
| `systemctl is-active wefax-web wefax-receiver` | Dice si los dos están en marcha |
| `systemctl status wefax-web` | Estado y últimas líneas de la interfaz web |
| `sudo systemctl restart wefax-web` | Reinicia la interfaz web (tras cambiar `/etc/default/wefax` o actualizar) |
| `sudo systemctl restart wefax-receiver` | Reinicia el receptor |
| `sudo systemctl stop wefax-receiver` | Suelta el equipo, por ejemplo para usarlo con otro programa |
| `journalctl -u wefax-receiver -f` | Registro en vivo del receptor: sintonía, tonos y cartas guardadas |
| `journalctl -u wefax-web -n 50` | Últimas 50 líneas de la interfaz web |
| `sudo sh tools/instalar-servicios.sh --usuario <nombre>` | Vuelve a montar los servicios, con ese usuario |
| `sudo sh tools/instalar-servicios.sh --quitar` | Para y retira los servicios |

### `wefaxreceiver`: el receptor

El servicio lo arranca con `-q -n`. A mano sirve para probar un equipo, escuchar una frecuencia o descodificar una grabación (pare antes el servicio si usa el mismo equipo).

| Opción | Qué hace |
| :--- | :--- |
| `-h` | Ayuda |
| `-n` | Servicio: sigue el horario y los ajustes de la base de datos |
| `-k <kHz>` | Se queda en esa frecuencia (la asignada: el centro del canal) |
| `-s sdrplay` \| `rtlsdr` \| `hackrf` \| `kiwi` \| `file` | Tipo de equipo |
| `-K <equipo[:puerto]>` | Un KiwiSDR de la red como receptor (puerto 8073) |
| `-W <contraseña>` | Su contraseña, si la pide |
| `-l <lpm>` | Líneas por minuto esperadas: 60, 90, 120 (de serie) o 240 |
| `-m` | Manual: toma líneas ya, sin esperar un tono de inicio (emisión cogida a medias); `-I 288` para ese índice |
| `-o <carpeta>` | Escribe las cartas ahí y no toca la base de datos |
| `-b` | Alimenta la antena por el coaxial |
| `-p A` \| `B` \| `C` | SDRplay: toma de antena |
| `-G <paso>`, `-R <dB>` | SDRplay: paso de reducción de la ganancia de RF (0, toda; de serie 2) y reducción fija de la de FI, de 20 a 59 dB (de serie, automática) |
| `-S <serie>` | Elige el equipo por su número de serie |
| `-i`, `-D`, `-u`, `-g`, `-P` | RTL-SDR: número de equipo, muestreo directo, conversor externo, ganancia y corrección en ppm |
| `-r 1` | RTL-SDR: pide al equipo 252000 muestras/s, como antes de la 0.7.0, en vez de 1008000 con filtro (de serie) |
| `-L`, `-V`, `-A` | HackRF One: ganancia de FI (0 a 40 dB, de 8 en 8), ganancia de banda base (0 a 62 dB, de 2 en 2) y amplificador de RF |
| `-f <archivo>` | Descodifica una grabación: I/Q a 252000 muestras/s (`.wav` de 16 bits o 8 bits sin signo) |
| `-O <Hz>` | Dónde está el canal en la grabación respecto a su centro (de serie, 20000) |
| `-t` | Reproduce la grabación a velocidad real |
| `-q` | Solo lo importante |

```bash
wefaxreceiver -s rtlsdr -k 7880        # escuchar 7880 kHz con un RTL-SDR; las cartas, en la carpeta actual
wefaxreceiver -k 13882.5 -o cartas     # con un SDRplay
wefaxreceiver -K kiwisdr.local -k 7880 # con un KiwiSDR de la red
wefaxreceiver -f grabacion.wav         # descodificar una grabación
```

**La frecuencia** es la asignada, que es el centro del canal: negro 400 Hz por debajo y blanco 400 Hz por encima. Con un receptor de banda lateral superior se sintonizaría 1,9 kHz por debajo; aquí no hace falta restar nada.

### `wefaxwebserver`: la interfaz web y la API

```bash
wefaxwebserver [puerto] [dirección]
```

| Argumento | Qué es |
| :--- | :--- |
| `puerto` | Puerto TCP (de serie, 8081) |
| `dirección` | Dirección IPv4 en la que escucha (de serie, todas); `127.0.0.1` para solo este equipo |

Como servicio toma el puerto, la dirección y el gpsd de `/etc/default/wefax` (`WEB_PORT`, `WEB_ADDRESS`, `WEFAX_GPSD`); tras cambiarlos, `sudo systemctl restart wefax-web`.

### Compilación

| Comando | Qué hace |
| :--- | :--- |
| `autoreconf -i && automake --add-missing; autoreconf` | Genera `configure` (tras clonar o actualizar) |
| `./configure` | Comprueba las librerías y prepara la compilación |
| `make` | Compila `wefaxreceiver` y `wefaxwebserver` |
| `make check` | Pasa las pruebas (266 comprobaciones) |
| `sudo make install` | Instala los programas, la interfaz y la lista de estaciones; conserva cartas y ajustes |
| `sudo make uninstall` | Quita los programas |
| `make clean` | Borra lo compilado |

### Consultas rápidas

```bash
curl -s http://127.0.0.1:8081/api/about                   # versión
curl -s http://127.0.0.1:8081/api/status                  # qué hace el receptor
curl -s http://127.0.0.1:8081/api/next                    # emisión en curso o la siguiente
curl -s "http://127.0.0.1:8081/api/charts?limit=10"       # las diez últimas cartas, en JSON
curl -s -o carta.png http://127.0.0.1:8081/chart/1.png    # guardar la carta número 1
curl -s http://127.0.0.1:8081/api/gps                     # posición que da gpsd
ss -tulpn | grep -E "8081|wefax"                          # ¿está escuchando?
```

### Dónde está cada cosa

| Ruta | Qué hay |
| :--- | :--- |
| `/usr/local/bin/wefaxreceiver`, `/usr/local/bin/wefaxwebserver` | Los dos programas |
| `/opt/Wefax/Wefax.db` | Ajustes, estado y lista de cartas (SQLite) |
| `/opt/Wefax/charts/AAAAMMDD/` | Las cartas, en PNG; `charts/live.png` es la que se está recibiendo |
| `/opt/Wefax/build/` | La interfaz web y `estaciones.json` |
| `/opt/Wefax/itshfbc/`, `/opt/Wefax/propagacion.json` | Datos de VOACAP y su tabla (solo si se instala) |
| `/etc/default/wefax` | Puerto, dirección de escucha y gpsd de la interfaz web |
| `/usr/local/share/wefax/` | El lector de manchas solares, el ayudante de actualización y de qué carpeta actualiza |
| `/opt/Wefax/actualizacion.json`, `actualizacion.log` | Cómo fue la última actualización desde la página |
| `/etc/systemd/system/wefax-web.service`, `wefax-receiver.service` | Los servicios |

### KiwiSDR

Un [KiwiSDR](http://kiwisdr.com) es un receptor de onda corta (0 a 30 MHz) que se usa por la red; puede ser el suyo o el de otra persona. En **Receptor > Equipo** elija *KiwiSDR* y escriba su nombre o dirección, el puerto (8073) y la contraseña si la pide.

- **Cuándo se conecta.** Siguiendo el horario, un minuto antes de cada emisión, y lo deja al acabar. Con una frecuencia fija se queda conectado.
- **Los públicos tienen dueño y límites.** Limitan el tiempo de cada visitante y cortan ellos; si están llenos, Wefax lo dice en su registro y vuelve a probar al minuto. Para un uso continuo, use uno propio o pida permiso.
- **La posición es la del KiwiSDR.** La propagación y la frecuencia automática deben calcularse desde donde está el receptor, no desde su GPS: la página enseña la posición que dice el KiwiSDR y un botón para usarla.
- **Qué se le pide.** Modo I/Q de 12 kHz centrado en el canal, sin compresión; Wefax hace el resto. La antena y la ganancia son cosa del KiwiSDR.
- **Sin cifrar.** La conexión es `ws://` y la contraseña se guarda como un ajuste más, a la vista de quien abra la página.

![El KiwiSDR en Configuración](docs/img/web_kiwi.png)

El protocolo es el del cliente de referencia, [kiwiclient](https://github.com/jks-prv/kiwiclient), leído de su código; no se copia nada de él. **Sin probar con un KiwiSDR de verdad.**

### SDRplay

En el RSPdx y el RSPdx-R2 se elige la toma de antena (A, B o C); la alimentación por el coaxial solo existe en la toma B.

**Ganancia** (desde la 0.8.0, en Configuración). El SDRplay tiene dos etapas y las dos se pueden fijar:

| Ajuste | Qué es | De serie |
| :--- | :--- | :--- |
| Ganancia de RF: paso de reducción | El atenuador de la entrada (LNA). El paso 0 es toda la ganancia y cada paso quita más. Cuántos pasos hay depende del modelo y de la banda | Paso 2 |
| Ganancia de FI | Automática (el AGC del equipo) o una reducción fija de 20 a 59 dB | Automática |

Suba el paso de RF si una emisora cercana o una antena activa saturan el receptor; bájelo con una antena corta. Mientras recibe, el estado enseña la reducción que el equipo dice estar aplicando en cada etapa, en dB. Si el equipo no admite el paso elegido, el receptor arranca con el de serie y lo dice. En la línea de órdenes, `-G <paso>` y `-R <dB>`. **Sin probar con un SDRplay**: en el PC solo se pudo comprobar que compila contra unas cabeceras de pega.

### RTL-SDR

Desde la 0.7.0 el RTL-SDR se muestrea a 1 008 000 muestras/s y el programa filtra y se queda con una de cada cuatro, en vez de pedirle las 252 000 con las que trabaja el resto. Es una mejora de **bartelvdh** en su receptor de NAVTEX, donde vio que un RTL-SDR «da malos resultados» a 252 000 muestras/s; de él viene también el filtro de FI del sintonizador a 350 kHz, que solo actúa cuando la antena pasa por el sintonizador (RTL-SDR Blog V4, conversor externo), no en muestreo directo. La ganancia sigue siendo automática salvo que se indique otra.

Si con su equipo fuese peor, **Receptor > Muestreo** vuelve a las 252 000 muestras/s. **Sin probar con señal real**: solo que el filtro deja pasar el canal y quita lo que se plegaría sobre él.

### HackRF One

Un [HackRF One](https://github.com/greatscottgadgets/hackrf) recibe desde 1 MHz, así que llega a las cartas de onda corta sin conversor. En **Receptor > Equipo** elija *HackRF One*.

- **Qué hace falta.** `sudo apt install libhackrf-dev hackrf` **antes** de compilar (`./configure` debe decir `HackRF yes`), y que el usuario de los servicios pueda abrir el USB: el paquete `hackrf` instala la regla de udev, que da acceso al grupo `plugdev` (`sudo usermod -aG plugdev <usuario>` y reinicie el servicio). `hackrf_info` debe ver el equipo.
- **Ganancias, a mano.** No tiene ganancia automática. La de FI va de 0 a 40 dB de 8 en 8 y la de banda base de 0 a 62 dB de 2 en 2: empiece con 16 y 20 y suba la de banda base si las cartas salen con nieve. El amplificador de RF, mejor apagado en onda corta con una antena grande.
- **Ocho bits.** Sus muestras son de 8 bits y su entrada es ancha: con emisoras fuertes cerca se satura antes que un SDRplay. Un filtro de paso de banda de HF ayuda.
- **Onda larga, no.** Las frecuencias por debajo de 1 MHz (Pevek, 148 kHz) quedan fuera de su margen: Wefax lo dice y no lo intenta.
- **Solo recibe.** El HackRF puede emitir, pero Wefax no tiene nada que lo ponga a emitir.
- **Cómo se usa.** Se le piden 2 016 000 muestras por segundo, 20 kHz por debajo del canal, y un filtro se queda con una de cada ocho: las 252 000 del resto del programa. Lo que caería sobre el canal al reducir queda más de 70 dB por debajo.

![El HackRF One en Configuración](docs/img/web_hackrf.png)

*Captura de un equipo de pruebas sin HackRF enchufado, con una estación de muestra; se tomó antes de numerar la versión, por eso la cabecera dice v0.4.0.*

**Sin probar con un HackRF de verdad**: compila contra libhackrf 2023.01.1 y la cadena (filtro, canal y descodificador) pasa `make check` con una emisión generada.

### Lista de estaciones

`web_server/build/estaciones.json` se hace con `python3 tools/estaciones/generar.py` a partir de los archivos de texto de `tools/estaciones`, uno por estación. Las cinco de EE. UU. se transcribieron de los [horarios por estación del National Weather Service](https://www.weather.gov/marine/radiofax_charts) (`hfmarsh.txt`, `hfgulf.txt`, `hfreyes.txt`, `hfak.txt`, `hfhi.txt`; datos del 12 de diciembre de 2024); Tokio, del [horario de la JMA](https://www.data.jma.go.jp/common/177jmh/JMH-ENG.pdf) (enero de 2022); las demás (Hamburgo, Northwood, Atenas, Múrmansk, Kagoshima, Pevek, Seúl, Bangkok, Kyodo News, Cantón, Valparaíso, Punta Arenas, Sídney de Nueva Escocia, Charleville y Wiluna), de [«Worldwide Marine Radiofacsimile Broadcast Schedules»](https://www.weather.gov/media/marine/rfax.pdf) (edición del 7 de marzo de 2025), que son todas las que trae. Las que esa publicación da por cerradas (Iqaluit, Resolute, Inuvik, Wellington) van en `cerradas.csv` y la pestaña Estaciones las nombra aparte. Cada archivo dice su origen y su fecha. Para ver qué otras estaciones hay en el mundo y cuáles han dejado de emitir, la [lista de radiofacsímil de DX Info Centre](https://www.dxinfocentre.com/rafax.htm) (W. R. Hepburn) está al día; no se copia aquí, pero las frecuencias de las estaciones se han contrastado con ella. Para corregir una hora o añadir una estación, edite su archivo y vuelva a generar.

### Probar sin radio

```bash
gcc -O2 -o make_recording test/make_recording.c -lm
./make_recording prueba.wav 400 10 350    # 400 líneas, 10 dB de señal, receptor 350 Hz fuera
wefaxreceiver -f prueba.wav
```

## API

Sin contraseña. Los cambios piden `POST` y la cabecera `X-Wefax` (así una página de otro sitio no puede hacerlos desde el navegador).

| Ruta | Qué da |
| :--- | :--- |
| `GET /api/about` | La versión |
| `GET /api/update` | Si hay una versión nueva y cómo va una actualización |
| `POST /api/update/check` o `/install` | Pide al ayudante que mire si hay versión nueva, o que la instale |
| `GET /api/status` | Qué hace el receptor: estado, frecuencia, descodificador, próxima emisión |
| `GET /api/next` | La emisión en curso o la siguiente de las estaciones seguidas, con la frecuencia elegida, por qué (`n` noche, `t` crepúsculo, `d` día, `m` la de en medio) y la distancia |
| `GET /api/charts?since=<id>&limit=<n>` | Las cartas recibidas, la más nueva primero |
| `GET /api/settings` | Los ajustes |
| `GET /api/gps` | La posición que da gpsd |
| `GET /api/propagation` | La tabla de VOACAP de las estaciones de la lista (vacía si no la hay) |
| `GET /api/propagation/state` | Si se pueden hacer predicciones y, si no, por qué |
| `GET /api/voacap?lat=&lon=&khz=&kw=` | Un circuito de un transmisor a este receptor: fiabilidad y señal sobre ruido de 24 horas |
| `GET /chart/<id>.png` | Una carta |
| `GET /live.png` | La carta que se está recibiendo |
| `GET /estaciones.json` | Estaciones, frecuencias y horarios |
| `POST /api/settings/<nombre>/<valor>` | Cambia un ajuste (`-` como valor lo deja vacío) |
| `POST /api/charts/keep/<id>/<0\|1>` | Marca una carta para conservarla, o le quita la marca |

La usan [Navtex](https://github.com/EA7JRS/Navtex) (la predicción para 4209,5 kHz), [S.A.T.-APRS+](https://github.com/EA7JRS/sat-aprs) (el circuito de onda corta y el aviso de tiempo espacial) y, en preparación, la app APRS LoRa+ para Android (cartas, horario y circuito).

## Posición por GPS

La interfaz web lee la posición de gpsd: de serie, el del propio equipo (`127.0.0.1:2947`), el mismo que usa Navtex. Se cambia o se quita con `WEFAX_GPSD` en `/etc/default/wefax`. El servidor solo lee; no envía nada al GPS. La posición se muestra en el recuadro «Posición GPS» y decide el aspecto «Automático» (claro de día, oscuro de noche). Sin GPS se puede escribir en la pestaña Estaciones (grados decimales o localizador).

**Para qué sirve la posición.** En onda corta la distancia no decide si una estación se recibe, así que Wefax no habla de «alcance». La usa para tres cosas: ordenar las estaciones de cerca a lejos, dar la distancia y el rumbo, y elegir la frecuencia «automática» con una regla sencilla según el sol en el punto medio del camino: de noche (sol más de 6° bajo el horizonte), la más baja desde 3 MHz; en el crepúsculo, la de en medio; de día, la más alta (hasta 14,5 MHz si el camino mide menos de 3000 km). Es una orientación, no una previsión de propagación; cada estación permite fijar otra frecuencia. La posición de cada transmisor es aproximada (a la décima de grado, la de su localidad): no viene en los horarios. Con un Leo Bodnar LBE-1420, véase lo que dice el [README de Navtex](https://github.com/EA7JRS/Navtex#posición-por-gps).

## Predicción de propagación (VOACAP)

Opcional. [VOACAP](https://www.voacap.com) es el programa de predicción de onda corta del NTIA / ITS de EE. UU.; Wefax usa su versión para Linux, [voacapl](https://github.com/jawatson/voacapl), como programa aparte y sin Internet.

```bash
sudo sh tools/instalar-voacap.sh        # como root sin sudo: --usuario <nombre>
```

El **número de manchas solares** que necesita VOACAP se lee solo, una vez al día, de los índices solares diarios del SWPC de la NOAA (la misma fuente que S.A.T.-APRS+): se toma la media de los cerca de 30 días que trae ese archivo, y si no hubiera número de manchas se estima con el flujo de 10,7 cm, (flujo − 64) × 0,9, como hace S.A.T.-APRS+. Lo hace `wefax-manchas.timer`, que monta el instalador de servicios; a mano, `sh tools/actualizar-manchas.sh`. No es el número suavizado de 12 meses que VOACAP pide en rigor, sino la media observada del último mes; quien quiera el suavizado puede escribirlo en **Configuración**, y manda ese. Con eso y la posición, en medio minuto:

- cada frecuencia de cada estación enseña una tira de 24 casillas, de las 00 a las 23 UTC: cuanto más llena, más días del mes llega bien a esa hora;
- la frecuencia «automática» pasa a ser la más fiable a la hora de cada emisión (entre iguales, la de señal más fuerte), y el estado dice su porcentaje;
- otros programas pueden pedir un circuito: `GET /api/voacap?lat=<tx>&lon=<tx>&khz=<a,b>&kw=<potencia>` (lo usa Navtex para 4209,5 kHz).

**Qué supone el cálculo**, porque el resultado no es mejor que estos datos: transmisor sin ganancia con la potencia que publica la NOAA (10 kW Hamburgo y Northwood, 8 kW Atenas, 4 kW los guardacostas; 5 kW supuestos en Múrmansk), antena corta de látigo en recepción, ruido «residencial» (se cambia: en la mar es menor) y 40 dB-Hz de señal sobre ruido como umbral de una carta legible (valor puesto a ojo, entre los 38 dB-Hz que VOACAP usa para fonía en banda lateral y algo más). **Es la mediana del mes**: no ve una tormenta geomagnética ni un apagón de radio de hoy. Vale de 2 a 30 MHz.

**El aviso de hoy** lo pone [S.A.T.-APRS+](https://github.com/EA7JRS/sat-aprs), si está en la red y tiene la dirección de Wefax: le manda las escalas oficiales de la NOAA y la página avisa arriba de un apagón de radio (R), una tormenta geomagnética (G) o de radiación (S) de las últimas tres horas.

La tabla se rehace sola al cambiar de mes, de número de manchas, de ruido o al moverse más de un grado. Está en `/opt/Wefax/propagacion.json`.

## Seguridad

La interfaz no tiene contraseña: está pensada para la red local o la de a bordo. No la exponga a Internet.

- El servidor web y el receptor no se ejecutan como `root`; el servidor web va además encerrado en su carpeta.
- Solo se sirven los archivos de la interfaz y las cartas; no se puede pedir ninguno de fuera.
- Los ajustes solo admiten nombres y valores conocidos, y las consultas a la base de datos no se construyen con texto recibido.
- Los títulos y datos se escriben siempre como texto en la página.
- Con `WEB_ADDRESS=127.0.0.1` escucha solo en el propio equipo.

## Solución de problemas

| Síntoma | Causa probable | Qué hacer |
| :--- | :--- | :--- |
| La página no carga desde otro equipo, pero `curl` en el propio equipo responde | Cortafuegos | Abra el puerto 8081 al rango de su red (paso 7) |
| El instalador dice «Indique el usuario…» | Se ejecutó como `root` sin `sudo` | `sh tools/instalar-servicios.sh --usuario <nombre>` |
| `git pull` dice «dubious ownership» | El código está en una carpeta de otro usuario | `git config --global --add safe.directory <carpeta>` |
| Receptor «Sin equipo» | Desconectado, o en uso por otro programa | `lsusb`; pare el otro programa o use el turno con Navtex |
| El HackRF no se abre | Falta permiso sobre el USB, o lo tiene otro programa | `hackrf_info` con el usuario de los servicios; añádalo al grupo `plugdev` y reinicie el servicio |
| Con HackRF One elegido, el registro dice «This build has no HackRF support» | Se compiló sin `libhackrf-dev` | Instálela, y `./configure` (debe decir `HackRF yes`), `make clean && make`, `sudo make install` |
| La página enseña la versión anterior tras actualizar | No se compiló o no se reiniciaron los servicios, o el navegador guarda la página vieja | Véase [Actualizar](#actualizar); después, Ctrl+F5 |
| Con un KiwiSDR no conecta o se corta | Está lleno, limita el tiempo o pide contraseña | Lo dice el registro del receptor y lo reintenta al minuto; use uno propio o con permiso |
| «No sigue ninguna estación» | No hay ninguna marcada | Pestaña Estaciones |
| «Sintonizado» pero no llega ninguna carta | Propagación, frecuencia poco adecuada a esa hora, antena | Pruebe otra frecuencia de la estación; de día las altas, de noche las bajas |
| Carta inclinada | Error de reloj del receptor que el enfasado no midió bien | Guarde la carta y avise: es un fallo a corregir |
| Carta partida, con el borde en medio | Sin sincronía (emisión cogida a medias) o enfasado simétrico | Dice «sin sincronía» o «fase simétrica» en sus datos; en el simétrico el comienzo de la línea es un supuesto |
| «gpsd no contesta» | gpsd parado, o en otro equipo | `systemctl status gpsd`; `WEFAX_GPSD` en `/etc/default/wefax` |

## Cómo es una emisión

| Parte | Duración | Qué es |
| :--- | :--- | :--- |
| Tono de inicio | 5 a 10 s | Negro y blanco alternando 300 veces por segundo (índice 576) o 675 (índice 288) |
| Enfasado | 30 s | Líneas negras con un pulso blanco del 5 %: el centro del pulso marca dónde empieza cada línea |
| La carta | 8 a 20 min | Líneas a 120 por minuto (también 60, 90 y 240), de 1810 puntos con el índice 576 |
| Tono de parada | 5 s | Alternancia a 450 Hz, y después 10 s de negro |

Son las características del Manual del Sistema Mundial de Telecomunicación de la OMM (n.º 386, parte III, apartado 5). Más en [docs/NORMAS.md](docs/NORMAS.md). No hay norma europea de ETSI para receptores de radiofacsímil; la de equipo de a bordo es la ISO 9876:2015, que no se ha leído (es de pago) y contra la que Wefax no está ensayado.

## Créditos y licencia

GPL-3.0-or-later, con permiso adicional para enlazar con la API de SDRplay. El detalle, y lo que procede de otros, en [COPYING.md](COPYING.md).

## Apoya el proyecto

[paypal.me/ea7jrs](https://paypal.me/ea7jrs)
