<p align="center"><a href="NEWS.md">English</a> · <b>Español</b></p>

# Novedades de Sillar

Qué cambia en cada versión y por qué, con lo más nuevo primero. La primera versión pública está en camino: mientras tanto, estas son las versiones que llevaron a ella.

**Cómo leer los números.** En 1.10.2, el 10 sube cuando hay funciones nuevas y el 2 cuando solo hay correcciones. Las funciones nuevas se juntan y llegan en una sola versión. La corrección de algo que no te deja jugar no espera.

## 1.16 · 25 de diciembre de 2026

### Nuevo

- **Trae tu modpack.** Expórtalo de CurseForge o Prism Launcher, elige el zip en **Importar servidor o modpack** y Sillar arma el servidor con la versión de Minecraft, el cargador y los mods correctos. Desactiva los mods que solo sirven en el juego y no toca tu modpack original. Con un zip de CurseForge, los mods tienen que estar instalados en esa misma PC, porque el zip trae la lista y no los archivos. Si falta alguno, te avisa antes de crear nada.
- **Una guía para tu primer servidor.** Señala dónde hacer clic, desde crearlo hasta comprobar que tus amigos pueden entrar. La saltas cuando quieras y la encuentras al final de **Ayuda**.
- **Resumen de la partida.** Al detener el servidor ves quién jugó, cuánto tiempo, cuántas veces murió y qué logros consiguió.
- **La cara real de cada jugador.** Sale de su skin. Para mostrarla, Sillar le pregunta a Mojang por el nombre del jugador. [Qué se consulta y qué se guarda](https://sillar.sillar-cloud.workers.dev/es/privacy.html).
- **Relevo con amigos muestra la dirección de quien tiene el servidor.** Antes había que pedírsela. Ahora aparece lista para copiar, y viaja cifrada.
- **Reiniciar desde el panel**, junto a **Detener**.

### Cambios

- Cada servidor sin imagen propia tiene un banner bordado con sus iniciales. Antes varios se parecían demasiado.
- El fondo de los servidores sigue el color del tema.

### Corregido

- **Sillar Pro parpadeaba.** Al cambiar el texto, la página se movía y el dibujo se volvía a crear. Ahora todo tiene su lugar fijo.
- **Reparar e iniciar no reconocía algunos mods en Forge 1.20.1.** Son mods que solo sirven en el juego y que Forge reporta de otra manera. Ahora los encuentra y los desactiva.

## 1.15 · 24 de diciembre de 2026

### Nuevo

- **Amigos.** Entra con tu cuenta de Discord, agrega a tus amigos por su nombre de usuario y mira quién está conectado, qué servidor tiene encendido y con qué dirección se entra. Sillar te avisa cuando te llega una solicitud.
- **Tú eliges qué se ve.** Al principio no se comparte ninguno de tus servidores. Marcas los que quieras y solo los ven los amigos que aceptaste. También puedes aparecer desconectado, bloquear a alguien y borrar tu cuenta con todo lo que se guardó.

La cuenta es opcional y todo lo demás funciona sin ella. Se usa Discord para no guardar contraseñas ni correos: solo llegan tu nombre y tu foto. [Qué se guarda de ti](https://sillar.sillar-cloud.workers.dev/es/privacy.html).

## 1.14 · 24 de diciembre de 2026

### Nuevo

- **El servidor puede apagarse solo cuando no hay nadie.** Elige después de cuántos minutos y qué pasa luego: que se encienda cuando alguien entre, como ya hacía, o que se quede apagado hasta que tú lo inicies.
- **Tus amigos saben cuando está apagado.** Si activas **Avisar a tus amigos cuando esté apagado**, lo ven como apagado en su lista y, si intentan entrar, Minecraft les explica qué pasa. Antes veían un error de conexión y no sabían si la dirección estaba mal. Si compartes el servidor por turnos, el mensaje dice quién lo tiene.

Las dos opciones están en **Ajustes**, en **Cuando no hay nadie**, y necesitan que Sillar siga abierto. Con una dirección mal escrita se sigue viendo el error normal de Minecraft, porque esa conexión nunca llega a tu computadora.

## 1.13 · 24 de diciembre de 2026

### Nuevo

- **Comprueba si tus amigos pueden entrar, desde internet.** Un servicio externo, mcstatus.io, intenta llegar a tu servidor como lo haría un amigo y Sillar te dice si lo logró. Solo recibe tu dirección cuando eliges **Comprobar desde internet**.
- **Conexión muestra el camino completo**, desde tu amigo hasta el servidor, y marca en qué parte se detiene.
- **Ayuda.** Tiene respuestas a lo más común y un lugar para reportar un problema con los datos que hacen falta para resolverlo. Antes de enviarlos puedes ver qué dicen, o quitarlos.

### Cambios

- Los jugadores tienen una cara, siempre la misma para cada nombre. No es su skin.
- **Respaldos** y **Tareas** de cada servidor también muestran el muro y el cielo de las próximas 24 horas.
- Las páginas vacías dicen qué irá ahí, y las carpetas y los archivos se distinguen por su ícono.
- El diagnóstico se descarga desde **Ayuda**.

### Corregido

- **Un aviso hacía pensar que el puerto estaba cerrado.** Cuando el router no respondía por UPnP, Sillar decía que no podía saber si el puerto estaba abierto y ahí terminaba. Muchos routers no responden y aun así dejan entrar, por ejemplo si abriste el puerto a mano. Ahora lo explica y puedes comprobarlo.

## 1.12.1 · 24 de diciembre de 2026

### Cambios

- **Cada servidor tiene su estandarte.** Es su ícono en el menú y en las listas, y ondea cuando está en línea. Las construcciones de bloques aparecían en todas partes y distraían: ahora están solo en la pantalla principal y mientras se crea un servidor.
- **Volvió la luz sobre la piedra.** La versión 1.12 la había quitado. Sigue al mouse junto al botón **Iniciar**, y una piedra se ilumina por cada jugador.
- **Tareas muestra el cielo de las próximas 24 horas**, con el estandarte de cada servidor a la hora que le toca.
- **Respaldos muestra un muro** donde cada piedra es un respaldo, del color de su servidor y más ancha entre más pesa.
- **Las animaciones tienen su propio interruptor** en Preferencias. Antes, Sillar solo obedecía a Windows.

### Corregido

- **La chimenea de la cabaña flotaba.** Empezaba un bloque arriba del techo. Ahora nace de él y echa humo, y una prueba automática revisa que nada quede en el aire en ningún lugar.
- Los jugadores ya no aparecen parados sobre el agua.

## 1.12 · 24 de diciembre de 2026

### Nuevo

- **Sillar tiene una cara nueva.** Cada servidor es un lugar hecho de bloques: una cabaña, un faro, una mina. Sus ventanas se encienden con él, los jugadores aparecen encima y, si algo falla, se ve en ruinas. Mientras se crea, lo ves construirse. Todas las páginas cambiaron para acompañarlo.
- **La página web también.** Escribe un nombre y mira qué lugar le toca, o prueba cómo será el relevo entre dos amigos.

### Corregido

- **Algunos nombres impedían que el servidor abriera.** Sillar usaba el nombre del servidor en su carpeta. Paper y Purpur no funcionan en una carpeta con `!` o `+`, y Forge en una con `;`, `[` o `]`, así que «Survival+» o «[SMP] Casa» fallaban sin decir por qué. Ahora la carpeta se crea sin esos signos y el nombre que ves no cambia.
- **Ningún servidor abría para quien usa otro alfabeto.** Java no puede funcionar en una carpeta con letras que el idioma de Windows no tiene. Si tu nombre de usuario las lleva, Sillar guarda los servidores en `C:\Sillar`. Quien ya tenía servidores los conserva donde estaban.
- **Sillar culpaba a internet de problemas de Windows.** Un archivo bloqueado por el antivirus aparecía como falta de conexión. Ahora cada mensaje dice la causa, y uno inesperado muestra el motivo exacto.
- **Un antivirus que revisa las conexiones seguras** puede impedir que Java descargue. Sillar lo reconoce y dice qué cambiar.
- **Crear un servidor podía fallar por un instante.** Si el antivirus estaba revisando los archivos nuevos, Sillar se rendía. Ahora espera unos segundos.
- **Si Sillar no podía abrirse, no pasaba nada en pantalla.** Ahora aparece un aviso con el motivo.

## 1.11.3 · 24 de diciembre de 2026

### Corregido

- **No se podía crear un servidor en una computadora nueva.** Todos los servidores necesitan Java, y Sillar lo descargaba de Adoptium. El 24 de diciembre, Adoptium cerró ese servicio mientras investiga un incidente de seguridad, y la creación se detenía en el primer paso. Ahora Sillar lo descarga de Azul, otra empresa que publica Java gratis, y revisa que cada descarga llegue completa y sin cambios. El Java que ya tenías instalado no se toca.
- **Un servidor que no se pudo crear parecía imposible de quitar.** El botón estaba escondido en su página. Ahora la lista tiene **Quitar de la lista** y explica qué falló.
- **El mensaje culpaba a tu internet.** Cuando falla la página de donde Sillar descarga, ahora lo dice.
- **Un servidor podía ignorar la orden de detenerse.** Pasaba si se la dabas justo al terminar de abrir. Ahora Sillar la repite.

### Nuevo

- La página de **Sillar Pro** muestra lo que tendrá. Todavía no está a la venta.

## 1.11.2 · 24 de diciembre de 2026

### Corregido

- **Alguien con la dirección IP bloqueada podía entrar a un servidor dormido.** Al despertar, Sillar revisaba los nombres bloqueados pero no las direcciones, y el servidor no podía notarlo porque recibe a esa persona desde tu propia computadora. Ahora Sillar revisa las dos listas antes de encenderlo, y deja de contar los bloqueos que ya vencieron.
- **Un servidor podía decir "Dormido" sin que nadie pudiera entrar.** Pasaba si otro programa ocupaba su puerto. Ahora aparece detenido, con el aviso y el botón para usar otro puerto, y vuelve a dormir solo cuando el puerto se libera.
- **Un puerto del router podía quedar abierto a medias.** Los celulares necesitan dos permisos en el router. Si el segundo fallaba, el primero se quedaba abierto. Ahora Sillar lo cierra, y si el router no responde, lo vuelve a intentar.

### Conviene saber

- Para bloquear a alguien usa su nombre, con **Banear** o `/ban`. Con `/ban-ip`, quien entró mientras el servidor dormía aparece con la dirección de tu computadora, y bloquearías a todos los que entran así.

## 1.11.1 · 24 de diciembre de 2026

- **La pantalla principal aprovecha las ventanas anchas.** Su contenido tenía un ancho máximo y se quedaba a la izquierda, con la otra mitad vacía. Ahora los servidores ocupan el espacio libre, y las novedades quedan a la derecha. Las listas de tareas y respaldos también usan todo el ancho.
- **Apoyar** abre en el navegador la página con las formas de ayudar a Sillar.

## 1.11 · 24 de diciembre de 2026

### Nuevo

- **El servidor duerme cuando no hay nadie.** Después del tiempo que elijas sin jugadores, se apaga y tu computadora descansa. Sigue apareciendo en la lista de tus amigos: cuando uno entra, Sillar lo enciende y esa persona espera conectada, sin que Minecraft la saque.
- **Amigos en celular o tablet.** Un botón instala Geyser y Floodgate, y ya pueden entrar con Minecraft Bedrock. Cada servidor recibe un puerto propio para eso.
- **Pasar el servidor a un amigo.** Si no vas a estar, Sillar guarda el servidor completo en un archivo y tu amigo sigue la partida en el suyo. Mientras lo tiene, aquí no se puede iniciar, para que no queden dos mundos distintos. Cuando vuelve, Sillar avisa si el archivo es más viejo que lo que tienes y crea un respaldo antes de reemplazar nada.
- **Mapa del mundo en vivo.** El mundo en 3D, con la ubicación de cada jugador, dentro de Sillar o en el navegador. Usa BlueMap.
- **Avisos en un canal de Discord** cuando el servidor se enciende, se detiene o se duerme, y cuando alguien entra o sale.
- **Noticias de Sillar** en la pantalla principal.

### Conviene saber

- Para dormir y despertar, Sillar tiene que seguir abierto, aunque sea junto al reloj. Quien juega en celular no puede despertar el servidor.
- Los celulares usan una dirección y un puerto en campos separados. Desde otra red, ese puerto tiene que estar abierto en el router.
- Xbox, PlayStation y Switch no permiten escribir la dirección de un servidor.
- El mapa usa el procesador mientras se dibuja por primera vez. Los respaldos no lo incluyen, porque se puede volver a dibujar.

## 1.10 · 24 de diciembre de 2026

### Nuevo

- **El muro se enciende cuando un servidor abre.** La luz recorre las piedras de izquierda a derecha, así lo notas sin leer la consola. El cursor también las ilumina, como una antorcha.
- **Los temas se extienden por la ventana** desde el que eliges, y los servidores caen en su lugar al abrir la lista.
- Sillar busca las versiones nuevas en esta página.

### Conviene saber

- Nada se queda moviéndose cuando termina una animación, para que Sillar no le quite potencia a tu juego.
- Si Windows tiene las animaciones apagadas, Sillar también.

## 1.9 · 24 de diciembre de 2026

### Nuevo

- **Seis temas de color:** Piedra, Cobre, Cerezo, Amatista, Lapislázuli y Grafito, cada uno en claro y oscuro y con vista previa.
- **Actualizaciones desde la ventana de Sillar,** o automáticas si lo permites. Los servidores en línea siguen encendidos. Cada actualización va firmada, y Sillar rechaza la que no sea nuestra o haya llegado dañada.
- El instalador tiene un diseño nuevo, en piedra y oro.

### Corregido

- **Elegir claro u oscuro no hacía nada si Windows tenía el otro.** La herramienta que prepara los estilos cambiaba los colores por una versión para navegadores antiguos, que solo le hace caso a Windows. Ahora Sillar conserva los originales, y una prueba revisa las cuatro combinaciones.

## 1.8 · 24 de diciembre de 2026

### Nuevo

- Tu perfil de Discord también muestra cuándo se inicia o se detiene un servidor, y qué haces en Sillar mientras su ventana está abierta.

## 1.7 · 24 de diciembre de 2026

### Nuevo

- **Sillar en tu perfil de Discord:** el servidor en línea, cuánta gente juega y desde cuándo. Nunca se muestra la dirección, y se puede apagar en Preferencias.

## 1.5 · 20 de diciembre de 2026

### Nuevo

- **Un menú para cada servidor,** para duplicarlo, cambiarle el ícono, abrir su carpeta o poner un acceso directo en el escritorio.

### Corregido

- **Sillar se cerraba al elegir una imagen para el ícono.** Había dos causas. La ventana confundía un temporizador del selector de archivos de Windows con el suyo, el que la cierra. Y cuando el selector devolvía el foco, un rechazo del navegador que va dentro de la ventana terminaba el programa. Ahora Sillar distingue su propio temporizador, y ese rechazo ya no cierra nada.
- Un clic derecho, o un enlace abierto con Ctrl, podía abrir una ventana de navegador con barra de direcciones. Ahora todas las páginas se quedan en la ventana de Sillar.

## 1.4 · 20 de diciembre de 2026

### Nuevo

- **Su propia ventana.** Sillar ya no usa una prestada del navegador. Un menú a la izquierda lleva a cada servidor, y a las tareas, los respaldos y la búsqueda de todos.

## 1.3 · 20 de diciembre de 2026

### Nuevo

- `server.properties` se puede editar con controles que explican cada ajuste, o como texto.
- La página principal muestra qué conviene revisar, las próximas tareas y cuánta memoria y disco quedan.

## 1.1 · 20 de diciembre de 2026

### Nuevo

- **Servidores que se reparan.** Si un servidor no inicia, Sillar lee la causa y la corrige, las veces que haga falta: mods que faltan o que sobran, Java o memoria. Si un mod hay que descargarlo a mano, te da el enlace.

## 1.0 · 19 de diciembre de 2026

### El comienzo

- Crear e importar servidores de seis tipos, con su consola, jugadores, archivos y ajustes.
- Mods, plugins y modpacks, respaldos comprobados, tareas programadas y otros dispositivos de la casa.
