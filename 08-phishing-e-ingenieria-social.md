---
titulo: "Engaños: *phishing* e ingeniería social"
curso: "Protección de datos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Engaños: *phishing* e ingeniería social

*El cifrado más fuerte y la contraseña más larga no sirven si alguien te convence de entregar lo que protegen. Este capítulo explica por qué el engaño funciona (urgencia, autoridad y miedo), cómo se ve un correo, un SMS o una llamada falsos, cómo se arma el fraude del jefe que pide una transferencia urgente, qué cambia con las voces y los videos falsos hechos con IA, la regla de oro de verificar por otro canal y qué hacer, y en qué orden, si ya caíste. Dos laboratorios: uno con diez mensajes de la clínica en los que marcas cuáles son falsos, y otro que desarma enlaces parecidos para mostrar cuál es el dominio de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué el engaño funciona: urgencia, autoridad y miedo

La **ingeniería social** (*social engineering*) es manipular a una persona, no a una máquina, para que haga algo que no debería: entregar una contraseña, abrir un archivo, hacer un pago. Es la técnica de ataque más usada porque es la más barata: convencer a una persona cuesta menos que romper un cifrado. Y es la que más ocurre dentro de las filtraciones del [capítulo 14](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html): una contraseña larga y única, un segundo factor y un disco cifrado no sirven de nada si la persona entrega la llave.

> **Imagínalo así.** Piensa en un cerrajero ladrón que no fuerza ninguna puerta. Se pone un chaleco de la empresa de gas, toca el timbre y dice «hay una fuga en el edificio, ábrame ya». Nadie le revisa la credencial: el chaleco da autoridad, la fuga da miedo y el «ya» da urgencia. Lo que se ataca es la reacción, no la cerradura.

Casi todos los engaños tocan las mismas **tres palancas**, y reconocerlas vale más que memorizar señales:

- **Urgencia**: «hoy», «en una hora», «último aviso». La prisa te quita el tiempo de verificar, que es justo lo que el atacante no quiere que hagas.
- **Autoridad**: el mensaje dice venir de un jefe, un banco, una aseguradora, la policía o un médico. Nos cuesta decir que no a quien manda o sabe más.
- **Miedo**: una multa, una cuenta bloqueada, un familiar en problemas, una historia clínica que se pierde. El miedo tapa el juicio. (La contraparte también funciona: una recompensa, un premio o la curiosidad de un resultado «pendiente».)

Un engaño no es un mensaje suelto. Tiene una **cadena**, y conocerla ayuda a ver dónde se puede cortar: el atacante recoge datos sobre ti (de redes sociales, de filtraciones, de la web de la clínica); arma un **cebo** (el mensaje) con esas palancas; te presiona a actuar rápido; tú haces la acción (un clic, un pago, un código); y él cobra. Cuanto más personal es el cebo, más creíble: por eso los datos filtrados de un sitio se convierten después en mensajes convincentes en otro.

*Diagrama: **La cadena de un engaño.** Cinco eslabones: el atacante recoge datos sobre ti; arma un cebo con tus datos (un correo, un mensaje de texto, una llamada); aplica presión con urgencia, autoridad o miedo; tú actúas (haces clic, das un código, pagas); él cobra (dinero o una cuenta). Debajo de cada eslabón, qué lo corta: datos públicos mínimos, saber que el cebo existe, parar ante la prisa, verificar por otro canal antes de actuar y avisar rápido después.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-1))

Se llama **phishing** (*phishing*, de *fishing*, pescar: lanzar un cebo a muchos y esperar que alguien pique) al engaño que llega por mensaje. Cuando el cebo es personal y va dirigido a una persona o un cargo específico, se llama *spear phishing* (*phishing* dirigido, de «arpón»). Los hay por correo, por **SMS** (*Short Message Service*, mensaje de texto), por teléfono, por redes y por mensajería. Este capítulo los recorre uno por uno, en la clínica de ejemplo y fuera de ella.

## *Phishing* por correo: el remitente, el enlace y el dominio parecido

El correo es el canal clásico. Para juzgar uno hay que mirar tres cosas, en este orden.

**1. El remitente.** Un correo muestra un **nombre** («Clínica Ejemplo, citas») y una **dirección** (`citas@clinica.ejemplo.com`). El nombre lo escribe quien envía y puede ser cualquiera; **la dirección es lo que vale**. Casi todos los programas de correo muestran solo el nombre: toca o pasa el puntero para ver la dirección completa. Y aun la dirección puede **suplantarse** (*spoofing*, hacer que parezca otra) o venir de una cuenta real vulnerada, así que no es una prueba definitiva: los servidores de correo tienen sus propias comprobaciones de autenticidad (**SPF**, *Sender Policy Framework*; **DKIM**, *DomainKeys Identified Mail*; y **DMARC**, *Domain-based Message Authentication, Reporting and Conformance*) y los buenos programas marcan con un aviso lo que no las pasa. Si el aviso aparece, créele; si no aparece, no concluyas que es seguro.

**2. El enlace.** Lo que dice el texto de un enlace y a dónde lleva pueden ser cosas distintas. «Ver tu cita» puede llevar a cualquier lugar. En una computadora, pasa el puntero sin hacer clic y mira abajo a la izquierda: ahí aparece el destino real. En el teléfono, mantén el dedo presionado sobre el enlace. Y mira **el dominio**, que es lo único que no se puede falsificar.

**3. El tono y la petición.** Un mensaje legítimo rara vez te pide una contraseña, un código ni un pago por una vía inesperada, y rara vez te amenaza con consecuencias inmediatas. Si el mensaje aprieta, el motivo suele ser que no aguantaría que lo verificaras.

*Diagrama: **Anatomía de un correo falso.** Un correo de ejemplo con cinco señales marcadas: (1) el nombre dice «Clínica Ejemplo», pero la dirección real es de un dominio parecido, no del de la clínica; (2) el asunto crea urgencia («su acceso vence hoy»); (3) el saludo es genérico, sin tu nombre; (4) el botón dice «Mantener mi acceso», pero el enlace lleva a otro dominio; (5) la petición es entrar a escribir tu usuario y tu contraseña. Cada señal sola puede ser inocente: el conjunto es lo que delata.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-2))

### Leer una dirección de Internet

Una dirección (**URL**, *Uniform Resource Locator*, localizador de recursos) se lee **de derecha a izquierda, hasta la primera barra**. Eso que está justo antes de la primera `/` es el nombre de la máquina; y las dos últimas partes de ese nombre (a veces tres, como en `empresa.com.co`) son el **dominio** (*domain*), que es lo que pertenece a alguien. Todo lo que está antes del dominio, separado por puntos, son subdominios que **el dueño del dominio puede crear a su gusto**. En el curso, la clínica usa nombres que **terminan en `clinica.ejemplo.com`**: `www.clinica.ejemplo.com`, `portal.clinica.ejemplo.com`. Eso es lo que debes reconocer como suyo, leyendo de derecha a izquierda hasta la primera barra. Un nombre como `portal.clinica.ejemplo.com.citas-pago.example` **no termina así**: termina en `citas-pago.example`, es de quien sea dueño de ese dominio, aunque a simple vista parezca el primero. Es el truco más usado.

Los trucos del dominio parecido son pocos, y el laboratorio de más abajo los reúne:

*Diagrama: **Cómo se lee una dirección.** Una dirección de ejemplo partida en piezas: el esquema (`https`), el nombre de la máquina hasta la primera barra, y la ruta. En el nombre, de derecha a izquierda: la terminación (`.com`), el dominio (`ejemplo.com`) y los subdominios (`portal.clinica`); el nombre completo termina en `clinica.ejemplo.com`, que es lo propio de la clínica. Debajo, la misma dirección con el truco del subdominio disfrazado: el dominio real pasa a ser `citas-pago.example`, que es de otra persona.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-6))

- **El subdominio disfrazado**: poner el nombre del sitio verdadero al principio y el real al final.
- **El guion en lugar del punto**: `portal-clinica-ejemplo.example` no es `portal.clinica.ejemplo.com`.
- **El arroba**: lo que va antes de una `@` en una dirección es un nombre de usuario, no el sitio; el sitio es lo que viene después.
- **La letra parecida**: `rn` por `m`, `1` por `l`, `0` por `o`.
- **Las letras de otro alfabeto** (un **homógrafo**, *homograph*): una `о` cirílica se ve igual que una `o` latina. Los navegadores muestran estas direcciones en un formato raro, que empieza con `xn--` (*punycode*), justamente para que se note.
- **El acortador**: un enlace corto de servicios como bit.ly o similares esconde el destino.

Y una aclaración importante: **el candado del navegador no prueba que el sitio sea honesto**. Como viste en el [capítulo 4](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html), el candado dice que la conexión con ese sitio va cifrada, no quién es el sitio ni qué quiere de ti. Casi todos los sitios de engaño también tienen candado.

> **Laboratorio interactivo: Anatomía de un enlace: pasa el puntero sobre direcciones parecidas y mira cuál es el dominio de verdad**
>
> Ocho enlaces de mensajes de la clínica. Pasa el puntero (o toca) cada enlace: la barra de estado muestra a dónde lleva de verdad. Antes de ver el desglose, decide con el botón «Es del sitio de la clínica» o «No lo es». El laboratorio descompone la dirección en esquema, usuario, subdominios y dominio y resalta el dominio de verdad, con el nombre del truco. En este ejercicio, lo de la clínica termina en `clinica.ejemplo.com`; lo que termina en `.example` es de un tercero (ese sufijo está reservado para ejemplos por el RFC, *Request for Comments*, el documento de estándares de Internet número 2606).
>
> Ninguno de los enlaces es real ni se abre. En este ejercicio, lo de la clínica termina en `clinica.ejemplo.com`; todo lo que termina en `.example` es de un tercero (un sufijo reservado para ejemplos). Lee el nombre de derecha a izquierda hasta la primera barra: el dominio son sus dos últimas partes (a veces tres, como en `empresa.com.co`) y los puntos y palabras de la izquierda son subdominios que el dueño crea a su gusto.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-lab-2

### Práctica (en el navegador): Mira, sin hacer clic, el remitente y los enlaces de un correo sospechoso de tu carpeta de no deseado

Vas a analizar un mensaje **sin abrir nada**: no hagas clic en enlaces ni en archivos. Si no tienes ninguno en el correo no deseado (*spam*), pide a alguien un ejemplo o busca en tu bandeja un mensaje que ya sepas que es publicidad dudosa. No lo respondas.

1. Abre la carpeta de no deseado o spam y elige un mensaje que pida algo (datos, un pago, «verificar» una cuenta).
2. Mira el remitente completo: no solo el nombre, sino la dirección. En el computador, pasa el puntero sobre el nombre; en el teléfono, toca el nombre o la flecha de «detalles».
3. Pasa el puntero (o mantén el dedo) sobre cada enlace y lee el destino real, sin hacer clic. Separa el dominio: las dos últimas partes (a veces tres, como en `empresa.com.co`) antes de la primera `/`.
4. Anota qué palanca usa (urgencia, autoridad, miedo) y cuántas señales de las anteriores tiene.

**Qué observar:** qué detalles delatan que el mensaje no viene de quien dice: el dominio de la dirección frente al del enlace, el saludo genérico, la prisa o el motivo imposible. Fíjate también si tu programa de correo marcó el mensaje con algún aviso de autenticidad.

## Por SMS, por WhatsApp y por teléfono: *smishing* y *vishing*

El mismo engaño cambia de canal según donde nos encuentre mejor. Dos nombres útiles: **smishing** (*SMS phishing*, por SMS o por mensajería) y **vishing** (*voice phishing*, por voz, es decir por llamada).

El **smishing** funciona porque el teléfono nos da confianza y los mensajes son cortos, sin los detalles que delatan un correo. Un caso muy cercano: el lunes 7 de diciembre de 2026, un paciente llamó a la recepción de la clínica porque había recibido un SMS «de la clínica», con su nombre y la fecha de su última cita, que le exigía pagar una «multa por inasistencia» de 12,50 USD en un enlace. La clínica no cobra multas por enlaces ni bloquea historias clínicas. El mensaje usaba las tres palancas: urgencia («pague hoy»), autoridad («le escribe la clínica») y miedo («se bloqueará su historia clínica»). Y apuntaba a un dominio inventado, `clinica-ejemplo-pagos.example`, que parece de la clínica pero no lo es.

Lo que lo hacía creíble eran los datos exactos: nombre y cita. Esa es la señal más engañosa, porque nos parece que solo la clínica podría saberlo. **Que alguien conozca datos tuyos no prueba que sea quien dice**: los datos se filtran, se compran y se juntan (de eso va el [capítulo 14](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html)).

Otros engaños por mensajería que se repiten:

- **«Hola, cambié de número»**: un mensaje de WhatsApp de un número desconocido que dice ser un familiar o un jefe, y pide dinero o «un favor urgente».
- **El código que no se comparte**: te escriben «por error» pidiendo que reenvíes el código de seis dígitos que te llegó por SMS. Ese código es la llave de tu cuenta de mensajería.
- **Códigos QR** (*Quick Response*, respuesta rápida; *quishing*, de *QR* + *phishing*): un QR pegado sobre otro, en un cartel o una factura, que lleva a un sitio falso. Un QR es solo una dirección: míralo antes de abrir lo que muestra el teléfono.

El **vishing** añade la voz, y con ella la presión de la conversación. Una llamada que dice ser del banco, de la aseguradora, de un juzgado o de «soporte técnico» y que te pide un código, una clave o que instales un programa. Dos hechos clave: **el número de origen se puede falsificar** (la pantalla puede mostrar el número real del banco), y **ninguna entidad seria te pide por teléfono un código de un solo uso, un PIN (*Personal Identification Number*, número de identificación personal) o una contraseña completa**: te los piden solo quienes quieren entrar a tu cuenta mientras hablan contigo.

> **Laboratorio interactivo: ¿Real o falso?: diez correos y mensajes de la clínica; marca los falsos y mira las señales que se te pasaron**
>
> Verás diez mensajes de la clínica, uno por uno: correos, SMS, un WhatsApp y una llamada. Marca cada uno como «Real» o «Falso». Después de cada respuesta, el laboratorio dice si acertaste y por qué: las señales que delatan al falso o las que sostienen al real. Al final suma tu puntaje y cuenta qué señales se te pasaron más. En este ejercicio, las direcciones legítimas de la clínica terminan en `clinica.ejemplo.com` y las falsas en `.example` u otro dominio distinto.
>
> Los mensajes son inventados, del mundo de la clínica de ejemplo; ningún enlace funciona. Las direcciones legítimas terminan en `ejemplo.com`; las falsas, en `.example` (un sufijo reservado para ejemplos, RFC 2606). Los cinco falsos y los cinco reales están siempre en el mismo orden.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-lab-1

## El fraude del jefe: la transferencia urgente que pide el director

Un engaño dirigido a una organización, y uno de los más costosos: el **fraude del jefe** (*CEO fraud*, o **BEC**, *business email compromise*, compromiso del correo empresarial). Alguien se hace pasar por un directivo, o por un proveedor, y le pide a la persona que maneja el dinero que haga un pago urgente. No hay enlace, ni archivo, ni programa malicioso: solo un correo bien escrito y una persona que quiere ayudar a su jefe. Por eso los filtros no lo detienen.

En la clínica de ejemplo se vería así. La contadora, la única que prepara los pagos, recibe un correo «de Joaquín Ferrer», desde `joaquin.ferrer@clinica-ejemplo.example`, que dice que está en una reunión, que no lo llame, y que pague hoy 4.800 USD a un proveedor nuevo con una cuenta que le adjunta. La palanca es la autoridad (es el administrador), el tiempo («hoy, antes de las 15:00») y un cierre que corta la verificación («no me llames»). Y la dirección es parecida, pero no es la de la clínica (`@clinica.ejemplo.com`).

*Diagrama: **El fraude del jefe y cómo se corta.** El atacante investiga quién manda y quién paga; escribe a la contadora como si fuera el administrador, desde una dirección casi igual; pide un pago urgente de 4.800 USD a un proveedor nuevo y que no llame. Camino 1, sin verificación: la contadora paga y el dinero sale. Camino 2, con la regla de la clínica: ante un proveedor nuevo y un monto fuera de lo habitual, llama al número que ya conoce de Joaquín (no al del correo) y pide una segunda aprobación; él dice que no pidió nada y el pago se detiene.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-3))

No es un riesgo teórico. El **IC3** (*Internet Crime Complaint Center*, centro de quejas de delitos en Internet) de la oficina federal de investigación de Estados Unidos (*Federal Bureau of Investigation*, FBI) informó pérdidas de 2.770 millones de dólares por compromiso de correo empresarial solo en 2024, entre las quejas que recibió. El IC3 es una oficina de Estados Unidos, pero el esquema es el mismo en todos los países.

La defensa es de procesos, no de tecnología, y cabe en cuatro reglas:

1. **Todo pago nuevo o fuera de lo habitual se confirma por otro canal**: se llama al número que ya tenías guardado, nunca al que viene en el correo.
2. **Dos personas para pagar** cualquier monto sobre un umbral, y también para cambiar una cuenta de un proveedor.
3. **Nadie puede pedir saltarse el proceso** «por urgencia». Si lo pide, es la señal.
4. **Una cultura donde preguntar no es ofender**: la contadora que llama a Joaquín para confirmar lo ha hecho bien aunque el pago fuera real.

## Voces y videos falsos hechos con IA

Hasta hace poco, la voz y la cara eran las pruebas de identidad más confiables: si oías a tu jefe, era tu jefe. Eso cambió. Los modelos de **inteligencia artificial** (*artificial intelligence*, IA) pueden clonar una voz con segundos de audio y generar un video de una persona diciendo lo que nunca dijo. A esa falsificación se le llama ***deepfake*** (*deep*, aprendizaje profundo, y *fake*, falso). Cómo funcionan esos modelos es tema de [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html) y de [IA responsable](https://aaramirez.github.io/ia-responsable/05-privacidad.html); aquí importa lo que cambia para ti.

> **Un caso real.** En 2024, la firma de ingeniería Arup confirmó que una empleada de su oficina de Hong Kong había sido engañada con una videollamada en la que aparecían, falsificados con IA, el director financiero y otros colegas. La policía de Hong Kong informó de que la empleada, que al principio sospechaba de un correo, hizo 15 transferencias por un total de 200 millones de dólares de Hong Kong, unos 25 millones de dólares de Estados Unidos. La empresa dijo que sus sistemas no fueron comprometidos: lo que se engañó fue a la persona.

La lección no es «aprende a detectar la falsificación»: los videos y las voces buenos ya no tienen defectos visibles. La lección es **no usar la cara ni la voz como prueba**. Medidas que funcionan:

- **Una palabra clave acordada** (en la familia, y en el equipo para pagos y accesos), que no se dice por escrito en ningún canal público.
- **Devolver la llamada** al número conocido de la persona, o escribirle por el canal habitual.
- **Pedir algo que solo esa persona sepa**, o una acción que solo ella pueda hacer.
- **Desconfiar de la urgencia**, que es la misma de antes: la tecnología cambió, la receta no.

## La regla de oro: verificar por otro canal

Todo lo anterior se resume en una acción: **antes de actuar ante una petición urgente de datos o dinero, verifica por otro canal**. Un canal distinto es uno que **tú inicias**, con datos que **ya tenías**, no los del mensaje.

- Si un SMS dice ser de la clínica, **no uses el enlace ni el teléfono del mensaje**: llama a la clínica con el número que está en su sitio (que escribes tú en el navegador) o en tu carnet.
- Si un correo del «jefe» pide un pago, **llama al jefe** a su número, o ve a su oficina.
- Si una llamada dice ser de tu banco, **cuelga y marca el número que está en tu tarjeta**. Mejor aún: espera un minuto, porque algunas líneas quedan abiertas unos segundos después de colgar.
- Si un mensaje pide entrar a una cuenta, **escribe tú la dirección** en el navegador o abre la aplicación oficial, y no el enlace.

*Diagrama: **Verificar por otro canal.** Llega una petición que pide datos o dinero. Si pide algo urgente, parar. Preguntar: ¿la pedí yo y la esperaba? Si no, no hacer nada con lo que trae el mensaje (ni enlace ni teléfono). Buscar el contacto real por un canal que tú inicias: el número guardado, la dirección escrita a mano, la aplicación oficial. Preguntar allí. Si confirman, actuar; si no, no pagar, no responder, avisar a quien corresponda y borrar el mensaje.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-4))

Hay una consecuencia que también es de diseño: **una organización debe facilitar verificar**. Si la clínica pide siempre por el mismo canal los pagos, y tiene una lista de números de contacto conocida, verificar toma un minuto. Si no la tiene, verificar parece estorbar y se omite.

## Si ya caíste: qué cambiar, a quién avisar y en qué orden

Todos pueden caer, también quien enseña esto. Lo que cambia el resultado es **la rapidez y el orden** de lo que se hace después, y que la persona avise sin miedo a que la castiguen: un aviso a los diez minutos puede salvar un pago; uno a los tres días casi nunca.

*Diagrama: **Si ya caíste, en este orden.** Primero, parar: dejar de interactuar y desconectar el equipo si instalaste algo. Segundo, avisar al banco o a quien pueda frenar el dinero, el primer minuto cuenta. Tercero, cambiar contraseñas desde otro equipo limpio, empezando por el correo, y cerrar las demás sesiones. Cuarto, activar o revisar el segundo factor y las reglas del correo, por si el atacante dejó un reenvío. Quinto, avisar en la organización a quien corresponda, con captura del mensaje y la hora. Sexto, denunciar, y vigilar movimientos y cuentas en las semanas siguientes.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html#08-diagrama-5))

1. **Para.** No respondas ni hagas más clics. Si abriste un archivo o instalaste un programa, desconecta el equipo de la red (wifi o cable) y apágalo si no sabes qué hacer.
2. **Si hubo dinero, llama de inmediato al banco**, antes que a nadie más: en las primeras horas todavía se puede pedir que frenen o recuperen la transferencia. Cada hora baja la posibilidad.
3. **Cambia contraseñas desde otro dispositivo limpio**, primero la del **correo** (con él se reinician todas las demás) y la de cualquier cuenta donde hayas escrito datos en el sitio falso, y cambia también las otras cuentas donde usabas la misma contraseña (por eso el [capítulo 6](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html) insiste en contraseñas únicas). Cierra todas las sesiones abiertas.
4. **Revisa el segundo factor y el correo**: que no haya métodos nuevos que no pusiste, ni **reglas de reenvío** que manden copia de tu correo a otra dirección (un truco clásico para espiar después).
5. **Avisa a la organización**: al técnico de sistemas, al administrador o al delegado de protección de datos, con una captura del mensaje, la hora y qué hiciste. Si el engaño tocó datos de personas (pacientes, empleados), puede ser una **brecha de datos** con plazos legales: es el tema del [capítulo 14](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html).
6. **Denuncia y vigila**: a la autoridad de tu país (en Estados Unidos, el IC3; en otros países, la policía de delitos informáticos o el equipo nacional de respuesta a incidentes) y mantén vigilados tus movimientos y tus cuentas las semanas siguientes.

Y la parte de la cultura: **quien avisa rápido no es el culpable, es la mejor defensa**. En la clínica se avisa sin castigo, porque si el miedo a la sanción hace que las personas escondan el error, el atacante tiene días de ventaja. La respuesta técnica a incidentes en el lado de la empresa está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/12-deteccion-y-respuesta.html), y las defensas técnicas contra el *phishing* en tiempo real, en [su capítulo 8](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html).

## Lo que te llevas

**Ante una petición urgente de datos o dinero, verifica por otro canal antes de actuar.**

- El engaño ataca a la persona con tres palancas: urgencia, autoridad y miedo. Si el mensaje te aprieta, es la señal.
- El remitente se mira por la dirección, el enlace por su dominio de verdad y la petición por lo que pide: contraseñas, códigos y pagos no se piden por mensaje.
- Que alguien conozca datos tuyos no prueba que sea quien dice. La voz y la cara tampoco: usa una palabra clave y devuelve la llamada.
- Si caíste: para, llama al banco, cambia el correo, avisa rápido y sin culpa.

## Pruébate

### Pruébate

- **¿Cuáles son las tres palancas del engaño y por qué la urgencia es la más reveladora?**
  Respuesta: Urgencia, autoridad y miedo. La urgencia es la más reveladora porque el atacante necesita que no verifiques: si el mensaje aprieta, es que no aguantaría una verificación.
- **Un correo muestra el nombre «Clínica Ejemplo» pero la dirección es `citas@clinica-ejemplo.example`. ¿Qué mirarías y qué concluyes?**
  Respuesta: La dirección, no el nombre: el nombre lo escribe quien envía. La dirección no termina en `clinica.ejemplo.com`, así que no viene de ella.
- **¿De quién es `portal.clinica.ejemplo.com.citas-pago.example`?**
  Respuesta: De quien sea dueño de `citas-pago.example`: el dominio son las dos últimas partes (a veces tres, como en `empresa.com.co`) antes de la primera barra. Lo anterior son subdominios que el dueño crea a su gusto.
- **El enlace de un SMS lleva a un sitio con candado en el navegador. ¿Quiere decir que es de fiar?**
  Respuesta: No. El candado solo dice que la conexión va cifrada con ese sitio, no que el sitio sea honesto. Casi todos los sitios de engaño también lo tienen.
- **Un correo «del administrador» pide a la contadora un pago urgente de 4.800 USD a un proveedor nuevo y que no lo llame. ¿Cuál es el paso que lo detiene?**
  Respuesta: Llamar al administrador a su número conocido (no al del correo) y exigir una segunda aprobación, porque es un proveedor nuevo y el pedido evita justamente la verificación.
- **¿Qué sirve contra una videollamada falsificada con IA, si ya no se puede detectar a ojo?**
  Respuesta: No usar la cara ni la voz como prueba: una palabra clave acordada, devolver la llamada al número conocido y pedir algo que solo esa persona pueda hacer.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son SPF, DKIM y DMARC, y cómo ayudan a un servidor de correo a saber si un mensaje viene de quien dice?
   Pista: busca «SPF DKIM DMARC explicado».
2. ¿Cómo se falsifica el número que aparece en la pantalla en una llamada y qué hacen los operadores para frenarlo?
   Pista: busca «caller ID spoofing STIR SHAKEN».
3. ¿Cómo se falsifica el número que aparece en la pantalla durante una llamada (*caller ID spoofing*) y qué hacen los operadores para evitarlo?
   Pista: busca «STIR SHAKEN caller ID».
4. ¿Cómo se clona una voz con IA con tan poco audio y qué se está haciendo para marcar el contenido sintético?
   Pista: busca «voice cloning deepfake detección C2PA».
5. ¿Qué es la «recuperación de fondos» (*recall*) de una transferencia bancaria y por qué las primeras horas importan?
   Pista: busca «business email compromise recall wire transfer».

## Para saber más

### Para saber más

- [FBI IC3, informe anual de 2024](https://www.ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf) · las cifras de pérdidas por tipo de delito, en inglés
- [Arup y la videollamada falsificada con IA (CNN, 2024)](https://www.cnn.com/2024/05/16/tech/arup-deepfake-scam-loss-hong-kong-intl-hnk) · cómo se descubrió el engaño y qué dijo la empresa, en inglés
- [RFC 2606: nombres de dominio reservados para ejemplos](https://www.rfc-editor.org/rfc/rfc2606) · por qué .example es seguro para los ejemplos, en inglés
- [Seguridad informática, capítulo 8](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html) · el phishing en tiempo real y por qué una llave de acceso lo resiste
- [Seguridad informática, capítulo 12](https://aaramirez.github.io/seguridad-informatica/12-deteccion-y-respuesta.html) · la respuesta técnica a un incidente
