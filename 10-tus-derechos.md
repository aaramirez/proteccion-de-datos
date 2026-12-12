---
titulo: "Tus derechos sobre tus datos"
curso: "Protección de datos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tus derechos sobre tus datos

*Una ley que dice qué puede hacer una empresa con tus datos sirve de poco si tú no puedes exigirle nada. Este capítulo recorre lo que sí puedes pedir: saber qué tienen de ti, corregirlo, pedir que lo borren, llevártelo a otro servicio, oponerte y no quedar a merced de un algoritmo. Te enseña a redactar la solicitud, qué plazos tiene quien la recibe, qué hacer si no responden y, del otro lado, cómo responde la clínica sin entregar datos a quien no es. Es una explicación general y no es asesoría legal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Los derechos ARCO: acceso, rectificación, cancelación y oposición

Piensa en una libreta que una tienda lleva sobre ti. Si la ley no te da ningún derecho, la libreta es de la tienda y nunca sabrás qué dice. Las leyes de protección de datos hacen lo contrario: la libreta habla de ti, así que **tienes derecho a leerla, corregirla y, en ciertos casos, a quemarla**.

En español se conocen como los derechos **ARCO**, por sus iniciales: **A**cceso, **R**ectificación, **C**ancelación y **O**posición. El nombre nació en España y se volvió el habitual en México y en buena parte de América Latina. El RGPD (*General Data Protection Regulation*, GDPR) los llama de forma un poco distinta y suma otros, y la tabla los junta. El artículo citado es del RGPD, salvo que se diga otra cosa.

| Derecho | Qué pides | Ejemplo con la clínica |
|---|---|---|
| **Acceso** (*access*), art. 15 | Saber si tratan tus datos y recibir una copia, con para qué, a quién se los dieron y cuánto tiempo los guardan | Un paciente pide todo lo que la clínica guarda de él |
| **Rectificación** (*rectification*), art. 16 | Corregir datos inexactos o completar los incompletos | El teléfono y la póliza están desactualizados |
| **Supresión** o **cancelación** (*erasure*), art. 17 | Que los borren, en ciertos casos | Un paciente que se retira pide borrar sus datos |
| **Oposición** (*objection*), art. 21 | Decir no a ciertos usos; siempre, si es publicidad directa | «No quiero más promociones» |
| **Limitación** (*restriction*), art. 18 | Congelar el uso mientras se aclara una duda | Disputas sobre si un dato es correcto |
| **Portabilidad** (*portability*), art. 20 | Recibir tus datos en un formato que lea un programa | Llevarte tu historial de vacunas a otra clínica |
| **No decisiones solo automáticas**, art. 22 | Que una persona revise lo que decidió un algoritmo | Un crédito negado sin que nadie lo mirara |

*Diagrama: **Mapa de los derechos del titular.** En azul, los cuatro ARCO: acceso, rectificación, cancelación (supresión) y oposición. En gris, los que se suman: limitación, portabilidad, no ser objeto de decisiones solo automáticas y retirar el consentimiento cuando quieras (art. 7.3). Cada tarjeta lleva el artículo del RGPD.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-diagrama-2))

Dos cosas que conviene saber desde el principio. Primero, **los derechos no son absolutos**. Se pueden negar cuando una ley manda guardar el dato, cuando la persona no se identifica, o cuando entregarlo dañaría los derechos de otra persona. Segundo, **el uso de los derechos no cuesta**: la información y las respuestas son gratuitas (art. 12.5), salvo solicitudes manifiestamente infundadas o excesivas, y la ley mexicana solo permite cobrar los costos de copiar o enviar (art. 34).

Las leyes de la región usan los mismos nombres. La ley mexicana de 2025 los enumera en sus artículos 22 a 26; la chilena de 2024 (Ley 21.719) reconoce acceso, rectificación, supresión, oposición, portabilidad y **bloqueo** (art. 4); la brasileña (LGPD) los lista en su artículo 18. El capítulo 11 los compara.

## El derecho al olvido: el caso de Google en España (2014)

Un ciudadano español buscó su nombre en Google y encontró dos anuncios de 1998 de un periódico que hablaban de una subasta de un inmueble suyo por deudas con la seguridad social. La deuda estaba pagada hacía años, pero el anuncio seguía apareciendo. Pidió a la autoridad de protección de datos española que ordenara al periódico quitarlo y a Google dejar de mostrarlo. El asunto llegó al Tribunal de Justicia de la Unión Europea (TJUE).

El **13 de mayo de 2014**, en la sentencia **Google Spain** (asunto C-131/12), el Tribunal decidió tres cosas que cambiaron todo:

- Un **buscador** (*search engine*) trata datos personales cuando indexa páginas, y por eso es **responsable** de ese tratamiento, aunque la información la haya publicado otro.
- Una persona puede pedirle al buscador que **deje de enlazar** resultados sobre ella cuando la información sea inadecuada, ya no sea pertinente o sea excesiva con el paso del tiempo.
- Hay que **ponderar** el derecho a la privacidad contra el interés del público en esa información. Si la persona tiene un papel público, o la información sigue siendo de interés general, el enlace puede quedarse.

Fíjate en lo que **no** dijo: el periódico no tuvo que borrar nada, y la página siguió existiendo. Se **desindexó** el resultado, es decir, dejó de aparecer al buscar el nombre de la persona. Desde entonces se habla del **derecho al olvido** (*right to be forgotten*), que el RGPD recogió en su artículo 17 como derecho de **supresión**. En 2019, en el asunto Google contra CNIL (C-507/17), el TJUE añadió que el buscador no está obligado a quitar el resultado en todo el mundo, solo en las versiones de la Unión Europea.

**Cómo se ve en la práctica.** Los buscadores grandes ofrecen formularios para pedir la retirada de un resultado por privacidad. Si te lo niegan, puedes reclamar ante la autoridad de tu país. No sirve para borrar tu pasado a voluntad: se decide caso por caso.

## Portabilidad: llevarte tus datos a otro servicio

El derecho a la **portabilidad** (*data portability*, art. 20) es el más práctico del RGPD. Te permite recibir los datos que **tú diste** a un servicio, en un formato **estructurado, de uso común y de lectura mecánica**, y transmitirlos a otro, o pedir que el servicio los envíe directamente cuando sea técnicamente posible.

Tiene límites. Solo vale cuando el tratamiento se basa en tu **consentimiento** o en un **contrato** (los dos primeros casos del capítulo 9) y se hace por **medios automatizados**. No cubre lo que la organización dedujo de ti ni lo que una ley manda guardar. Si la clínica te presta atención, la portabilidad te sirve para llevar tu carné de vacunación a otra clínica.

Los **formatos de lectura mecánica** son archivos que un programa puede leer sin que una persona los transcriba, como CSV (tabla), JSON (datos con campos) o PDF/A con texto. Un PDF escaneado de un papel no cuenta. En la práctica, los grandes servicios construyeron herramientas propias: **Google Takeout** exporta datos de los productos de Google, y «Descarga tu información» hace lo mismo en las redes de Meta. Algunas empresas, junto a la **Data Transfer Initiative** (antes Data Transfer Project), han construido conexiones para mover los datos directamente de un servicio a otro, sin pasar por tu computador.

No todas las leyes la tienen. El RGPD, la LGPD de Brasil y la ley de Chile la reconocen; la ley mexicana de 2025 no la menciona entre los derechos ARCO.

### Práctica (en el navegador): Pide la copia de tus datos a un servicio que uses y mira qué guarda de ti

Hazlo con un servicio que ya uses y de cuya cuenta seas dueño. Vas a pedir una copia de **tus** datos, no de los de nadie más. La exportación puede tardar minutos u horas, y el archivo es grande: guárdalo en un lugar privado y bórralo cuando termines.

1. **Google:** entra a takeout.google.com con tu cuenta. Elige solo uno o dos productos (por ejemplo «Historial de ubicaciones» o «Chrome») en vez de todo y pulsa «Siguiente paso».
2. **Meta (Facebook o Instagram):** en la configuración de tu cuenta busca «Descargar tu información» (está dentro de los ajustes de la cuenta o del «Centro de cuentas»). Elige un rango corto de fechas y el formato HTML o JSON.
3. **Otra red social o tienda:** busca en su ayuda «descargar mis datos», «exportar mis datos» o «solicitud de acceso».
4. Cuando llegue el aviso, descarga el archivo y ábrelo: los formatos suelen ser carpetas con archivos HTML (para leer) o JSON (para programas).

**Qué observar:** qué categorías de datos guarda de ti que no esperabas (búsquedas antiguas, ubicaciones, anuncios que viste, las personas con las que hablaste), desde cuándo y en qué formato. Si te los entregan en una carpeta de archivos legibles, cumplen con la forma de la portabilidad; si no puedes abrir nada, anota que sería una queja.

## Decisiones automatizadas: el crédito negado por un algoritmo

Imagina que pides un préstamo en línea y la respuesta llega en tres segundos: «Rechazado». Nadie te preguntó nada, y el empleado del banco dice que «el sistema lo decidió». El RGPD (art. 22) da una respuesta: tienes derecho a **no ser objeto de una decisión basada únicamente en un tratamiento automatizado**, incluida la elaboración de **perfiles** (*profiling*), que te afecte jurídicamente o de modo parecido de forma significativa.

Hay excepciones: si la decisión es necesaria para un contrato, si una ley la autoriza o si diste tu consentimiento explícito. Pero incluso entonces la organización debe dar, como mínimo, el derecho a **obtener la intervención de una persona**, a **expresar tu punto de vista** y a **impugnar** la decisión (art. 22.3). Y el derecho de acceso incluye recibir «información significativa sobre la lógica aplicada» en esas decisiones (art. 15.1.h).

El Tribunal de Justicia de la Unión Europea aplicó esto al crédito en la sentencia **SCHUFA** (asunto C-634/21, del 7 de diciembre de 2023): una **puntuación crediticia** (*credit score*) calculada automáticamente se considera ella misma una decisión cuando el banco que la recibe se apoya decisivamente en ella para negar el crédito. Es decir, no basta con que «un empleado firme» si en la práctica sigue lo que dice el puntaje.

Otras leyes hacen algo parecido: la ley mexicana de 2025 permite oponerse a decisiones basadas en tratamiento automatizado que produzcan efectos jurídicos no deseados (art. 26, fracción II); la chilena tiene un artículo propio (el 8 bis); la brasileña da derecho a pedir la **revisión** de decisiones tomadas solo por tratamiento automatizado (art. 20).

En la clínica el ejemplo es el de la aseguradora: si un sistema deniega automáticamente la cobertura de un tratamiento, el paciente puede pedir que una persona lo revise y que le expliquen en qué se basó.

## Cómo se ejerce un derecho: a quién se escribe, qué se pide y qué plazos hay

Ejercer un derecho es más sencillo de lo que parece, y no necesita un abogado.

1. **A quién:** al **responsable**, no al encargado. En el aviso de privacidad (capítulo 9) debe aparecer un correo, un formulario o el contacto del delegado de protección de datos. Si no lo encuentras, escribe al servicio de atención.
2. **Qué dices:** quién eres, qué derecho ejerces, sobre qué datos o servicio y cómo quieres la respuesta. En México la ley pide además documentos que acrediten tu identidad (art. 28).
3. **Cómo:** por escrito y de forma que puedas **demostrar** que lo enviaste: correo con fecha, formulario con acuse, carta con recibo. Guarda copia.
4. **Plazo:** corre desde que la organización la recibe. El RGPD da **un mes**, prorrogable dos más si es complejo o son muchas, avisándote dentro del primer mes (art. 12.3). Otras leyes dan otros plazos.

*Diagrama: **El trámite de una solicitud de acceso en la clínica.** Seis pasos entre el paciente, la recepción o el portal, el delegado y los sistemas: solicitud (día 0), acuse de recibo, el delegado recibe la solicitud, verifica la identidad y busca los datos, los sistemas devuelven una copia y el delegado responde por un canal seguro. Abajo, el reloj del RGPD: un mes de plazo normal y dos más de prórroga si la clínica avisa a tiempo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-diagrama-1))

Esta tabla resume plazos de varias leyes. Fíjate en la unidad: **días hábiles**, **días corridos** o **meses** no se cuentan igual.

| Ley | Plazo para responder | Fuente |
|---|---|---|
| RGPD (Unión Europea) | 1 mes, prorrogable 2 meses | art. 12.3 |
| México (ley de 2025) | 20 días para comunicar la decisión y 15 para hacerla efectiva; ampliables una vez por igual periodo | art. 31 |
| Colombia (Ley 1581 de 2012) | Consultas: 10 días hábiles, más 5. Reclamos: 15 días hábiles, más 8 | arts. 14 y 15 |
| Brasil (LGPD) | Acceso inmediato en formato simplificado, o declaración completa en hasta 15 días | art. 19 |
| Argentina (Ley 25.326) | Acceso: 10 días corridos | art. 14 |
| Chile (Ley 21.719) | 30 días corridos, prorrogables una vez por 30 más | art. 11 |
| California (CCPA) | 45 días, prorrogables 45 más | sec. 1798.130 |

*Diagrama: **Plazos de seis leyes, en días aproximados.** Barras verdes para el plazo normal y claras para la prórroga. En México, el azul marca el plazo para decidir y el verde, el de hacer efectiva la decisión. Los días hábiles de Colombia y el mes del RGPD están convertidos a días corridos de forma aproximada: las barras no se comparan al día.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-diagrama-3))

**Tecnología para esto.** Las organizaciones grandes manejan las solicitudes con herramientas de **gestión de solicitudes de titulares** (*data subject access request tools*, DSAR), como las de OneTrust o Transcend: reciben la petición, verifican la identidad, reparten tareas entre los sistemas y cuentan el plazo. Del lado del usuario, la señal **Global Privacy Control** (GPC) que envían algunos navegadores y extensiones le dice a cada sitio, de una vez, que no quieres que vendan o compartan tus datos; California exige respetarla.

> **Laboratorio interactivo: Redacta una solicitud de acceso con una plantilla guiada y mira cómo la recibe y la tramita la clínica, paso a paso y con los plazos**
>
> Elige el derecho, la ley que se aplicaría, qué pides y cómo te identificas. El laboratorio escribe la solicitud y, al enviarla, avanza paso a paso por la clínica con la fecha de cada paso y el límite que corresponde a esa ley. Prueba a enviarla sin acreditar tu identidad y a hacer que la clínica conteste tarde.
>
> Simulación con fechas de calendario sin festivos: los días hábiles de Colombia se cuentan de lunes a viernes. La ley mexicana dice «veinte días» sin precisar si son hábiles: aquí se cuentan corridos. En Brasil la ley numérica es solo para el acceso. Chile: la ley rige desde el 15-10-2027. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-lab-1

## Si no te responden: la autoridad de protección de datos

Si la organización no responde dentro del plazo, responde mal o niega sin motivo, el camino sigue. El RGPD obliga a quien niega una solicitud a informar de **la posibilidad de presentar una reclamación ante una autoridad de control y de ejercitar acciones judiciales** (art. 12.4). Cada país tiene su **autoridad de protección de datos** (*data protection authority*): un organismo público con potestad de investigar y multar.

- **Unión Europea:** la autoridad de cada país (en España, la AEPD; en Francia, la CNIL; en Irlanda, la Comisión de Protección de Datos, DPC). - **México:** la Secretaría Anticorrupción y Buen Gobierno, que asumió estas funciones del extinto INAI (la ley de 2025 la nombra). - **Colombia:** la Superintendencia de Industria y Comercio (SIC). - **Brasil:** la ANPD, Autoridad Nacional de Protección de Datos, hoy con rango de agencia. - **Argentina:** la Agencia de Acceso a la Información Pública (AAIP). - **Chile:** la Agencia de Protección de Datos Personales. Empezará a funcionar cuando entre en vigor la Ley 21.719, el 15 de octubre de 2027, tras el aplazamiento de 2026. - Plazo para reclamar: **30 días hábiles** desde que te respondan que no o venza el plazo de respuesta. - Dónde está escrito: arts. 11 y 41 de la Ley 19.628, tal como la modifica la Ley 21.719. - **Perú:** la Autoridad Nacional de Protección de Datos Personales, a cargo del Ministerio de Justicia.

Además de la autoridad, varios países tienen una **acción de *habeas data*** (capítulo 11): un recurso judicial rápido para obtener acceso o corrección de tus datos. Y si te causaron un daño, puedes pedir una indemnización.

**Qué llevar a la reclamación:** tu solicitud con su fecha, la respuesta (o la prueba de que no la hubo), y qué quieres que ordene la autoridad. Tu reclamación no cuesta y la autoridad debe informarte del avance.

## Del otro lado: cómo responde la clínica una solicitud sin entregar datos a quien no es

Imagina ahora que eres el delegado de protección de datos de la clínica. Llega un correo: «Soy el paciente P-0107, mándenme toda mi historia clínica». Podría ser verdad. También podría ser un familiar curioso, un empleador, una expareja o alguien que sigue el fraude del capítulo 8. **Entregar datos de salud a quien no es** es una brecha de datos, así que la clínica debe equilibrar dos deberes: responder a tiempo y no regalar los datos.

1. **Verificar la identidad.** Si hay dudas razonables, la ley permite pedir información adicional (art. 12.6). La forma más segura es que el paciente entre al **portal** (`portal.clinica.ejemplo.com`) con su contraseña y su segundo factor (capítulo 7), o que presente su cédula en la recepción. Pedir más de lo necesario también es un error: no hace falta una copia de la cédula si ya se verificó con el portal.
2. **Verificar con quién se habla.** Un familiar o un abogado necesita un poder o una prueba de representación. Sin ella, la clínica niega y explica el motivo y la vía de reclamar.
3. **Buscar en todos los sistemas.** Agenda, facturación, historia clínica, correo, recordatorios: el derecho de acceso cubre todo lo que la clínica tiene del paciente, no solo la historia.
4. **Tachar lo de terceros.** Si en un documento aparece otro paciente o el nombre de un empleado, la copia no puede afectar sus derechos (art. 15.4).
5. **Entregar con seguridad.** Por el portal, o en un archivo cifrado con la clave enviada por otro canal (capítulo 5). Nada de correo sin protección.
6. **Registrar.** Fecha de la solicitud, quién la hizo, qué se entregó y cuándo. Es la **responsabilidad proactiva** del capítulo 9 en acción.

*Diagrama: **Responder sin regalar datos.** Cuatro decisiones: ¿está verificada la identidad?; ¿pide sus datos o los de otra persona?; ¿la copia incluye datos de terceros?; ¿se entrega por un canal seguro? Cada «no» tiene su acción: pedir más datos, pedir un poder, tachar o cambiar de canal. Al final se registra todo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-diagrama-4))

El mismo cuidado vale para la **supresión**. Si un paciente pide que lo borren, la clínica no puede simplemente apretar un botón: algunos datos se pueden borrar ya, otros están sujetos a plazos legales y otros están en copias de seguridad. Se notifica además a los destinatarios a quienes se comunicaron (art. 19). La mexicana la llama **cancelación** y exige un **periodo de bloqueo** antes de suprimir (art. 24), y la chilena reconoce el **bloqueo** como derecho aparte.

*Diagrama: **El dato de P-0042 en cada lugar tras pedir que lo borren.** En verde, lo que se borra ya (promociones, SMS, mensajes de correo); en azul, lo que desaparece solo al rotar la copia de seguridad (30 días en el ejemplo); en rojo claro, lo que se conserva con una razón: facturación por la ley tributaria, historia clínica por la norma de salud, registro de accesos por seguridad. La clínica además avisa a los destinatarios.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-diagrama-5))

> **Laboratorio interactivo: Borrar de verdad: un paciente pide que lo borren y se sigue su dato por la agenda, la facturación, las copias y el correo**
>
> Cambia las condiciones del paciente (si tiene facturas vigentes, atenciones recientes, un reclamo abierto, si aceptó las promociones, cada cuánto rota la copia de seguridad) y avanza con «Paso» por los sistemas de la clínica. En cada lugar verás si el dato se borra hoy, se conserva con su razón o desaparece cuando rote la copia.
>
> Plazos de la clínica de ejemplo (10 y 15 años) inventados para el curso: cada país fija los suyos. El diseño sigue el artículo 17 del RGPD (con sus excepciones del 17.3) y el aviso a destinatarios del artículo 19. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html#10-lab-2

> **En la práctica.** Una clínica que recibe pocas solicitudes al año puede llevar un cuaderno: una fila por solicitud, con la fecha de llegada, el derecho pedido, quién verificó la identidad, la fecha de respuesta y qué se entregó. Cuando son decenas al mes, conviene una herramienta de gestión de solicitudes. En los dos casos lo importante es contar el plazo desde el primer día y guardar la prueba de lo que se contestó. Es lo que el delegado enseña al personal de recepción: «si alguien pide sus datos, anota la fecha y avísame hoy».

## Lo que te llevas

Tus datos siguen siendo tuyos: puedes saber quién los tiene, corregirlos, llevártelos y, según el caso, pedir que los borren. No necesitas abogado: escribe al responsable, guarda la prueba, cuenta el plazo y, si no responden, reclama ante la autoridad. Del otro lado, quien responde debe cumplir en el plazo **y** verificar que habla con la persona correcta. En el capítulo 11 verás cómo cambian estas reglas de un país a otro.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre pedir acceso y pedir portabilidad?**
  Respuesta: El acceso te da una copia y te permite saber para qué se usan tus datos y con quién se comparten; la portabilidad te da los datos que tú entregaste en un formato que un programa pueda leer, para llevarlos a otro servicio.
- **En el caso Google Spain, ¿qué tuvo que hacer el buscador y qué no tuvo que hacer el periódico?**
  Respuesta: El buscador tuvo que dejar de mostrar el resultado cuando alguien buscaba el nombre de la persona; el periódico no tuvo que borrar su anuncio, que siguió existiendo.
- **Un banco te niega un crédito sin que ninguna persona lo revise. ¿Qué derecho te asiste en el RGPD?**
  Respuesta: A no ser objeto de una decisión basada únicamente en un tratamiento automatizado, y, aun cuando se permita, a pedir la intervención de una persona, expresar tu punto de vista e impugnarla.
- **¿Por qué la clínica puede negarse a borrar las facturas de un paciente que pide la supresión?**
  Respuesta: Porque una ley la obliga a conservarlas un tiempo, y el derecho de supresión no se aplica cuando el tratamiento es necesario para cumplir una obligación legal (art. 17.3.b).
- **¿Por qué verificar la identidad de quien pide su historia clínica es parte de proteger sus datos?**
  Respuesta: Porque entregarla a quien no es el titular es una brecha de datos de salud: el derecho de acceso es de la persona, no de cualquiera que escriba diciendo serlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el principio de «interés público» que limita el derecho al olvido y por qué un político o una persona con un cargo público tiene menos protección?
   Pista: busca «Google Spain derecho al olvido personaje público».
2. ¿Qué es la limitación del tratamiento (art. 18) y en qué casos conviene pedirla en vez de pedir el borrado?
3. ¿Qué dice el considerando 71 del RGPD sobre los perfiles y las decisiones automatizadas, y qué ejemplos da?
   Pista: busca «considerando 71 RGPD perfiles».
4. ¿Qué dice la ley o la constitución de tu país sobre acudir a un juez si la autoridad no te responde, y cuánto suele tardar ese camino?
   Pista: busca el nombre de tu país junto a «recurso judicial protección de datos».
5. Elige un servicio que uses: ¿qué datos tuyos no puede exportar con su herramienta de descarga y por qué crees que la portabilidad no los cubre?
   Pista: busca la herramienta de descarga del servicio y compara con lo que ves en tu cuenta.

## Para saber más

### Para saber más

- [Sentencia Google Spain (C-131/12): comunicado de prensa del Tribunal de Justicia, en inglés](https://curia.europa.eu/jcms/upload/docs/application/pdf/2014-05/cp140070en.pdf) · el caso explicado por el propio Tribunal
- [Directrices 01/2022 del Comité Europeo de Protección de Datos sobre el derecho de acceso](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-012022-data-subject-rights-right-access_en) · cómo debe responder una organización, en inglés
- [Google Takeout](https://takeout.google.com/) · exportar tus datos de Google, en tu propia cuenta
