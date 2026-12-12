---
titulo: "Qué son los datos personales"
curso: "Protección de datos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué son los datos personales

*Empezamos por la pregunta que sostiene todo el curso: ¿qué es un dato personal? No es solo tu nombre. Es tu placa, tu dirección IP, tu voz y cualquier cosa que, sola o junta con otras, permita saber de quién se trata. En este capítulo distingues los datos comunes de los sensibles y de los metadatos, descubres cómo tres datos inofensivos bastan para señalar a una persona entre un millón, separas de una vez la seguridad de la privacidad y haces el inventario de lo que guarda una clínica de ejemplo, que nos acompañará hasta el último capítulo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un dato personal es cualquier cosa que apunta a alguien: nombre, cédula, placa, IP, voz

Piensa en una agenda de contactos. Cada línea dice algo distinto: un nombre, un teléfono, una dirección. Pero todas las líneas tienen algo en común: **apuntan a una persona concreta**. Si alguien encuentra la agenda, puede llamar, escribir o aparecer en una puerta. Eso es, en esencia, un dato personal.

Las leyes de protección de datos lo dicen con más palabras. El **Reglamento General de Protección de Datos** de la Unión Europea (RGPD, *General Data Protection Regulation*, GDPR), en su artículo 4, define **dato personal** (*personal data*) como toda información sobre una persona física **identificada o identificable**. Y llama identificable a quien se puede reconocer, directa o indirectamente, a partir de un nombre, un número de identificación, datos de localización, un identificador en línea o uno o varios elementos propios de su identidad física, fisiológica, genética, psíquica, económica, cultural o social.

> **Imagínalo así.** Imagina que encuentras en la calle un papel con la frase «la señora del tercer piso que riega las plantas a las seis». No dice ningún nombre, pero en su edificio todos sabrían de quién habla. Un dato no necesita **nombrar** a alguien para ser personal: le basta con **señalarlo** para quien sepa mirar.

Fíjate en la palabra «identificable». Un dato es personal no solo cuando dice «quién eres» de forma directa, sino cuando, con medios razonables, alguien podría llegar hasta ti. Por eso la lista de ejemplos es más larga de lo que se piensa:

- **Identificadores directos:** tu nombre, tu cédula o documento de identidad, tu número de pasaporte, tu huella dactilar.
- **Identificadores indirectos:** tu placa de auto, tu número de teléfono, tu correo, tu dirección, tu número de póliza de seguro, una foto de tu cara, tu voz grabada.
- **Identificadores de tus aparatos y de tu actividad:** la **dirección IP** (*IP address*, el número que identifica una conexión a internet), el identificador publicitario de tu teléfono, el código que una **cookie** (*cookie*, un pequeño archivo que un sitio guarda en tu navegador) le pone a tu visita.

*Diagrama: **Todo lo que apunta a una persona.** En el centro, una persona. Alrededor, tres anillos de datos que llevan hasta ella: los directos (nombre, cédula, huella dactilar), los indirectos (placa, teléfono, correo, dirección, foto, voz) y los de aparatos y actividad (dirección IP, identificador publicitario, cookie). Entre más cerca del centro, menos esfuerzo cuesta llegar a la persona. Los tres anillos cuentan como datos personales.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-1))

Un caso que sorprende es el de la dirección IP. Tu proveedor de internet sabe a qué cliente le asignó cada dirección en cada momento, aunque el sitio que visitas no lo sepa. En 2016, el Tribunal de Justicia de la Unión Europea resolvió en el caso Breyer (C-582/14) que una dirección IP dinámica (la que cambia cada vez que te conectas) **puede ser un dato personal** para quien opera un sitio, cuando existe un medio legal para pedirle al proveedor quién estaba detrás de ella. No toda IP es personal en toda circunstancia, pero la regla práctica es tratarla como si lo fuera.

La otra cara de la definición también importa. Un dato deja de ser personal cuando ya no hay forma razonable de llegar a nadie: por ejemplo, «en la clínica se atendieron 900 consultas este mes». Un conteo así no apunta a nadie. Cuándo un dato **de verdad** deja de ser personal es una pregunta difícil, y el [capítulo 13](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) está dedicado a ella.

### Práctica (en el navegador): Busca tu nombre entre comillas y anota qué aparece

Vas a ver con tus propios ojos cuántos datos tuyos están al alcance de cualquiera. No necesitas cuenta en ningún sitio y no cambia nada de lo que tienes. Hazlo con tu nombre completo, no con el de otra persona.

1. Abre una ventana normal de tu navegador y entra a un buscador (Google, Bing, DuckDuckGo).
2. Escribe tu nombre y apellido entre comillas, por ejemplo `"Nombre Apellido"`. Las comillas piden que aparezcan las dos palabras juntas y en ese orden.
3. Recorre los resultados de las dos primeras páginas. En una hoja o en las notas del teléfono, anota por cada resultado: el sitio, qué dato tuyo muestra (foto, empleo, dirección, teléfono, edad, parientes, fotos de eventos) y quién lo publicó (tú, tu empresa, un tercero, una base pública).
4. Repite con el nombre entre comillas y la ciudad donde vives, y después con tu número de teléfono entre comillas.
5. Tacha los resultados que son de otra persona con tu mismo nombre. Cuenta los que quedan.

**Qué observar:** cuántos datos tuyos están al alcance de cualquiera y quién los publicó. Fíjate en dos cosas: los que publicaste tú mismo (una red social abierta, un perfil profesional) y los que publicaron otros sin que lo supieras (una lista de resultados deportivos, un directorio, un boletín oficial). Si aparece algo que no debería estar, en el [capítulo 10](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) verás cómo pedir que lo quiten. Si te llama la atención lo poco que aparece, no te confíes: lo que no sale en un buscador puede estar en bases que ningún buscador recorre.

## Datos sensibles: salud, biometría, origen, religión, orientación y por qué tienen más protección

No todos los datos pesan igual. Si alguien se entera de que te llamas igual que tu abuela, no pasa nada. Si se entera de que tomas un medicamento para el corazón, de tu religión o de tu orientación sexual, puede pasar mucho: una negativa de empleo, un seguro más caro, una burla, algo peor. Las leyes llaman a estos datos **datos sensibles** (*sensitive data* o, en el RGPD, *special categories of personal data*, categorías especiales de datos personales).

El artículo 9 del RGPD los enumera: el origen étnico o racial, las opiniones políticas, las convicciones religiosas o filosóficas, la afiliación sindical, los datos genéticos, los **datos biométricos** (*biometric data*) usados para identificar a una persona de forma única, los datos de salud y los datos sobre la vida sexual o la orientación sexual. La regla general es **prohibir** su tratamiento, salvo excepciones concretas: tu consentimiento explícito, una atención médica, una obligación legal. Cada país tiene su propia lista; muchas leyes de la región agregan, por ejemplo, los datos de menores o los antecedentes penales. Lo verás en el [capítulo 11](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html).

¿Por qué tienen más protección? Por tres razones que conviene tener claras:

1. **El daño es mayor y a veces no se repara.** Una discriminación por salud o por religión no se deshace con un correo de disculpa.
2. **No se pueden cambiar.** Si se filtra tu contraseña, la cambias. Si se filtra tu huella dactilar, tu perfil genético o tu diagnóstico, no puedes «cambiarlos».
3. **Se infieren de datos que parecen comunes.** Una lista de compras con pruebas de embarazo, un historial de búsquedas sobre un tratamiento o los horarios de visita a una clínica revelan salud sin que nadie haya escrito la palabra «diagnóstico».

*Diagrama: **Tres cajones para clasificar un dato.** A la izquierda, los **comunes** (nombre, cédula, teléfono, correo, dirección), que identifican pero no revelan nada íntimo. En el centro, los **sensibles** (salud, biometría, origen, religión, política, sindicato, orientación), que protegen la intimidad y piden las reglas más estrictas. A la derecha, los **metadatos** (hora, lugar, quién con quién, cuánto duró), que describen cómo se usó algo y no su contenido, y que pueden revelar tanto como los sensibles. Cada cajón lleva su protección mínima.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-2))

Fíjate en una trampa del lenguaje: una **foto** de tu cara es un dato personal, pero solo es un dato biométrico cuando se procesa con un método técnico que permite identificarte de forma única, como el desbloqueo facial o el reconocimiento en una cámara. La misma foto, usada para ilustrar un perfil, no entra en esa categoría. Lo que cambia es **para qué se usa**, no la imagen.

## Metadatos: lo que dice un mensaje sin leerlo

Imagina que no puedes abrir las cartas de una persona, pero ves el sobre: quién las envía, a quién, el sello postal con la fecha y la ciudad, y cuántas hay cada semana. Sin leer una palabra, sabrías mucho: que dos personas se escriben cada semana, que una carta llegó de un hospital, que otra de un abogado. Los **metadatos** (*metadata*) son eso: los datos que **describen** un mensaje, una llamada o un archivo, no su contenido.

> **Imagínalo así.** El sobre de una carta es el metadato; la carta es el contenido. Una carta cerrada protege el contenido, pero el sobre sigue contando quién escribe a quién, desde dónde y cuándo. Por eso proteger el contenido (cifrarlo, lo verás en el [capítulo 3](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html)) **no basta**: hay que pensar también en el sobre.

En el mundo digital el sobre contiene mucho más que en el papel:

- En una llamada: quién llama a quién, a qué hora, cuántos minutos y desde qué antena.
- En un correo: remitente, destinatarios, asunto, hora y tamaño.
- En una foto de teléfono: la fecha, el modelo del aparato y, si no lo desactivaste, la **ubicación** donde la tomaste.
- En una visita a un sitio: tu dirección IP, tu navegador, la página de la que vienes y cuánto tiempo te quedas.

*Diagrama: **Lo que dice un mensaje sin leerlo.** Un mensaje se separa en dos partes. A la izquierda, el contenido (el texto «Nos vemos en la consulta»), protegido por un candado. A la derecha, el sobre: quién lo envía, a quién, la hora, el lugar, el tamaño, la frecuencia. Con solo el sobre, un tercero puede reconstruir una relación, un hábito o hasta una condición de salud, aunque nunca vea el texto.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-3))

¿Es exagerado? Un estudio de 2013 (de Montjoye y colaboradores, publicado en *Scientific Reports*) analizó 15 meses de datos de movilidad de unos 1,5 millones de personas, anotados solo con la antena de telefonía y la hora. Bastaron **cuatro puntos** de lugar y hora, tomados al azar, para identificar de forma única al 95 % de las personas. Nadie leyó un mensaje ni escuchó una llamada: solo el sobre. Es el primero de varios ejemplos de este capítulo donde los datos «anónimos» no lo son tanto.

Por eso, en las leyes, los metadatos **también son datos personales** cuando se pueden vincular con una persona, y en un lugar como una clínica el sobre puede ser tan delicado como el contenido: saber que alguien tiene cita todos los martes a las 10:30 y que el servicio es un control ya cuenta algo, aunque nadie vea la historia clínica.

## Juntar es identificar: fecha de nacimiento, código postal y sexo

Aquí está la idea más importante del capítulo, y la que más cuesta creer: **datos que por separado no identifican a nadie, juntos sí**.

Piensa en un juego de «adivina quién». Empiezas con 1.200.000 personas, la población de la ciudad de la clínica. Dices «es mujer» y quedan 600.000. «Nació en 1988»: quedan unos 7.500. «Vive en un barrio de 48.000 habitantes»: unos 300. «Es enfermera»: unas 3. «Tiene un auto»: queda una. Ninguna de esas pistas, sola, identifica a nadie. Las cinco juntas, sí.

*Diagrama: **Cómo se encoge el grupo.** Cinco filtros sucesivos sobre una ciudad de 1.200.000 habitantes (las proporciones son inventadas y redondeadas): mujer (la mitad: 600.000), nacida en 1988 (1 de cada 80: 7.500), de un barrio de 48.000 habitantes (1 de cada 25: 300), enfermera (1 de cada 100: 3) y con auto (1 de cada 3: 1). Cada barra es más corta que la anterior, en escala logarítmica para que quepan todas. Cuando el grupo llega a 1, el dato dejó de ser un dato suelto y pasó a ser una persona.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-4))

Esto no es un truco de salón. La investigadora Latanya Sweeney estimó en el año 2000, con los datos del censo de Estados Unidos de 1990, que el **87 %** de la población de ese país era única según solo tres datos: fecha de nacimiento completa, código postal de cinco dígitos y sexo (*Simple Demographics Often Identify People Uniquely*, Carnegie Mellon, 2000). Cifras posteriores con el censo del 2000 la bajaron a cerca del 63 % (Golle, 2006), que sigue siendo asombroso. Con una cifra o con la otra, la lección es la misma: **tres datos inofensivos casi bastan**.

Lo que no cambia con el porcentaje es el método: **cruzar**. Quien tiene una tabla «sin nombres» (por ejemplo, de pacientes con edad, código postal y diagnóstico) y otra tabla con nombres (un padrón, una lista de socios de un club), cruza por los datos que comparten y recupera el nombre. Este ataque se llama **reidentificación** (*re-identification*), y el [capítulo 13](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) lo repite con casos famosos y te enseña a defenderte.

Pruébalo tú mismo:

> **Laboratorio interactivo: ¿Quién es?: agrega datos sueltos (ciudad, edad, profesión, auto) y mira cómo se reduce el grupo de personas posibles hasta quedar una**
>
> Parte de los 1.200.000 habitantes de la ciudad de la clínica y elige, en cada lista, un dato de una persona. Las proporciones son inventadas y redondeadas: sexo mujer, la mitad (1/2); nacida en 1988, 1 de cada 80 (1/80); vive en un barrio de 48.000 habitantes, 1 de cada 25 (1/25); enfermera, 1 de cada 100 (1/100); tiene auto, 1 de cada 3 (1/3). Con esos datos por defecto el grupo baja de 1.200.000 a 600.000, 7.500, 300, 3 y finalmente 1. Quita datos, cámbialos por otros más amplios (la década en vez del año, la zona en vez del barrio) y mira cuántos datos hacen falta para llegar a una sola persona.
>
> Población de partida: 1.200.000 habitantes. Las proporciones son inventadas y redondeadas, y se suponen independientes entre sí. Cambia o quita datos: la persona que buscas siempre está en el grupo, así que nunca baja de 1.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-lab-1

## Seguridad y privacidad: dos palabras que no significan lo mismo

En el trabajo y en las noticias se mezclan dos palabras que miden cosas distintas.

- **Seguridad** (*security*): evitar que alguien **no autorizado** acceda a los datos, los cambie o los destruya. Es la cerradura, el cifrado, la contraseña, la copia de respaldo.
- **Privacidad** (*privacy*): decidir **qué datos se recogen, para qué y con quién se comparten**, y respetar lo que cada persona espera. Es la regla sobre lo que la organización **puede hacer** con los datos, incluso con acceso totalmente legítimo.

> **Imagínalo así.** Piensa en un hotel. La **seguridad** es la cerradura de tu habitación y la caja fuerte: impide que entre un desconocido. La **privacidad** es la política del hotel sobre lo que **él mismo** sabe de ti: si guarda a qué hora sales, si vende la lista de huéspedes a una agencia de publicidad, si le cuenta a un tercero con quién viniste. Puedes tener la mejor cerradura del mundo y un hotel que vende tu itinerario.

La diferencia se ve mejor combinándolas:

*Diagrama: **Seguridad y privacidad, en cuatro cuadrantes.** Arriba a la izquierda, seguro y privado: la clínica cifra sus datos y solo recoge lo que necesita. Arriba a la derecha, seguro pero no privado: la clínica protege muy bien la base, pero la vende a una empresa de publicidad. Abajo a la izquierda, privado pero inseguro: la clínica recoge solo lo necesario, pero guarda las historias en una carpeta sin clave. Abajo a la derecha, ni seguro ni privado. Los dos ejes son independientes: arreglar uno no arregla el otro.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-5))

Esta distinción explica por qué el curso tiene dos mitades. Las partes 2 y 3 (cifrado, contraseñas, engaños) son sobre todo **seguridad**: cómo evitar que un tercero entre. Las partes 4 y 5 (principios, derechos, leyes, diseño) son sobre todo **privacidad**: qué le está permitido hacer a quien **sí** tiene los datos. Ninguna reemplaza a la otra. Si te interesa cómo piensa un atacante, está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/02-modelo-de-amenazas.html); la discusión ética de la privacidad como valor está en [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/temario.html).

## La clínica de ejemplo: qué datos guarda, de quién y para qué

Para ver todo esto en acción, el curso sigue durante 14 capítulos a **Clínica Ejemplo**, un centro de salud ficticio. Tiene tres consultorios, atiende de lunes a viernes de 08:00 a 17:00 (con almuerzo de 12:00 a 13:00) y ofrece consulta general, controles y vacunación. Su sitio es `www.clinica.ejemplo.com` y tiene un portal para pacientes en `portal.clinica.ejemplo.com`. No tiene país: cuando una ley se aplique, diremos «si la clínica estuviera en la Unión Europea…» o «en Colombia…».

Su administrador es **Joaquín Ferrer**, que firma en nombre de la clínica y envía cada mes la nómina al estudio contable externo. El resto del equipo va por su papel: las dos recepcionistas, los tres médicos (uno por consultorio), la enfermera, la contadora, y dos personas externas, el técnico de sistemas (por horas) y, más adelante, el delegado de protección de datos. En total son **14 empleados en nómina**.

Con **3.200 pacientes activos** y unas **900 citas al mes**, la clínica guarda cuatro familias de datos:

| Familia | Qué guarda | De quién |
|---|---|---|
| Comunes | nombre, cédula, fecha de nacimiento, teléfono, correo, dirección, aseguradora y número de póliza, datos de facturación | pacientes |
| Sensibles | diagnósticos, alergias, medicamentos, resultados de laboratorio, carné de vacunación, firma escaneada del consentimiento | pacientes |
| Metadatos | la hora de cada cita, quién abrió cada historia clínica y cuándo (el registro de accesos), la IP del portal, los recordatorios por mensaje de texto (SMS, *Short Message Service*) y a qué hora se leyeron | pacientes |
| De empleados | la nómina: sueldo, cuenta bancaria y cédula | los 14 empleados |

Cada paciente tiene un identificador del tipo `P-0042`. A lo largo del curso seguimos a `P-0042`, sin nombre, para recordarte que detrás de cada código hay una persona. Fíjate cómo cada familia tiene un **para qué**: los comunes sirven para identificar al paciente y facturar, los sensibles para atenderlo, los metadatos para operar y auditar (el registro de accesos existe para que se pueda saber quién abrió una historia), y los de empleados para pagarles. Un dato sin un «para qué» claro es un dato que la clínica no debería guardar; esa idea crece en los capítulos [9](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) y [12](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html).

*Diagrama: **El mapa de datos de la clínica.** Arriba, los pacientes y los empleados, que entregan sus datos. A la izquierda, la clínica con sus cuatro familias de datos (comunes, sensibles, metadatos y de empleados). A la derecha, los terceros que reciben una parte: la aseguradora (póliza y facturación), el estudio contable externo (la nómina), Nube Ejemplo (la agenda y la facturación, con su centro de datos en otro país) y el proveedor de mensajes de texto (el teléfono y la hora de la cita). Cada flecha es un lugar donde el dato sale de la clínica y donde hay que preguntarse «¿es necesario, y quién lo cuida?».* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-diagrama-6))

La clínica no está sola con sus datos: algunos viajan a otros. La agenda y la facturación viven en **Nube Ejemplo**, un proveedor de nube ficticio con un centro de datos en otro país. La nómina viaja al estudio contable. Los recordatorios de cita pasan por un proveedor de mensajes de texto. Cada salida es un punto donde algo puede fallar, y cada capítulo siguiente arma una defensa para uno de esos puntos.

Ahora arma tú el inventario:

> **Laboratorio interactivo: Inventario de la clínica: arrastra cada dato a su casilla (común, sensible, metadato) y mira qué protección pide cada uno**
>
> Veinte datos que guarda la clínica esperan en una lista. Arrastra cada uno a su casilla (común, sensible o metadato) o, en celular o con teclado, toca el dato y después toca la casilla. Si te equivocas, el dato vuelve a la lista con una explicación. Al lado de cada casilla verás la protección que pide ese tipo de dato, y al final, cuántos acertaste. Fíjate en los casos difíciles: la hora de una cita, el registro de accesos y la firma escaneada.
>
> Los datos son los de la clínica de ejemplo: tres familias de pacientes y la nómina de los empleados. Si te equivocas, el dato vuelve a la lista con la explicación. Se vale usar solo el teclado: Tab para llegar a un dato, Enter para tomarlo, Tab hasta la casilla y Enter para soltarlo.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html#01-lab-2

## Lo que te llevas

Un dato es personal si, **solo o junto con otros**, permite saber de quién se trata: no hace falta el nombre, basta una placa, una IP, una voz o la combinación de tres datos que parecían inofensivos. Los datos **sensibles** (salud, biometría, origen, religión, orientación) piden más protección porque su daño es mayor y no se pueden cambiar. Los **metadatos** son el sobre de la carta y también delatan. **Seguridad** es impedir que entre quien no debe; **privacidad** es limitar lo que puede hacer quien sí tiene los datos. Y en la clínica de ejemplo ya ves los dos lados: lo que guarda, de quién y para qué.

## Pruébate

### Pruébate

- **¿Un dato que no contiene ningún nombre puede ser personal?**
  Respuesta: Sí. Es personal si permite saber de quién se trata, solo o junto con otros datos: una placa, una dirección IP, una voz o la combinación de fecha de nacimiento, código postal y sexo.
- **¿Por qué los datos de salud tienen más protección que el nombre de una persona?**
  Respuesta: Porque su mal uso causa más daño (discriminación, exclusión), no se pueden cambiar como una contraseña, y suelen deducirse también de datos que parecen comunes.
- **Alguien puede cifrar el contenido de tus mensajes y aun así saber con quién hablas y a qué hora. ¿Qué parte quedó a la vista?**
  Respuesta: Los metadatos: quién escribe a quién, cuándo, desde dónde, con qué frecuencia. Cifrar el contenido no oculta el sobre.
- **En una ciudad de 1.200.000 habitantes, ¿por qué «mujer nacida en 1988 que vive en tal barrio» ya señala a muy pocas personas?**
  Respuesta: Porque cada dato recorta el grupo y los recortes se multiplican: 1/2, 1/80 y 1/25 dejan unas 300 personas. Con dos o tres datos más queda una.
- **La clínica cifra toda su base de datos y, aun así, la vende a una empresa de publicidad. ¿Es seguro? ¿Es privado?**
  Respuesta: Es seguro (nadie ajeno entra) pero no es privado: lo que la organización decide hacer con los datos, aun con acceso legítimo, es una cuestión de privacidad.
- **¿Por qué la hora de una cita de la clínica es un metadato y por qué importa?**
  Respuesta: Porque describe cómo se usó el servicio, no su contenido. Importa porque puede revelar salud (qué consultorio, cuántas veces, a qué hora) sin que nadie abra la historia clínica.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué factores manda tener en cuenta el considerando 26 del RGPD para saber si existen «medios razonables» de identificar a alguien, y cómo cambian con la tecnología?
   Pista: busca «RGPD considerando 26 medios razonables costes tiempo tecnología».
2. ¿Cómo funciona el reconocimiento facial del desbloqueo de un teléfono y por qué el dato de tu cara se guarda de otra forma que una foto?
   Pista: busca «Face ID plantilla biométrica Secure Enclave».
3. ¿Qué información guarda una foto de teléfono en sus metadatos (el formato EXIF, *Exchangeable Image File Format*) y cómo se quita antes de publicarla?
   Pista: busca «metadatos EXIF foto ubicación quitar».
4. ¿Qué es una base de datos pública de proveedores de salud o un padrón electoral en tu país y qué datos personales publica?
   Pista: busca el nombre de la autoridad electoral o de salud de tu país y «consulta pública».
5. ¿Qué decía la ley de tu país antes de la actual sobre «datos personales» y cuándo cambió?
   Pista: busca «ley de protección de datos personales» y el nombre de tu país.

## Para saber más

### Para saber más

- [Reglamento 2016/679 de la Unión Europea (RGPD), texto oficial, publicado en el Diario Oficial de la Unión Europea](https://www.boe.es/doue/2016/119/L00001-00088.pdf) · los artículos 4 (definiciones) y 9 (categorías especiales) de este capítulo, en español
- [Sweeney: «Simple Demographics Often Identify People Uniquely» (2000)](https://dataprivacylab.org/projects/identifiability/paper1.pdf) · el artículo del 87 %, en inglés
- [Golle: «Revisiting the Uniqueness of Simple Demographics in the US Population» (2006)](https://crypto.stanford.edu/~pgolle/papers/census.html) · la repetición con el censo del 2000, en inglés
- [de Montjoye y otros: «Unique in the Crowd» (2013)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3607247) · los cuatro puntos de un teléfono, en inglés
