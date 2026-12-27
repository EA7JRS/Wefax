# Historial de cambios

Las entradas dicen también qué se probó y qué no.

## Sin publicar

- Documentación: `docs/NORMAS.md` tiene un apartado «Normas de equipo»: ETSI no tiene norma de receptores de radiofacsímil, y la de equipo de a bordo es la ISO 9876:2015 (no leída). Sin cambios de funcionamiento.

## [0.9.0] - 2026-12-25

- **Aspecto: modo Nocturno con la paleta táctica de S.A.T.-APRS+**: el antiguo «Noche» (rojo sobre negro) pasa a «Nocturno», con los mismos tonos de baja luminosidad que la consola de S.A.T.-APRS+ en ámbar (de serie), rojo, verde y azul nocturno; el color se elige en el propio menú Aspecto y se recuerda en el navegador. El menú queda en Automático, Claro, Oscuro y Nocturno, como en S.A.T.-APRS+: el modo «Sistema» desaparece y quien lo tenía pasa a Automático.
- **Aviso al instalar desde una sesión de root** (`su -`, `sudo -i`): `tools/instalar-servicios.sh` y `make install` dicen que se instala con el usuario normal y `sudo`, y por qué.
- **`make install` en una sesión de root** (sin `sudo`): la carpeta de datos queda para el usuario que anotó `tools/instalar-servicios.sh`, no para root. Con la carpeta a nombre de root la página no podía dejar la petición y *Buscar actualización* contestaba «el servidor respondió 500».
- **Actualización: aviso y modo automático, como en la WebUI del iGate**: en la tarjeta *Actualización* de Configuración, *Avisar cuando haya una versión nueva* (de serie) y modo *Manual* / *Automática* con franja horaria (de serie 03:00 a 05:00, hora local). El servidor web mira solo a los dos minutos de arrancar y cada seis horas, lo dice arriba en Cartas y, en automático, instala dentro de la franja con el reloj en hora, una sola vez por versión. Ajustes `update.notify`, `update.mode`, `update.from`, `update.to`. Probado el planificador (43 comprobaciones de `test_update`) y la página en Chrome sin cabeza con un servidor de pega; sin probar en un equipo con systemd.
- **Aspecto automático de serie**: quien no haya elegido aspecto ve la página clara de día y oscura de noche, por el sol en la posición del receptor (sin posición, clara de 8 a 20 h). Antes, de serie, seguía al sistema. Quien ya eligió uno lo conserva.
- **`tools/comprobar.sh`**: repasa la instalación desde el terminal (paquetes, programas y librerías, receptor, carpetas, servicios, puerto y versión) y dice qué está bien y qué falta. Solo lee.
- README: la instalación y la actualización, paso a paso, con qué usuario se da cada orden, el código en `/opt/wefax-src` y los fallos corrientes.
- **Todo lo que se ajusta, en el botón de la rueda**: desaparecen de la cabecera las pestañas Receptor y Acerca de. La rueda (Configuración) abre una sola pantalla con el equipo, lo que se recibe, la predicción de propagación, «Mi posición» (antes en Estaciones; allí queda una línea que dice cuál se usa) y, al final, Acerca de con la tarjeta de actualización. La cabecera queda en Cartas, Horario y Estaciones. Las direcciones `#receptor` y `#acerca` de antes llevan a Configuración. Probado en el navegador con la página servida aparte; las capturas del README son las de antes.
- Los guiones de `tools/` son ejecutables: `sudo tools/instalar-servicios.sh` funciona también sin `sh`.
- **Probado:** `make check`, 266 comprobaciones (43 del planificador de la actualización, nuevas). **Sin probar en un equipo con systemd**: la actualización automática ni el ayudante `wefax-update`.
- **Capturas del README rehechas** con la 0.9.0: el servidor web real con la carta de prueba del proyecto (`test/make_recording.c`, descodificada por `wefaxreceiver`), guardada con el título «MUESTRA»; nada recibido del aire. README al día con la cabecera, Configuración en la rueda y el modo Nocturno.

## [0.8.0] - 2026-12-04

- **Ganancia del SDRplay en la página** (Receptor): paso de reducción de la ganancia de RF (antes fijo en 2) y ganancia de FI automática o fija (`rx.lna`, `rx.ifgr`, `-G`, `-R`). El estado enseña la reducción que el equipo dice aplicar. Si no admite el paso elegido, arranca con el de serie y lo dice. La toma de antena A / B / C del RSPdx y el RSPdx-R2 y el bias T ya estaban.
- **Quién tiene el equipo**: cuando un SDRplay, un RTL-SDR o un HackRF no se puede abrir, el estado nombra el programa que puede tenerlo (Navtex, S.A.T.-APRS+, SDRconnect, SDR++, gqrx, rtl_tcp...). Wefax deja una nota en `/tmp/aprs-lora-plus-sdr` mientras tiene un receptor; Navtex 1.11.0 y el rotor la leen. Es un aviso, no un bloqueo.
- **Probado:** `make check`, 237 comprobaciones (13 nuevas del aviso). **Sin probar con un SDRplay**: su parte solo se compiló contra cabeceras de pega.

## [0.7.0] - 2026-12-04

- **RTL-SDR: muestreo a 1 008 000 muestras/s con filtro.** El programa filtra y decima por 4 (`receiver/rtl_decim.c`, el mismo de Navtex 1.10.0) en vez de pedir al equipo 252 000 muestras/s. Es una mejora de bartelvdh en su receptor de NAVTEX («rtl-sdr gives bad results with 252k sample rate»), escrita de nuevo. Vale también en muestreo directo.
- **RTL-SDR: filtro de FI del sintonizador a 350 kHz** (también de bartelvdh), solo con el sintonizador en el camino: RTL-SDR Blog V4 y conversor externo.
- **No se trae** su ganancia fija de 10 dB: la ajustó para antenas de NAVTEX en onda media. Aquí la ganancia sigue automática de serie.
- Ajuste nuevo **Receptor > Muestreo** (`rx.rtl_rate`, `-r 1`): vuelve a las 252 000 muestras/s de antes.
- **Probado:** `make check`, 224 comprobaciones (15 nuevas del decimador: el canal de +20 kHz pasa plano y en su frecuencia, lo que se plegaría sobre él queda más de 50 dB abajo, el estado se conserva entre trozos). **Sin probar con un RTL-SDR ni con señal del aire.**

## [0.6.0] - 2026-12-03

- **Actualizar desde la página.** Tarjeta *Actualización* en Acerca de: busca una versión nueva en GitHub y la descarga, compila e instala, y reinicia los servicios. La interfaz web solo deja la petición; el trabajo lo hace un ayudante que systemd arranca como root (`wefax-update.path` / `.service`, `tools/actualizar.sh`), montado por `tools/instalar-servicios.sh`. Solo actualiza de la carpeta y del origen de git anotados al montar los servicios, no pisa cambios propios y se niega si el código está dentro de `/opt/Wefax`. `GET /api/update`, `POST /api/update/check` e `/install`.
- **Botón de pantalla completa** en la cabecera (no sale en los navegadores que no la tienen).
- «Acerca de» nombra también el HackRF One y el KiwiSDR.
- **Probado:** `make check`, 209 comprobaciones; el ayudante con repositorios de pega y una actualización entera desde el navegador, sin instalar. **Sin probar en un equipo con systemd.**

## [0.5.0] - 2026-11-23

- **HackRF One como receptor.** Cuarto tipo de equipo (Receptor > Equipo, o `-s hackrf` con `-L`, `-V`, `-A` y `-S`). Recibe desde 1 MHz: las cartas de onda corta sin conversor; las de onda larga no. Se le piden 2 016 000 muestras por segundo y un filtro (64 coeficientes, ventana de Kaiser) deja una de cada ocho; lo que caería sobre el canal queda a más de 80 dB. Ganancias de FI y de banda base a mano, amplificador de RF y alimentación de antena. Ajustes `rx.hackrf_lna`, `rx.hackrf_vga`, `rx.hackrf_amp`. Es opcional: sin `libhackrf-dev` el programa compila igual. Solo recibe.
- **Probado:** `make check`, 191 comprobaciones (el filtro, y una emisión entera de 8 bits con ruido y una emisora fuerte donde se plegaría sobre el canal); compila contra libhackrf 2023.01.1 y sin HackRF conectado lo dice y reintenta. **Sin probar con un HackRF de verdad.**

## [0.4.0] - 2026-11-22

- **KiwiSDR como receptor.** Tercer tipo de equipo: un KiwiSDR de la red (Receptor > Equipo, o `-K equipo[:puerto]` y `-W contraseña`). Wefax abre su WebSocket, pide el canal en modo I/Q y lleva sus muestras (unas 12 000 por segundo, a la velocidad exacta que dice el KiwiSDR) a las 252 000 de los demás equipos. Siguiendo el horario solo se conecta un minuto antes de cada emisión; si está lleno o corta, lo dice y reintenta al minuto. La página enseña la posición que declara el KiwiSDR, con un botón para calcular desde ahí. Ajustes `rx.kiwi_host`, `rx.kiwi_port`, `rx.kiwi_pass`.
- **Probado:** `make check`, 183 comprobaciones (tramas WebSocket, mensajes, muestras, remuestreo con la imagen a −86 dB y una emisión entera por esa vía); el programa contra un KiwiSDR de pega (conexión, carta, «ocupado», contraseña mala, corte). **Sin probar con un KiwiSDR de verdad.**

## [0.3.0] - 2026-11-22

- **Todas las estaciones de la publicación de la NOAA**: de 9 a 21 (903 emisiones). Nuevas: Tokio (JMH, con el horario de la propia JMA de enero de 2022), Kagoshima, Pevek (onda larga, dudosa), Seúl, Bangkok, Kyodo News, Cantón, Valparaíso, Punta Arenas, Sídney de Nueva Escocia, Charleville y Wiluna. Las cerradas (Iqaluit, Resolute, Inuvik, Wellington) se nombran aparte en la pestaña Estaciones. Cada archivo de `tools/estaciones` dice su fecha y sus dudas: varias son antiguas, y la posición de las nuevas es la de la ciudad, no la del transmisor. **Sin recibir ninguna.**
- **Enfasado simétrico** (mitad de la línea en blanco, mitad en negro): el descodificador lo reconoce, con su velocidad y el error del reloj, y la carta dice «fase simétrica». El comienzo de la línea (donde el negro pasa a blanco) es un supuesto sin comprobar con la recomendación ni con una señal real. Probado con señales generadas; `make check`, 137 comprobaciones.
- **Cabecera como la de APRS LoRa+**: su logotipo, la versión bajo el nombre y la raya de verde a cian.
- **Aviso de clima espacial**: si S.A.T.-APRS+ 1.52.0 está en la red y conoce la dirección de Wefax, le manda las escalas oficiales de la NOAA (ajuste `space.wx`); con un apagón de radio (R), una tormenta geomagnética (G) o de radiación (S) en las últimas tres horas, la página lo avisa arriba. Sin S.A.T.-APRS+ no cambia nada.
- Recuadro **Hora UTC** en el estado, como en Navtex (con la fecha y la hora local).
- **Predicción de propagación con VOACAP** (opcional; `tools/instalar-voacap.sh` instala voacapl, la versión para Linux del programa del NTIA / ITS). El servidor web calcula para cada estación con posición la fiabilidad y la señal sobre ruido de cada frecuencia en las 24 horas, hasta la posición propia, y lo deja en `propagacion.json`. El receptor elige con esa tabla la frecuencia de cada emisión; la pestaña Estaciones la enseña en tiras de 24 horas. Sin VOACAP, sin posición o sin número de manchas, sigue la regla de día y noche.
- **El número de manchas solares se lee solo**, una vez al día (`wefax-manchas.timer`, `tools/actualizar-manchas.sh`): media de los índices solares diarios de la NOAA (la fuente de S.A.T.-APRS+), o estimado con el flujo, (flujo − 64) × 0,9, si faltara. Ajustes `prop.ssn_auto` y `prop.ssn_date`; `prop.ssn`, escrito a mano, manda. **Probado en un equipo real** contra el servidor de la NOAA (22-11-2026: 70, media de 30 días). Si la primera lectura falla (la web aún arrancando, sin red), el servicio lo reintenta cada 30 segundos, hasta seis veces.
- Otros ajustes nuevos: `prop.noise`, `prop.snr`.
- `GET /api/voacap` da un circuito cualquiera a otros programas; las respuestas de lectura admiten peticiones de otras páginas de la red.
- Potencia de cada transmisor en la lista de estaciones (la que publica la NOAA).
- **Probado:** con voacapl 16.1207W real en el PC: tabla de las nueve estaciones desde Cádiz, elección de frecuencia y consulta de un circuito; `make check`, 129 comprobaciones (el programa no hace falta para ellas). **Sin probar:** el instalador de VOACAP en ningún equipo; nada de esto contra recepciones reales. Los supuestos del cálculo (antenas, ruido, umbral de 40 dB-Hz) están en el README.

## [0.2.0] - 2026-11-22

- Interfaz web (`wefaxwebserver`, puerto 8081): cartas recibidas con visor, carta en curso, horario de las próximas 24 horas con casilla por emisión, estaciones con su frecuencia, ajustes del receptor y del reparto del equipo con Navtex. Mismo aspecto, temas e idiomas (ES / EN) que Navtex. Sin contraseña: solo en una red de confianza.
- Lista de estaciones `web_server/build/estaciones.json` con nueve estaciones, hecha con `tools/estaciones/generar.py`: Boston, Nueva Orleans, Point Reyes, Kodiak y Honolulu, de los horarios en texto por estación del National Weather Service (datos del 12 de diciembre de 2024); Hamburgo / Pinneberg, Northwood, Atenas y Múrmansk (estas dos, dudosas: véase el README), de «Worldwide Marine Radiofacsimile Broadcast Schedules» de la NOAA (edición del 7 de marzo de 2025). Transcrita con un lector automático: sin cotejar línea a línea con el original.
- Posición del GPS: la interfaz la toma de gpsd (`WEFAX_GPSD`, de serie `127.0.0.1:2947`; el mismo lector que Navtex) y la muestra en un recuadro; el aspecto automático usa el sol en esa posición.
- Ayuda «Cómo leer una carta» en la pestaña Cartas: isobaras, viento, frentes, tipos de carta y escala Beaufort (redacción propia).
- **Posición propia** (GPS o escrita): estaciones por distancia, con rumbo, y frecuencia «automática» según el sol en el punto medio del camino (noche, la más baja; día, la más alta; crepúsculo, la de en medio). Regla orientativa, sin contrastar con recepciones reales. Las posiciones de los transmisores son aproximadas.
- Servicios de systemd (`wefax-web`, `wefax-receiver`) y `tools/instalar-servicios.sh`; el receptor no toca ningún equipo hasta que se enciende en la web.
- `make check` carga también la lista instalada (103 comprobaciones).
- README con la instalación paso a paso, servicios, comandos, API, seguridad y solución de problemas, al modo de Navtex.
- Comprobado en un equipo real (Debian 13, API de SDRplay y librtlsdr): compila, pasa `make check`, se instala y los servicios arrancan. **Sin probar con un receptor ni con una señal real.**

## [0.1.0] - 2026-11-22

Primera versión: el descodificador y el programa receptor.

- **Descodificador** (`receiver/wefax_decoder.c`), nuevo: tono de inicio de 300 Hz (índice 576) y 675 Hz (índice 288), enfasado con pulso blanco del 5 %, 60 / 90 / 120 / 240 líneas por minuto reconocidas por el enfasado, tono de parada de 450 Hz, fin por pérdida de señal. Mide el error de frecuencia del receptor en el tono de inicio y el error de su reloj en el enfasado, y los corrige.
- **Canal** (`receiver/channel.c`): de las muestras del receptor (252 kS/s) a la frecuencia del canal de facsímil (12 kS/s).
- **Programa `wefaxreceiver`**: SDRplay, RTL-SDR o grabación; frecuencia fija (`-k`), o servicio (`-n`) que sigue el horario y los ajustes; cartas en PNG y lista en SQLite; turno con Navtex.
- Las fuentes de RTL-SDR y de grabaciones son las del receptor de [Navtex](https://github.com/EA7JRS/Navtex); la de SDRplay sigue su misma secuencia de llamadas.
- **Probado:** `make check`, 85 comprobaciones, con señales generadas por las propias pruebas y nunca emitidas. **Sin probar:** una señal real, ningún receptor de verdad, y el turno con Navtex. La parte de SDRplay no se ha podido compilar donde se escribió.
- **Sin hacer:** lista de estaciones y horarios, interfaz web, servicios.
