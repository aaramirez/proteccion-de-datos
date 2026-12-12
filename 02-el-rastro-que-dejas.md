---
titulo: "El rastro que dejas: cookies, permisos y corredores de datos"
curso: "Protección de datos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El rastro que dejas: cookies, permisos y corredores de datos

*Cada vez que abres una página, instalas una aplicación o aceptas un aviso sin leerlo, dejas un rastro. Este capítulo sigue ese rastro: las cookies que un sitio guarda en tu navegador y las que guardan otros que ni conoces, los píxeles invisibles y la huella digital que te reconoce sin cookies, los permisos de tu teléfono, las empresas que compran y venden perfiles, la subasta de un anuncio que dura una décima de segundo y los avisos diseñados para que digas que sí. Al final sabes qué ajustar, y qué no resuelve ni el modo privado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cookies propias y de terceros, y el aviso que todos aceptamos sin leer

Imagina que entras a una tienda y la dependienta te entrega un número de ficha: «el 7F3A». Cuando vuelves mañana, le dices «soy el 7F3A» y te atiende sin preguntarte todo de nuevo: recuerda lo que mirabas, tu talla, lo que dejaste en el carrito. Esa ficha es una **cookie** (*cookie*, «galleta»): un pequeño archivo de texto que un sitio web guarda en tu navegador para reconocerte la próxima vez. La web no tiene memoria por sí sola; las cookies son la memoria.

La mayoría de las cookies son útiles y honestas. Mantienen abierta tu sesión, recuerdan el idioma y guardan lo que pusiste en el carrito. Hasta ahí, es la ficha de la tienda.

El problema empieza cuando la ficha la reparte **otra empresa**. Distingue dos tipos:

- **Cookie propia** (*first-party cookie*): la pone el sitio que visitas, el dominio que ves en la barra de direcciones. Es la ficha de la tienda en la que estás.
- **Cookie de terceros** (*third-party cookie*): la pone otro dominio cuyo contenido el sitio incluye en su página: un anuncio, un botón de «Compartir», un medidor de audiencia, un mapa. Tú nunca fuiste a ese dominio, pero tu navegador le habla de todas formas y puede dejarte su propia ficha.

> **Imagínalo así.** Piensa en un centro comercial. Cada tienda te da su ficha: sabe lo que haces **dentro de ella**. Ahora imagina que una empresa de encuestas ha puesto un vendedor en la puerta de cada tienda y te entrega siempre **la misma ficha**, la 7F3A. Al final del día esa empresa sabe a qué tiendas fuiste, en qué orden y qué mirabas en cada una, aunque ninguna tienda sepa lo que hiciste en las otras. Eso es una cookie de terceros.

La clave del seguimiento está en que el **mismo tercero aparezca en muchos sitios**. Mira el flujo:

*Diagrama: **Cómo una cookie de terceros une dos visitas.** Participantes: tu navegador, un sitio de noticias, una tienda y una red publicitaria que aparece en los dos. (1) Pides la página del diario. (2) El diario te la envía con un espacio para un anuncio de la red. (3) Tu navegador pide el anuncio a la red, que aún no te conoce. (4) La red responde con el anuncio y te deja una cookie con el identificador 7F3A. (5) Más tarde abres la tienda. (6) La página de la tienda también incluye anuncios de la red y tu navegador le pide uno, enviando la cookie 7F3A. (7) La red ve el mismo identificador en los dos sitios y concluye que quien leyó el diario es quien miró las zapatillas.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-1))

En Europa, el aviso que ves al entrar a casi cualquier sitio existe por una regla antigua: la Directiva sobre privacidad y comunicaciones electrónicas (2002/58/CE, art. 5.3) exige consentimiento para guardar o leer información en tu aparato, salvo que sea estrictamente necesaria para dar el servicio que pediste. En 2019, el Tribunal de Justicia de la Unión Europea aclaró en el caso Planet49 (C-673/17) que una casilla ya marcada de antemano **no es consentimiento**: debe ser un acto activo. De ahí vienen los avisos de cookies, y de ahí vienen también sus problemas: casi todos los aceptamos sin leer, porque el aviso nos estorba entre nosotros y lo que queríamos ver.

Los navegadores han cambiado de postura con los años. Safari y Firefox limitan las cookies de terceros por defecto (Firefox lo hizo con su «Protección total contra cookies» para todos desde 2022, dando a cada sitio su propio «frasco» de cookies separado). Google Chrome anunció durante años que las eliminaría, pero en julio de 2024 cambió de plan, y en abril de 2025 confirmó que no pondría un aviso aparte para elegir; en octubre de 2025 retiró varias de sus propuestas de reemplazo (el proyecto llamado «Privacy Sandbox»). Dicho sencillo: en Chrome las cookies de terceros siguen existiendo salvo que tú las bloquees.

## Píxeles de seguimiento y la huella digital del navegador

Una cookie se puede borrar. Por eso los rastreadores tienen otros métodos, que no dejan nada guardado en tu aparato.

El primero es el **píxel de seguimiento** (*tracking pixel*): una imagen de un solo punto, transparente, que se incrusta en una página o en un correo. Tú no ves nada, pero para mostrarla tu navegador **hace una petición** a un servidor y le dice, sin que lo notes, quién eres (tu dirección IP (*Internet Protocol*, el número de tu conexión) y, a veces, tu cookie), qué página abriste y a qué hora. Los correos de promociones los usan para saber si abriste el mensaje, cuándo y desde dónde.

El segundo método es la **huella digital del navegador** (*browser fingerprinting*). No necesita guardar nada: se apoya en que tu navegador, al abrir una página, cuenta **cómo está configurado**. El idioma, la zona horaria, el tamaño de la pantalla, las fuentes instaladas, el modelo de tarjeta gráfica, el sistema operativo. Cada dato, solo, se parece al de muchas personas. Todos juntos son casi únicos. Es el mismo principio del [capítulo 1](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html): juntar datos inofensivos identifica.

*Diagrama: **Dos rastros sin nada guardado.** A la izquierda, el píxel: una imagen de 1×1 punto pide un servidor con la dirección de la página y la hora, y el servidor anota la visita. A la derecha, la huella: el navegador entrega siete datos de configuración (idioma, zona horaria, pantalla, fuentes, sistema, navegador, dibujo del lienzo) que, mezclados, forman un código casi único. Ninguno de los dos necesita cookies; el bloqueo de cookies no los frena.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-2))

La cifra clásica es de 2010: el investigador Peter Eckersley, de la organización de derechos digitales Electronic Frontier Foundation (EFF), midió en un experimento con 470.161 navegadores que el **83,6 %** tenían una huella única (94,2 % entre los que tenían complementos antiguos del navegador, como Flash o Java). Los navegadores se han vuelto más parecidos entre sí desde entonces y los defensores han añadido protecciones, pero la idea sigue vigente y los rastreadores la siguen usando.

### Práctica (en el navegador): Mide qué tan única es la huella de tu navegador

Vas a pedirle a una herramienta pública de la EFF que analice tu navegador. No instalas nada y no necesitas registrarte.

1. Entra a `coveryourtracks.eff.org` y pulsa «Test your browser».
2. Espera el análisis. Mira primero el veredicto: si tu navegador bloquea anuncios de seguimiento y si bloquea píxeles invisibles.
3. Baja a la sección de la huella digital y anota los datos que aparecen, en particular cuántos *bits* de información entrega tu navegador y si dice que tu huella es única. Un bit es una pista de «sí o no» que reduce a la mitad el grupo de personas posibles: con unos 20 bits ya se distingue a una persona entre un millón.
4. Repite la prueba con otro navegador que tengas (por ejemplo, Firefox o Brave) o con una ventana de incógnito del mismo navegador, y compara.

**Qué observar:** si tu navegador es «único» o se parece a muchos, y qué cambia entre un navegador y otro. Fíjate que el modo de incógnito, por sí solo, casi no cambia la huella: borra tus cookies al cerrar, pero tu configuración sigue siendo la misma. El resultado puede variar según el aparato y la versión.

## Los permisos del teléfono: ubicación, contactos, micrófono y cámara

El teléfono es lo más personal que cargas: sabe dónde duermes, dónde trabajas, con quién hablas y a qué hora. Una aplicación **no puede** mirar nada de eso sin tu permiso. Pero un permiso que diste a la ligera hace de la aplicación un testigo permanente.

Los permisos que más pesan:

- **Ubicación** (*location*): una aplicación de mapas la necesita. Una de linternas o de juegos, no. La ubicación continua revela dónde vives, dónde trabajas, a qué clínica vas y a qué hora. Los dos sistemas ofrecen **ubicación aproximada** (unos cientos de metros) en vez de la precisa: úsala siempre que la aplicación no necesite saber en qué esquina estás.
- **Contactos** (*contacts*): una aplicación que los sube a un servidor revela nombres y teléfonos de personas que nunca aceptaron nada, tus familiares y tus colegas.
- **Micrófono y cámara** (*microphone, camera*): las aplicaciones de llamadas y de fotos los necesitan; casi ninguna otra. Android y iPhone muestran un punto de color en la pantalla cuando alguno está en uso, y conviene mirarlo.
- **Fotos, calendario, salud, Bluetooth** y la «actividad física», que algunas aplicaciones piden sin una razón clara.

Los dos sistemas te dan opciones en el momento: permitir **solo esta vez**, permitir **mientras la usas** o **no permitir**. «Siempre» solo para lo imprescindible. Además cada sistema tiene un **identificador publicitario** (*advertising ID*) que las aplicaciones usan para reconocerte entre ellas; en iPhone hay que dar permiso para el «rastreo» desde 2021 (se llama *App Tracking Transparency*), y en Android puedes eliminar ese identificador en los ajustes de anuncios.

### Práctica (práctica): Revisa los permisos de las aplicaciones de tu teléfono

Vas a mirar, sin cambiar nada todavía, quién tiene qué permiso en tu propio teléfono. Los nombres exactos de los menús cambian un poco según la marca y la versión (Android 16, iOS 26); si no encuentras uno, busca «permisos» o «privacidad» en el buscador de los ajustes.

1. En **Android**: Ajustes › Seguridad y privacidad › Privacidad › Administrador de permisos (en algunas marcas, Ajustes › Privacidad › Administrador de permisos). En **iPhone**: Ajustes › Privacidad y seguridad.
2. Entra a «Ubicación». Anota cuántas aplicaciones tienen el permiso y cuáles lo tienen «siempre».
3. Repite con «Micrófono», «Cámara» y «Contactos».
4. Para cada aplicación con acceso, pregúntate: ¿la necesita de verdad para lo que hace? Una de mapas, sí; una de recetas con tu ubicación, probablemente no.

Si quieres, después de mirar: cambia los permisos de dos o tres aplicaciones que no lo necesiten a «mientras se usa» o «nunca», o a ubicación aproximada, y comprueba que la aplicación sigue funcionando.

**Qué observar:** cuántas aplicaciones tienen tu ubicación o tu micrófono y cuántas lo necesitan de verdad. Es normal sorprenderse: muchas aplicaciones instaladas hace años conservan permisos que ya no usas. Si quitas un permiso y la aplicación deja de funcionar para algo esencial, siempre puedes volver a dárselo.

## Corredores de datos: quién compra y vende perfiles

Todo lo anterior produce datos. Alguien los junta y los vende. Son los **corredores de datos** (*data brokers*): empresas que reúnen información de muchas fuentes (aplicaciones, tarjetas de fidelidad, registros públicos, páginas web, otros corredores), la combinan en **perfiles** de personas y los venden a anunciantes, aseguradoras, bancos, campañas políticas y otras empresas. Casi nunca tienes una relación directa con ellos. No les entregaste nada: les llegó por la cadena.

> **Imagínalo así.** Es como un periodista que, sin entrevistarte, arma tu biografía con lo que le cuentan el panadero, el vecino y el cartero. Ninguno dijo nada grave; juntas, las piezas dicen mucho. Y luego vende la biografía.

Un informe de la Comisión Federal de Comercio de Estados Unidos (FTC, *Federal Trade Commission*, 2014, informe «Data Brokers: A Call for Transparency and Accountability») estudió a nueve corredores de datos y encontró que siete de los nueve compartían información con otro corredor del estudio: los datos pasan de mano en mano, y es difícil seguir su pista hasta el origen. Un perfil típico incluye datos demográficos (edad, ingreso, estado civil), **intereses** deducidos (le gusta correr, busca autos usados), compras, hogar y a veces **inferencias de salud** (por ejemplo, que alguien compra productos para diabéticos).

*Diagrama: **El viaje de un dato por los terceros.** Arriba, tú. A la izquierda, lo que haces: abrir un sitio, usar una aplicación, comprar con una tarjeta de fidelidad. En el centro, la red publicitaria y el medidor de audiencia reciben cada visita; de ahí el dato pasa al corredor de datos, que lo une con registros públicos y compras, y arma un perfil. A la derecha, los compradores: un anunciante, una empresa que calcula riesgo de crédito y otro corredor. De vuelta a ti llega el anuncio dirigido. En cada salto hay un tercero que tú no elegiste.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-3))

Las leyes han empezado a poner orden. En el Reglamento General de Protección de Datos de la Unión Europea (RGPD, *General Data Protection Regulation*, GDPR) tienes derecho a saber qué datos tiene una empresa sobre ti y a pedirle que los borre (los verás en el [capítulo 10](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html)). En California, la ley de borrado de datos (*Delete Act*) creó una plataforma única (DROP, *Delete Request and Opt-out Platform*) donde un residente pide una sola vez que **todos** los corredores registrados borren sus datos, y desde el 1 de agosto de 2026 los corredores deben procesar esas solicitudes. Es un ejemplo de hacia dónde van las leyes, no algo que aplique en todas partes; cada país tiene la suya, como verás en el [capítulo 11](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html).

> **Laboratorio interactivo: Un día de navegación simulado: visita cinco sitios y mira qué terceros reciben cada visita y qué perfil arman de ti**
>
> Visita cinco sitios de ejemplo, uno por uno (un diario, una tienda de ropa deportiva, un sitio de recetas, la página de vacunación de la clínica y un sitio de mapas) y mira qué terceros reciben cada visita. Cambia la protección de tu navegador: sin protección, con cookies de terceros bloqueadas (como en Firefox y Safari por defecto) o con un bloqueador de rastreadores. Sin protección, la red publicitaria recibe 4 visitas y las une; el medidor de audiencia, 4; el botón de red social, 2; y el corredor de datos recibe el perfil armado por la red. Con cookies bloqueadas, el medidor y el botón ya no te unen, pero la red publicitaria sigue haciéndolo por la huella digital. Con el bloqueador, ningún tercero recibe nada.
>
> Simulación guionada, sin red: los sitios y los terceros son ficticios (dominios .example). Se supone que la red publicitaria además de la cookie usa tu huella digital, y que el corredor de datos compra los perfiles de la red.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-lab-1

## Publicidad dirigida: cómo se decide qué anuncio ves

Cuando ves un anuncio de zapatillas justo después de mirar zapatillas, no es casualidad ni telepatía: es el último paso de una cadena. Hay dos formas de decidir qué anuncio mostrarte:

- **Publicidad contextual** (*contextual advertising*): el anuncio depende de **lo que estás leyendo ahora**. En una página de recetas, anuncios de cocina. No necesita saber quién eres.
- **Publicidad conductual** o **dirigida** (*behavioral advertising*): el anuncio depende de **lo que hiciste antes**, en muchos sitios, unido en un perfil. Necesita reconocerte.

La dirigida funciona con una subasta que ocurre **mientras carga la página**. Se llama **subasta en tiempo real** (*real-time bidding*, RTB):

*Diagrama: **Una subasta de anuncios en una décima de segundo.** Participantes: tú, el sitio que abres, la bolsa de anuncios (donde se subasta el espacio) y los anunciantes que pujan. (1) Abres la página. (2) El sitio avisa a la bolsa de anuncios que hay un espacio libre y le pasa lo que sabe de ti: tu identificador, tu ubicación aproximada, la página y tus intereses. (3) La bolsa envía esa información a muchos anunciantes a la vez. (4) Cada anunciante decide cuánto ofrece según el perfil. (5) La bolsa elige la oferta más alta. (6) Se carga el anuncio ganador en tu pantalla. Todo ocurre antes de que termines de leer el título. Los que no ganan también recibieron tus datos.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-4))

Fíjate en el detalle que importa: en el paso 3, tus datos se envían a **muchos** participantes, y la mayoría **no gana** la subasta, pero ya los recibió. Un informe de 2022 del Consejo Irlandés para las Libertades Civiles (ICCL, *Irish Council for Civil Liberties*) calculó que en Europa la subasta publicitaria expone los datos de una persona unas 376 veces al día, en promedio. Esa es una de las razones por las que los reguladores europeos miran con lupa este mercado.

Las plataformas han cambiado reglas con los años: en 2021, Apple obligó a las aplicaciones de iPhone a pedir permiso para el rastreo entre aplicaciones. Es un ejemplo de que un permiso bien diseñado cambia el mercado. Pero la regla principal sigue siendo la del título del capítulo: si no pagas por el servicio, tus datos suelen ser parte del precio.

## Patrones oscuros: el botón grande de «Aceptar todo»

Un aviso de cookies honesto debería permitir elegir con la misma facilidad con la que permite aceptar. Muchos no lo hacen. Los **patrones oscuros** (*dark patterns*, o **diseño engañoso**, *deceptive design*) son trucos de diseño que empujan al usuario a decidir en contra de su interés. En los avisos de cookies, los más comunes son:

- **Botón asimétrico:** «Aceptar todo» grande y de color; «Rechazar» pequeño, gris, o ausente.
- **Rechazo escondido:** para aceptar hace falta un clic; para rechazar, cinco, a través de menús.
- **Casillas marcadas de antemano:** todo activado, y tú debes ir apagando uno por uno (el caso Planet49 ya dijo que esto no es consentimiento).
- **«Interés legítimo» aparte** (*legitimate interest*, una de las bases legales del RGPD: la empresa puede usar tus datos sin pedirte consentimiento si dice que lo necesita, aunque tú puedes oponerte; lo verás en el [capítulo 9](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html)): una segunda lista de usos que sigue activada aunque rechazaste la primera.
- **Lenguaje confuso o culpabilizador:** «Sí, quiero una experiencia mejor» frente a «No, prefiero perder ventajas».

*Diagrama: **Dos avisos de cookies, dos costos de decir que no.** A la izquierda, un aviso honesto: tres botones del mismo tamaño (Aceptar todo, Rechazar todo, Elegir). Rechazar cuesta 1 clic, igual que aceptar. A la derecha, un aviso con patrones oscuros: un botón grande de «Aceptar todo» y un enlace pequeño de «Más opciones». Para rechazar de verdad hay que pasar por cinco clics: abrir las opciones, desactivar los ocho usos de la primera lista, abrir la pestaña del interés legítimo, oponerse a los seis usos de la segunda y guardar. Aceptar cuesta 1 clic.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-5))

Esto no es solo una molestia: es motivo de sanciones. En enero de 2022, la autoridad francesa de protección de datos (CNIL, *Commission Nationale de l'Informatique et des Libertés*) multó a Google con 150 millones de euros y a Facebook con 60 millones porque, en sus sitios, **rechazar las cookies era más difícil que aceptarlas**: aceptar costaba un clic y rechazar, varios. El Comité Europeo de Protección de Datos, que reúne a las autoridades de los países de la Unión, publicó en 2023 la versión final de sus directrices sobre diseño engañoso, con una lista de estos patrones. Pruébalos tú mismo:

> **Laboratorio interactivo: Dos avisos de cookies, uno honesto y uno con patrones oscuros: mira cuántos clics cuesta rechazar en cada uno**
>
> Intenta rechazar todo en cada aviso. El de la izquierda es honesto: rechazar cuesta 1 clic. El de la derecha usa patrones oscuros: aceptar cuesta 1 clic, pero rechazar de verdad exige 5 (más opciones, desactivar todos los usos de la primera lista, pestaña del interés legítimo, oponerse a todos y guardar). Cuenta tus clics, mira cuántos usos de tus datos quedan activos al final y pulsa «Mostrar los trucos» para ver señalados los patrones oscuros del aviso de la derecha.
>
> Tu tarea: rechazar todo en cada aviso. El contador cuenta cada clic que das hasta decidir. Para aceptar todo basta 1 clic en los dos. Para rechazar: 1 clic en el aviso 1 y, como mínimo, 5 en el aviso 2 (más opciones, desactivar todos, pestaña de interés legítimo, oponerse a todos y guardar). Es una simulación: no se guarda nada.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-lab-2

## Lo que puedes ajustar: navegador, buscador, permisos y modo privado (y lo que el modo privado no hace)

La buena noticia es que puedes reducir bastante el rastro con unos pocos ajustes, que toman minutos:

- **El navegador.** Elige uno que proteja por defecto (Firefox, Brave, Safari) o ajusta el tuyo: en Chrome, Ajustes › Privacidad y seguridad › Cookies de terceros › Bloquear cookies de terceros. Activa la protección contra rastreo. Un **bloqueador de contenido** (*content blocker*, como uBlock Origin) detiene la petición al tercero antes de que ocurra, y eso frena también píxeles y huellas.
- **Una señal para decir «no me vendas»:** el **control global de privacidad** (*Global Privacy Control*, GPC) es una opción del navegador que envía en cada visita un aviso de que no quieres que vendan o compartan tus datos. Algunas leyes, como las de California, obligan a los sitios a respetarla.
- **El buscador.** Los buscadores que no guardan un perfil por ti (DuckDuckGo, Brave Search, Startpage) reducen lo que se sabe de lo que buscas; los grandes tienen controles de actividad que puedes pausar o borrar.
- **Los permisos del teléfono,** como acabas de ver, y el identificador publicitario.
- **Cuentas:** salir de la cuenta del navegador o del buscador cuando no la necesitas, para que lo que haces no se asocie a tu nombre.
- **El modo privado** (*private mode*, también «incógnito»). Es el ajuste más malentendido, así que mira qué hace y qué no:

*Diagrama: **Lo que el modo privado hace y lo que no hace.** A la izquierda, lo que sí hace: no guarda en tu aparato el historial, las cookies ni lo que escribiste en formularios cuando cierras la ventana, y empieza cada sesión sin tus cookies. A la derecha, lo que no hace: tu proveedor de internet y, si usas una red de trabajo o de la escuela, quien la administra siguen viendo a qué sitios entras; el sitio que visitas sigue viendo tu dirección IP y tu huella; si inicias sesión en una cuenta, esa cuenta te reconoce; y lo que descargas se queda en tu aparato.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/02-el-rastro-que-dejas.html#02-diagrama-6))

En resumen: el modo privado protege tu privacidad **frente a quien comparte tu computador**, no frente a la red ni a los sitios. Si compartes un equipo y no quieres que el siguiente vea tu historial, sirve. Para lo demás, necesitas los otros ajustes.

### Práctica (en el navegador): Cuenta las cookies de terceros de un sitio que uses

Vas a abrir las herramientas del navegador para ver con tus propios ojos qué cookies guarda un sitio. No cambia nada ni envía datos a nadie.

1. Abre un sitio que uses con frecuencia (un diario o una tienda) y acepta o rechaza el aviso como siempre.
2. Abre las herramientas del navegador: pulsa F12, o Ctrl+Mayús+I en Windows y Linux, o Cmd+Opción+I en macOS.
3. En **Chrome o Edge**, ve a la pestaña «Aplicación» (*Application*) y, a la izquierda, a Almacenamiento › Cookies. En **Firefox**, a la pestaña «Almacenamiento» (*Storage*) › Cookies.
4. Verás una lista de dominios. Anota cuántos son distintos del dominio del sitio que visitas (el que ves en la barra de direcciones).
5. Repite en otro sitio, o con otro navegador, y compara.

**Qué observar:** cuántas cookies son de dominios distintos al del sitio, y de qué tipo de empresas parecen ser (anuncios, medición, redes sociales). El número varía mucho de un sitio a otro y de un navegador a otro: uno que bloquea terceros por defecto mostrará muchas menos.

## Lo que te llevas

Casi todo lo que haces en internet y en tu teléfono deja un rastro: **cookies** propias y de terceros, **píxeles** que avisan de una visita, **huellas** que te reconocen sin guardar nada y **permisos** que tú diste. Ese rastro alimenta a los **corredores de datos** y a la **publicidad dirigida**, que se decide en una subasta en una décima de segundo. Muchos avisos de cookies usan **patrones oscuros** para que aceptes. Tú puedes recortar el rastro con ajustes del navegador, un bloqueador, permisos más estrictos y el identificador publicitario apagado, y recordar que el modo privado no te oculta de la red ni del sitio. La regla práctica: si no pagas por el servicio, tus datos suelen ser parte del precio; revisa permisos y terceros.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una cookie propia y una de terceros?**
  Respuesta: La propia la pone el sitio que visitas; la de terceros la pone otro dominio cuyo contenido el sitio incrusta (un anuncio, un botón). La de terceros puede aparecer en muchos sitios, y por eso une visitas.
- **¿Por qué bloquear las cookies de terceros no basta para que no te reconozcan?**
  Respuesta: Porque hay otros métodos que no usan cookies: la huella digital del navegador (tu configuración), la dirección IP y los píxeles. Bloquear solo cookies deja esos caminos abiertos.
- **¿Qué es un píxel de seguimiento y qué sabe quien lo recibe?**
  Respuesta: Una imagen invisible incrustada en una página o un correo. Al cargarla, el servidor registra que alguien abrió esa página o correo, la hora, la IP y, a veces, una cookie.
- **¿Para qué sirve el permiso de ubicación aproximada?**
  Respuesta: Para darle a una aplicación solo una zona de unos cientos de metros en vez de tu posición exacta: sirve para clima o noticias locales sin revelar en qué esquina estás.
- **¿Por qué un aviso con «Aceptar todo» grande y «Rechazar» escondido es un problema legal y no solo de diseño?**
  Respuesta: Porque el consentimiento debe ser libre y rechazar debe ser tan fácil como aceptar. En 2022 la autoridad francesa multó a Google y a Facebook por ello.
- **¿Qué protege el modo privado y qué no?**
  Respuesta: Protege frente a quien comparte tu aparato (no guarda historial ni cookies al cerrar). No oculta tu IP ni tu actividad ante el sitio, tu proveedor de internet o la red de tu trabajo, ni te desconecta de las cuentas en las que iniciaste sesión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *canvas fingerprinting* y por qué el dibujo de una imagen invisible puede servir para reconocer a un navegador?
   Pista: busca «canvas fingerprinting explicado».
2. ¿Cómo hace Firefox para dar a cada sitio su propio «frasco» de cookies y qué problemas rompe?
   Pista: busca «Total Cookie Protection partición de cookies».
3. ¿Qué diferencia hay entre «consentimiento» e «interés legítimo» como base para usar tus datos en publicidad?
   Pista: busca «RGPD artículo 6 interés legítimo publicidad».
4. ¿Qué son los SDK (*software development kits*, kits de desarrollo) de terceros dentro de una aplicación móvil y qué datos pueden recoger?
   Pista: busca «SDK de terceros aplicaciones privacidad».
5. ¿Qué leyes o autoridades de tu país regulan las cookies y los avisos de rastreo?
   Pista: busca el nombre de tu país y «autoridad de protección de datos cookies».

## Para saber más

### Para saber más

- [Cover Your Tracks (EFF)](https://coveryourtracks.eff.org/) · la prueba pública de tu huella digital, en inglés
- [Eckersley: «How Unique Is Your Web Browser?» (EFF, 2010)](https://www.eff.org/deeplinks/2010/05/every-browser-unique-results-fom-panopticlick) · el estudio clásico de la huella del navegador, en inglés
- [Privacy Rights Clearinghouse: qué significa el informe de la FTC sobre corredores de datos (2014)](https://privacyrights.org/resources-tools/advocacy/ftcs-data-broker-report-what-does-it-mean-you) · un resumen del informe citado en este capítulo, en inglés
- [ICCL: «The Biggest Data Breach» (2022)](https://www.iccl.ie/RTB) · el informe sobre la subasta publicitaria en tiempo real, en inglés
- [Comité Europeo de Protección de Datos: directrices 03/2022 sobre diseño engañoso](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-032022-deceptive-design-patterns-social-media_en) · los patrones oscuros, descritos por las autoridades, en inglés
- [DROP, la plataforma de borrado de California](https://cppa.ca.gov/data_brokers/) · cómo un residente pide el borrado a todos los corredores registrados, en inglés
- [Global Privacy Control](https://globalprivacycontrol.org/) · la señal de «no me vendas» y los navegadores que la envían, en inglés
