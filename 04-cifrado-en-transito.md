---
titulo: "Cifrado en tránsito: HTTPS, wifi público, VPN y mensajería"
curso: "Protección de datos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cifrado en tránsito: HTTPS, wifi público, VPN y mensajería

*Un dato casi nunca está quieto: sale de tu teléfono, cruza el wifi de un café, pasa por varias redes y llega a un servidor. A cada paso hay alguien que podría mirar. Este capítulo recorre el camino con la caja y el candado del anterior: qué protege el candado del navegador, qué ve quien comparte tu wifi, qué hace de verdad una VPN, por qué un mensaje cifrado «de extremo a extremo» no lo puede leer ni la empresa que lo transporta y qué sigue a la vista aun cuando todo va cifrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html.

El material de Computación está en proceso de curado: puede tener errores.

## El candado del navegador: HTTPS y los certificados

Entras al portal de pacientes de la clínica, `portal.clinica.ejemplo.com`, desde el teléfono. Tu navegador y el servidor de la clínica no se hablan directamente: entre ustedes hay una cadena de equipos, la del wifi, la de tu operador y varias más, de los que no sabes nada. Cualquiera de ellos podría copiar lo que pasa. A un dato que está **viajando** se le llama **dato en tránsito** (*data in transit*), y **cifrar en tránsito** es meterlo en la caja con candado antes de que salga y abrirla solo al llegar.

> **Imagínalo así.** Tu navegador y el sitio quieren intercambiar papeles por medio de un mensajero que ve todo. Primero se ponen de acuerdo, en voz alta y con el mensajero oyendo, en una llave nueva que solo ellos conocerán (¿cómo, si el mensajero oye? con el truco de las llaves públicas del capítulo 3). Después meten cada papel en una caja cerrada con esa llave. El mensajero sigue viendo pasar cajas, pero no lo que dicen.

Eso es **HTTPS** (*HyperText Transfer Protocol Secure*, «protocolo seguro de transferencia de hipertexto»): el protocolo de siempre de la web, **HTTP**, dentro de una conexión cifrada con **TLS** (*Transport Layer Security*, «seguridad de la capa de transporte»), el sucesor de un viejo sistema llamado SSL (*Secure Sockets Layer*). La versión actual, TLS 1.3, está en el [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) (agosto de 2018; un **RFC**, *Request for Comments*, es cada documento que define un estándar de Internet). TLS hace tres cosas al mismo tiempo: **cifra** (nadie lee), **protege la integridad** (nadie cambia nada sin que se note, con la huella del capítulo 3) y **autentica al sitio** (comprueba que hablas con quien dice ser, y no con otro). Esa tercera es la menos conocida y la más importante, porque un cifrado perfecto hacia un impostor solo protege al impostor.

*Diagrama: **El saludo de HTTPS.** Tu navegador saluda y dice qué formas de cifrar entiende (1); el sitio responde con su certificado y su parte de una llave (2); el navegador comprueba el certificado (3); ambos acuerdan una llave de sesión que nunca viajó (4); desde ahí todo va cifrado con esa llave (5). A la derecha, qué ve quien escucha en cada fase: el saludo a la vista, y luego solo bytes sin sentido.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-diagrama-1))

¿Cómo sabe tu navegador que el sitio es el verdadero? Con un **certificado** (*certificate*): un documento digital que dice «la clave pública `X` pertenece al dominio `portal.clinica.ejemplo.com`» y que lleva la **firma digital** de una **autoridad certificadora** (*certificate authority*, **CA**), una organización en la que tu sistema ya confía. Es la solución a la pregunta que quedó abierta en el capítulo 3: cuando Ana recibe un candado abierto, ¿cómo sabe que es de Beto? Porque trae el sello de alguien que comprobó que Beto es Beto. Tu navegador y tu sistema operativo traen de fábrica una lista de autoridades de confianza, unas decenas de organizaciones (el *root store*). Cada certificado se verifica con una cadena de firmas que llega a una de ellas.

Antes de entregar el certificado, la autoridad comprueba que quien lo pide controla el dominio. Hoy eso se hace de forma automática: la autoridad gratuita Let's Encrypt, entre otras, lo emite en segundos con un protocolo llamado ACME (*Automatic Certificate Management Environment*).

Los certificados caducan, y cada vez más pronto. Desde el 15 de marzo de 2026, según el acuerdo del foro de navegadores y autoridades (CA/Browser Forum), un certificado nuevo vale como máximo **200 días**; bajará a 100 días en marzo de 2027 y a 47 días en marzo de 2029. Un certificado de vida corta limita el daño si una llave privada se filtra, y obliga a renovar de forma automática. Cuando un sitio olvida renovar, el navegador muestra una advertencia a pantalla completa y casi nadie sigue.

Un malentendido que conviene cortar de raíz: el candado **no significa que el sitio sea honesto**, solo que la conexión es privada y que el nombre del dominio es el que dice el certificado. Los sitios de *phishing* (capítulo 8) también tienen HTTPS, porque conseguir un certificado para un dominio propio cuesta nada. Lo que el candado te asegura es que nadie en el camino lee ni cambia lo que mandas **al dominio que ves**. Si ese dominio es `clinica-ejemplo-pagos.example` y no el de tu clínica, estás cifrando con el impostor. Por eso mira siempre el nombre.

En Chrome, desde 2023, el icono a la izquierda de la dirección dejó de ser un candado y pasó a ser un símbolo neutro de ajustes, porque Google observó que la gente lo leía como «sitio confiable». En Firefox y Safari se conserva el candado. Lo importante no es el dibujo sino el mensaje: un sitio sin HTTPS aparece marcado como «no seguro».

### Práctica (en el navegador): Mira el certificado de un sitio que uses

Vas a abrir el certificado de un sitio con HTTPS y leer quién lo emitió y hasta cuándo vale. No necesitas instalar nada ni escribir ninguna clave.

1. Abre un sitio que uses seguido (por ejemplo, el de tu banco o el de tu correo web) en el navegador del computador.
2. Haz clic en el icono a la izquierda de la dirección (un candado en Firefox y Safari; en Chrome y Edge, un símbolo de ajustes) y elige la opción que dice «La conexión es segura» o «Conexión segura».
3. Abre el certificado: en Chrome y Edge, «El certificado es válido»; en Firefox, «Más información» y luego «Ver certificado»; en Safari, «Mostrar certificado».
4. Anota tres datos: **a quién se emitió** (el nombre del dominio), **quién lo firmó** (la autoridad certificadora) y **hasta cuándo vale**.
5. Para ver el otro lado, abre `http://neverssl.com`, un sitio hecho para eso, que no usa HTTPS: mira cómo lo marca tu navegador. Después abre `https://expired.badssl.com/`, un sitio de pruebas con el certificado vencido a propósito: el navegador te advierte antes de dejarte entrar. No sigas adelante con la advertencia.

**Qué observar:** el certificado dice para qué dominio vale, qué autoridad lo firmó y su fecha de vencimiento, y no dice nada sobre si la empresa es honesta. La vigencia suele ser de pocos meses. En el sitio vencido el navegador frena: justamente por eso la autenticación del sitio importa tanto como el cifrado.

## Qué ve quien comparte tu wifi y qué no ve

Piensa en un café con wifi abierto. Cualquiera conectado a esa red, o que esté cerca con una antena, puede **escuchar** el aire, igual que oyes una conversación en la mesa de al lado. En un wifi abierto, sin cifrado propio, lo que no va cifrado por HTTPS viaja a la vista.

En uno con clave compartida (la contraseña que te da el mesero), todos los que la conocen comparten la misma, así que puedes confiar poco en que los demás no vean tu tráfico. Existen estándares nuevos (WPA3, *Wi-Fi Protected Access 3*) que cifran mejor las redes, pero no puedes saber qué tiene el café.

La regla: **no confíes en el wifi, confía en HTTPS**.

Hay además un truco de **wifi falso** (*evil twin*): alguien pone un punto de acceso con el nombre del café para que te conectes a él, y ve todo lo que no esté cifrado. Por eso HTTPS comprueba la identidad del sitio y no solo cifra: aunque tu conexión pase por el equipo del atacante, no puede presentarse como el sitio verdadero sin que el navegador avise.

*Diagrama: **El mismo formulario en un wifi de café.** Arriba, por HTTP: el vecino que escucha lee el usuario y la clave tal cual. Abajo, por HTTPS: ve el nombre del sitio, la hora y el tamaño, y el contenido le llega como bytes sin sentido. En los dos casos el sitio recibe el formulario completo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-diagrama-2))

Con HTTPS, quien escucha **sí ve** estas cosas: la dirección de red (dirección **IP**, *Internet Protocol*) del servidor al que te conectas, el **nombre del sitio** (en la práctica, por el saludo de la conexión y por la consulta del **DNS**, *Domain Name System*, que hace tu teléfono para traducir el nombre en una dirección y que no siempre va cifrada), **cuándo** te conectas y **cuántos datos** viajan. **No ve** la ruta completa de la página (si entras a `portal.clinica.ejemplo.com/historia/P-0042` o a otra, eso va cifrado), ni lo que escribes en los formularios, ni lo que lees, ni las cookies. Sabe que fuiste al portal de la clínica; no sabe qué hiciste allí. Una mejora nueva, llamada *Encrypted Client Hello* («saludo de cliente cifrado»), busca esconder también el nombre del sitio, pero todavía está poco extendida.

> **Un caso real.** En octubre de 2010 el programador Eric Butler publicó una extensión gratuita para Firefox, **Firesheep**, que mostraba en una lista, con un clic, las sesiones de otras personas conectadas al mismo wifi abierto en Facebook, Twitter y otros sitios, y permitía entrar como ellas. No rompía ningún cifrado: aprovechaba que esos sitios cifraban solo el inicio de sesión y dejaban la cookie, que prueba quién eres, viajando sin cifrar. Fue una demostración tan clara que contribuyó a que los sitios grandes pasaran a usar HTTPS en toda la sesión, algo que hoy damos por hecho.

El laboratorio simula la escena. Verás qué captura el vecino con cada protocolo, y qué pasa cuando quien contesta es un impostor y no el sitio verdadero.

> **Laboratorio interactivo: El mismo formulario por HTTP y por HTTPS en un wifi de café: mira qué captura el vecino en cada caso**
>
> Elige la dirección (HTTP o HTTPS) y quién contesta (el sitio verdadero o un impostor), escribe un usuario y una clave de ejemplo y pulsa «Enviar el formulario». Con HTTP, el vecino lee todo. Con HTTPS, solo ve el nombre del sitio, la hora y el tamaño; pero el sitio recibe todo, porque HTTPS protege el camino y no el destino. Con HTTPS y un impostor, el navegador frena el envío: prueba lo que pasa si decides continuar de todos modos.
>
> Simulación: no hay red. Los bytes cifrados de HTTPS se muestran como un ejemplo que se vuelve a calcular con lo que escribes; en la realidad son indescifrables sin la llave de sesión. Prueba con HTTPS y el impostor: el navegador avisa, y tú decides si continuar.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-lab-1

## Las VPN: qué esconden, a quién y en quién confías al usarlas

Una **VPN** (*virtual private network*, «red privada virtual») es un túnel cifrado entre tu equipo y un servidor de la VPN: todo tu tráfico entra por él y sale desde ese servidor hacia el sitio. Hay varios protocolos, es decir, formas acordadas de armar ese túnel; los más conocidos son **WireGuard**, **OpenVPN** e **IPsec** (cada nombre es una receta distinta). Las VPN son de dos tipos: las de una **empresa**, que te conectan a su red interna cuando trabajas desde casa, y las **comerciales**, que se contratan para proteger la navegación personal.

> **Imagínalo así.** Estás en un café y quieres que nadie sepa a quién le escribes. Subes a un taxi de ventanas polarizadas que te lleva a una oficina de correos lejana, y desde allí mandas tus cartas. El café ve que subiste a un taxi, pero no a quién escribes. Y tú ya no confías en el café: confías en el taxista y en el correo. Cambiaste de testigo, no lo eliminaste.

Mira cada punto de vista. El **wifi del café** (o tu proveedor de internet) deja de ver a qué sitios vas: solo ve un túnel cifrado hacia el proveedor de VPN. El **proveedor de VPN** pasa a ver exactamente eso que el wifi ya no ve: tu dirección y los sitios a los que entras, aunque no su contenido si es HTTPS. Y el **sitio** ve la dirección del servidor de la VPN, no la tuya, y sigue viendo todo lo que le envías: si te registras con tu nombre, sabe quién eres.

*Diagrama: **Con y sin VPN.** Arriba, sin VPN, el wifi o el proveedor ve los nombres de los sitios a los que vas. Abajo, con VPN, un túnel cifrado va de tu equipo al proveedor de VPN a través del wifi: el wifi ve bytes sin sentido, el proveedor de VPN ve tu dirección y los sitios, y el sitio ve la dirección de la VPN. Cambia en quién confías.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-diagrama-3))

Entonces, ¿cuándo sirve? Sirve en un **wifi que no controlas** (aunque HTTPS ya cubre casi todo), para **conectarte a la red de una empresa**, o para que un sitio no vea tu dirección real ni tu país. No sirve para ser **anónimo** (el proveedor sabe quién eres, y tu cuenta de correo o tus cookies te identifican igual) ni para **proteger lo que le entregas a un sitio** (si le das tu cédula, la tiene). Y la confianza es el punto crítico: algunas VPN gratuitas se pagan con la venta de datos de navegación, y una VPN comercial que promete «no guardamos registros» es una promesa que no puedes comprobar. Elige un proveedor con una auditoría independiente pública, o no uses ninguno.

## Cifrado de extremo a extremo: por qué el servidor de mensajería no puede leer

Cuando envías un mensaje por una aplicación, casi siempre pasa por un servidor de la empresa que ofrece el servicio. Hay dos maneras de cifrarlo, y la diferencia es enorme. En el **cifrado en tránsito** (el HTTPS de las secciones anteriores), el mensaje va cifrado de tu teléfono al servidor y del servidor al teléfono del destinatario, pero **el servidor lo abre** en el medio y puede leerlo, guardarlo o entregarlo. Es como mandar una carta a una oficina de correos que la abre, la lee y la vuelve a cerrar para reenviarla.

En el **cifrado de extremo a extremo** (*end-to-end encryption*, **E2EE**), el mensaje se cifra en tu teléfono con una llave que **solo tienen los dos teléfonos**, y solo se abre en el del destinatario. El servidor transporta una caja que no puede abrir porque no tiene la llave. Es la clave pública del capítulo 3 puesta a trabajar: cada persona tiene un par de claves, y las llaves privadas **nunca salen de su teléfono**.

*Diagrama: **Dos maneras de cifrar un mensaje.** Arriba, cifrado solo en tránsito: cada tramo va cifrado, pero el servidor tiene la llave de los dos y puede leer. Abajo, cifrado de extremo a extremo: el candado va de teléfono a teléfono y el servidor ve bytes sin sentido, aunque sigue viendo quién escribe a quién y cuándo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-diagrama-4))

El protocolo más usado de E2EE es el **protocolo Signal** (*Signal Protocol*), creado por Moxie Marlinspike y Trevor Perrin, y usado por la aplicación Signal, por WhatsApp (que lo activó para todos sus usuarios en abril de 2016), por Google Messages y, desde diciembre de 2023, por Messenger de forma predeterminada. Tiene un detalle ingenioso, el **doble engranaje** (*Double Ratchet*): cada mensaje se cifra con una llave nueva derivada de la anterior, de modo que robar la llave de hoy no sirve para abrir los mensajes de ayer. Por el contrario, Telegram no activa E2EE en los chats normales, solo en los «chats secretos», y los **SMS** (*Short Message Service*, mensajes de texto) y las llamadas telefónicas comunes no están cifrados de extremo a extremo: el operador, o quien le dé una orden, pueden acceder a ellos.

Con E2EE, entonces, el servicio **no puede leer tus mensajes**, y ante una orden judicial **no puede entregar su contenido**. Lo que sí puede entregar son los **metadatos**: de eso trata la siguiente sección. Y hay un riesgo propio que el laboratorio te deja explorar: ¿cómo sabes que la llave pública que te dio el servidor para escribirle a tu contacto es de verdad la de él y no la que el servidor cambió por la suya? La respuesta es el **código de seguridad** (*safety number*): una huella de las llaves de los dos que pueden **comparar en persona o por otro canal**. Si coincide, nadie se metió en medio.

> **Laboratorio interactivo: Mensajería con y sin cifrado de extremo a extremo: mira qué guarda el servidor y qué podría entregar si se lo piden**
>
> Elige el cifrado, escribe un mensaje y pulsa «Enviar el mensaje». Después pulsa «El servicio recibe una orden judicial» y mira qué contenido y qué metadatos podría entregar. Activa «El servidor intenta meterse en medio» y mira qué pasa si nadie compara el código de seguridad, y qué cambia cuando sí lo comparan.
>
> Simulación: no hay cifrado real ni red. Los bytes sin sentido se calculan a partir de lo que escribes, solo para mostrarlos. Cambia el modo, intenta que el servidor se meta en medio y mira qué cambia al comparar el código de seguridad.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-lab-2

### Práctica (práctica): Verifica el código de seguridad de un contacto

Lo haces en la aplicación de mensajería de tu teléfono, no en el navegador. Necesitas una aplicación con E2EE y verificación de código (WhatsApp o Signal) y a un contacto de confianza que esté a tu lado o al que puedas llamar. No vas a mandar nada.

1. Abre la conversación con tu contacto. En WhatsApp, toca su nombre en la parte de arriba y entra a «Cifrado»: verás un código QR (*Quick Response*, un cuadrado de puntos que la cámara lee) y un número de 60 dígitos. En Signal, abre la conversación, toca el nombre y busca «Ver número de seguridad».
2. Pídele a tu contacto que abra la misma pantalla en su teléfono y comparen los números **por voz** (o escaneen el QR del teléfono del otro, si están juntos).
3. Anota si coinciden.

**Qué observar:** si no hay intermediarios, el código que ve cada uno es el **mismo** en los dos teléfonos, porque se calcula con las claves de los dos. Si algún día cambia sin que tu contacto haya cambiado de teléfono o reinstalado la aplicación, la aplicación te lo avisa: es la señal de que algo en las llaves cambió. La mayoría de las personas nunca verifica este código; lo importante es saber que existe y usarlo con quien más te importa o con quien tenga mayor riesgo.

## Lo que sigue a la vista: metadatos, a quién escribes y cuándo

El E2EE esconde lo que dices. No esconde **que hablaste**. Los **metadatos** (*metadata*, datos sobre los datos) de una conversación son quién le escribió a quién, a qué hora, cuántas veces, cuánto pesó el mensaje, desde qué dirección de red y con qué aparato. Son la sección del capítulo 1 en acción: no necesitas leer el contenido para saber mucho.

Un ejemplo de la clínica. Un paciente le escribe tres veces en una tarde, y cada vez a una hora distinta, a una línea de la clínica; luego llama a una clínica de otro especialista. Aunque no se lea ni un mensaje, el patrón dice que tiene un problema de salud y que busca otra opinión. Lo mismo vale para el teléfono: tu operador sabe a quién llamas y cuándo, aunque no lo que dices. Y en la red: aun con HTTPS, tu proveedor sabe que visitaste el sitio de una clínica de una especialidad concreta.

Por eso hay dos dimensiones separadas para preguntarse. **¿Se protege el contenido?** (el cifrado de extremo a extremo lo hace). **¿Se protegen los metadatos?** (casi nunca del todo: algunas aplicaciones, como Signal, guardan muy pocos, y otras guardan muchos). Cuando un servicio dice «tus mensajes son privados», conviene preguntar por las dos cosas.

## El correo electrónico y por qué casi nunca va cifrado de extremo a extremo

El correo es de los años setenta y ochenta, mucho antes de que a nadie le preocupara esto. Cuando envías un mensaje, tu programa lo entrega a tu servidor de salida, este lo reenvía por **SMTP** (*Simple Mail Transfer Protocol*, «protocolo simple de transferencia de correo») al servidor del destinatario, y allí queda guardado hasta que el destinatario lo lee.

*Diagrama: **El viaje de un correo.** Remitente, servidor de salida, servidor del destino y destinatario. Entre servidores, el correo suele viajar cifrado con TLS **si los dos lo aceptan**; pero cada servidor guarda el mensaje legible. Cifrar de punta a punta (con sistemas especiales, que se explican más abajo) exige que las dos personas tengan llaves.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/04-cifrado-en-transito.html#04-diagrama-5))

Hoy casi todo el correo entre servidores grandes se cifra con TLS en cada tramo, mediante una extensión llamada **STARTTLS** (que empieza la conexión en claro y propone cifrar) y, cuando el dominio lo exige con la política **MTA-STS** (*Mail Transfer Agent Strict Transport Security*, «seguridad de transporte estricta entre servidores de correo»), de forma obligatoria. Pero «cada tramo» no es «de punta a punta»: el servidor de la clínica, el de tu proveedor y el del destinatario **guardan una copia legible** del mensaje. Y si uno de los dos no acepta TLS, el correo viaja a la vista sin que lo notes.

Hay cifrado de extremo a extremo para el correo, con **PGP** (*Pretty Good Privacy*, de 1991) y **S/MIME** (*Secure/Multipurpose Internet Mail Extensions*, «extensiones seguras de correo»), pero exige que **las dos personas** instalen herramientas, generen llaves y se las intercambien, y que cada una conserve la suya. Casi nadie lo hace, y por eso el correo sigue siendo el canal menos privado de los que usas a diario. Una regla práctica para algo realmente sensible: **no lo mandes en el cuerpo del correo.** Cifra un archivo y manda la clave por otro canal. Es lo que hace la clínica con la nómina en el capítulo 5.

> **En la práctica.** Una clínica pequeña que ofrece un portal de pacientes con citas y resultados de laboratorio debe cuidar tres cosas de transporte. Primero, que el portal solo responda por HTTPS y que el certificado se renueve de forma automática, para que nunca venza un martes. Segundo, que los recordatorios de citas por correo y por SMS no lleven datos de salud (basta «tiene una cita el martes a las 10:30»), porque ninguno de los dos canales va cifrado de extremo a extremo. Y tercero, que quien trabaja desde un café use la red de datos del teléfono o la VPN de la empresa, no un wifi abierto.

## TLS por dentro está en Criptografía; la red por dentro, en Redes de computadoras

Este capítulo explicó **qué protege** cada herramienta. Cómo se construye por dentro el saludo de TLS 1.3 (el intercambio de llaves, los modos de cifrado, la cadena de certificados) está en el curso de [Criptografía](https://aaramirez.github.io/criptografia/temario.html). Por qué los datos cruzan tantas redes, qué es una dirección IP y cómo se traduce el nombre de un sitio a una dirección, está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html) y, para el DNS en particular, en [DNS a fondo](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html). Y qué pasa con los datos cuando llegan y se guardan, en el capítulo [5](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html).

## Lo que te llevas

**HTTPS protege el camino, no el destino:** el sitio sigue viendo todo lo que le envías. El candado del navegador asegura una conexión privada con el dominio que ves, no la honestidad del sitio. En un wifi que no controlas, quien escucha ve a qué sitio vas, pero con HTTPS no lo que haces. Una VPN cambia en quién confías, no elimina a quien mira. El cifrado de extremo a extremo impide que el servicio lea el mensaje, pero no que sepa quién escribe a quién y cuándo. Y el correo, el canal de las nóminas y las facturas, casi nunca va cifrado de punta a punta.

## Pruébate

### Pruébate

- **¿Qué tres cosas hace TLS y cuál de ellas protege contra un impostor?**
  Respuesta: Cifra (nadie lee), protege la integridad (nadie cambia nada sin que se note) y autentica al sitio. La tercera, apoyada en el certificado, es la que protege contra un impostor.
- **¿Qué dice un certificado y quién lo firma?**
  Respuesta: Dice que una clave pública pertenece a un dominio, y lo firma una autoridad certificadora en la que tu sistema ya confía.
- **Un sitio de *phishing* tiene el candado cerrado. ¿Qué te asegura y qué no?**
  Respuesta: Asegura que la conexión con ese dominio es privada y que nadie en el camino la lee. No asegura que el dominio sea el que esperabas ni que el sitio sea honesto.
- **En el wifi de un café entras por HTTPS a la página de la historia de P-0042 del portal de la clínica. ¿Qué ve quien escucha?**
  Respuesta: Ve a qué servidor te conectas (y, en la práctica, el nombre del sitio), la hora y cuántos datos viajan. No ve la ruta de la página ni el contenido.
- **¿En qué se diferencia el cifrado en tránsito del de extremo a extremo en una aplicación de mensajes?**
  Respuesta: En el cifrado en tránsito el servidor tiene la llave y puede leer el mensaje; en el de extremo a extremo solo la tienen los dos teléfonos y el servidor ve bytes sin sentido.
- **Un servicio de mensajería con E2EE recibe una orden judicial. ¿Qué puede entregar?**
  Respuesta: No el contenido de los mensajes, pero sí los metadatos que guarda: quién escribió a quién, cuándo y desde qué dirección de red.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el DNS sobre HTTPS (DoH) y qué le esconde a quien comparte tu wifi o a tu proveedor de internet?
   Pista: busca «DNS over HTTPS explicado».
2. ¿Qué es la fijación de certificados (*certificate pinning*) y por qué la usan las aplicaciones de algunos bancos?
   Pista: busca «certificate pinning aplicaciones móviles».
3. ¿Qué es HSTS y por qué evita que alguien te «degrade» de HTTPS a HTTP?
   Pista: busca «HTTP Strict Transport Security».
4. ¿Qué es la transparencia de certificados (*Certificate Transparency*) y cómo ayuda a detectar certificados falsos?
   Pista: busca «certificate transparency logs crt.sh».
5. ¿Qué diferencia hay entre WPA2 y WPA3 para quien comparte un wifi con clave?
   Pista: busca «WPA3 SAE forward secrecy».

## Para saber más

### Para saber más

- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) · la especificación completa del protocolo, en inglés
- [Let's Encrypt: cómo funciona](https://letsencrypt.org/how-it-works/) · cómo una autoridad gratuita emite certificados de forma automática, en inglés
- [Documentación del protocolo Signal](https://signal.org/docs/) · las especificaciones de X3DH y del doble engranaje, en inglés
- [EFF: Surveillance Self-Defense](https://ssd.eff.org/) · guías prácticas sobre mensajería cifrada, VPN y wifi público, en inglés
- [badssl.com](https://badssl.com/) · sitios de prueba con certificados vencidos, falsos o correctos, para ver cómo reacciona tu navegador, en inglés
