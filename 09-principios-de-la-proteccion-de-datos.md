---
titulo: "Los principios de la protección de datos"
curso: "Protección de datos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los principios de la protección de datos

*Hasta aquí protegiste datos con candados, contraseñas y cuidado. Este capítulo cambia de lado: ahora eres la organización que guarda los datos de otras personas, como la clínica con sus 3.200 pacientes. Qué reglas comunes tienen casi todas las leyes del mundo, quién es titular, responsable y encargado, en qué casos se pueden usar los datos de alguien (las bases legales), cuándo un «sí» vale como consentimiento y qué debe decir un aviso de privacidad. Es una introducción general y no es asesoría legal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

## De dónde viene: el Convenio 108 (1981), la directiva europea de 1995 y el RGPD (2016)

Imagina que cada ciudad inventara sus propias reglas de tránsito: el semáforo en rojo significa «pasa» en una, «detente» en otra, y nadie sabe qué hacer al cruzar la frontera. Con los datos personales pasó algo parecido. Cuando los computadores empezaron a juntar fichas de personas en bases de datos y a enviarlas por redes, cada país escribió su propia ley, o ninguna, y las empresas que trabajaban en varios países no sabían a qué atenerse.

Europa fue poniendo orden en tres pasos, y esos pasos explican por qué hoy casi todas las leyes se parecen:

- El **Convenio 108** (*Convention 108*) del Consejo de Europa, abierto a la firma el 28 de enero de 1981, fue el primer tratado internacional vinculante sobre protección de datos. Lo pueden firmar también países de fuera de Europa, y varios de América Latina lo han hecho. Su versión modernizada, el **Convenio 108+**, se aprobó en 2018 y todavía necesita más ratificaciones para entrar en vigor.
- La **Directiva 95/46/CE** (*Data Protection Directive*), del 24 de octubre de 1995, obligó a cada país de la Unión Europea a tener una ley. Una **directiva** es una instrucción general que cada país escribe con sus palabras, y por eso salieron leyes parecidas pero no iguales.
- El **RGPD** o **Reglamento general de protección de datos** (*General Data Protection Regulation*, GDPR), Reglamento (UE) 2016/679, se adoptó el 27 de abril de 2016 y se aplica desde el 25 de mayo de 2018. Un **reglamento** rige directamente en todos los países de la Unión, sin leyes intermedias, y sustituyó a la directiva.

*Diagrama: **Tres pasos de una idea.** Cada fecha lleva su norma y lo que aportó: el Convenio 108 (1981) fijó los principios en un tratado; la Directiva 95/46/CE (1995) los volvió ley en cada país de la Unión Europea, con diferencias; el RGPD, adoptado en 2016 y aplicable desde 2018, los unificó. El protocolo de 2018 que moderniza el Convenio 108 todavía no está en vigor.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-1))

Este curso usa el RGPD como **referencia**, no porque sea «la» ley, sino porque casi todas las leyes de América Latina, de Brasil a Chile, se escribieron mirándolo. El capítulo 11 compara varias. Todo lo que sigue es una explicación general: **no es asesoría legal**. Para un caso concreto de tu organización, consulta a una persona abogada y a la autoridad de tu país.

## Quién es quién: titular, responsable y encargado

Las leyes reparten tres papeles, y entenderlos evita la mitad de las confusiones. Piénsalo como un restaurante que guarda las recetas de sus clientes alérgicos: tú eres la persona alérgica, el restaurante decide qué anota y para qué, y la lavandería que lava los manteles no debería leer la libreta.

- El **titular** (*data subject*, «interesado» en el RGPD) es la persona a quien se refieren los datos. Tú, o cada paciente de la clínica.
- El **responsable del tratamiento** (*controller*) es quien **decide para qué y cómo** se usan los datos. Es la organización, no la persona que teclea: la clínica es la responsable, y Joaquín Ferrer, su administrador, firma en su nombre. Un **tratamiento** (*processing*) es cualquier cosa que se haga con un dato: recogerlo, guardarlo, consultarlo, enviarlo o borrarlo.
- El **encargado del tratamiento** (*processor*) es quien trata datos **por cuenta del responsable y siguiendo sus instrucciones**. El estudio contable externo, que prepara la nómina con la planilla que Joaquín le envía, es un encargado. También lo es Nube Ejemplo, que guarda la agenda y la facturación. El RGPD (art. 28) pide un **contrato escrito** con cada encargado: qué datos, para qué, con qué medidas de seguridad, y que no los use para nada más.

*Diagrama: **Quién decide y quién obedece.** Arriba, el paciente (titular) y la autoridad de protección de datos. A la izquierda, la clínica como responsable, con su delegado de protección de datos. A la derecha, dos encargados (el estudio contable y Nube Ejemplo, que actúan con instrucciones y contrato) y la aseguradora, que es otro responsable porque decide por su cuenta qué hace con lo que recibe. Las flechas continuas son instrucciones o datos; las punteadas, comunicaciones y vigilancia.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-2))

Una regla práctica: **el papel se decide por quién manda sobre los datos, no por el nombre del contrato**. Si el estudio contable empezara a usar los sueldos de los empleados para ofrecerles préstamos por su cuenta, dejaría de ser encargado y pasaría a ser responsable de ese uso, con todas sus obligaciones. Y cuando dos organizaciones deciden juntas, son **corresponsables** (art. 26).

Cada ley pone sus propios nombres. En México y Chile se dice «titular», «responsable» y «encargado», como aquí. En Brasil, la Ley General de Protección de Datos (LGPD) habla de *titular*, *controlador* y *operador*, y llama *encarregado* a la persona que vigila el cumplimiento, que en el RGPD es el delegado.

El **delegado de protección de datos** (*data protection officer*, DPO) es la persona que asesora a la organización, vigila que cumpla la ley y es el punto de contacto con la autoridad y con los titulares. El RGPD lo exige en ciertos casos, como el tratamiento a gran escala de datos de salud (art. 37). A partir de este capítulo la clínica tiene el suyo: un consultor externo, sin nombre, que figura en el aviso de privacidad.

## Las bases legales: consentimiento, contrato, obligación legal, interés vital e interés legítimo

La regla más importante de todo el capítulo es esta: **no se puede tratar un dato personal porque sí**. Hace falta una **base legal** (*legal basis*), una razón que la ley reconoce. El RGPD, en su artículo 6, da **seis**. El temario del curso nombra cinco; la sexta, el interés público, también existe, pero casi nunca le toca a una empresa privada.

*Diagrama: **Las seis bases legales del artículo 6 del RGPD.** Cada tarjeta lleva la idea en una línea, un ejemplo de la clínica y qué puede hacer la persona: retirar su consentimiento, llevarse sus datos (portabilidad) u oponerse. Con la base legal cambia lo que puedes exigir, no solo lo que la organización puede hacer.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-3))

1. **Consentimiento** (*consent*): la persona dice sí, libremente, para un fin concreto. La clínica lo usa para enviar promociones por correo. Se puede retirar cuando se quiera.
2. **Contrato** (*contract*): el uso es necesario para dar el servicio que la persona pidió. Agendar la cita y cobrarla. También cubre pasos previos a pedido suyo.
3. **Obligación legal** (*legal obligation*): una ley manda tratar el dato. La clínica guarda las facturas diez años porque la norma tributaria de su país se lo exige (el plazo concreto lo fija cada país). Un juez que ordena entregar una historia clínica es otro caso.
4. **Interés vital** (*vital interests*): proteger la vida de alguien. Un paciente inconsciente llega a urgencias sin documentos: el equipo consulta su historial sin pedirle permiso, porque no puede darlo.
5. **Interés público** (*public task*): una autoridad o quien cumple una misión pública, como una campaña oficial de vacunación. La clínica privada casi nunca usa esta base.
6. **Interés legítimo** (*legitimate interests*): la organización tiene un interés razonable y los derechos de la persona no pesan más. La cámara de la recepción, para cuidar el local, es el ejemplo clásico. Exige una **ponderación**: comparar el interés de la clínica con lo que pierde la persona.

Hay un detalle importante para la clínica. Los datos de salud son sensibles (más abajo), así que para tratarlos hace falta, además de una base del artículo 6, una **condición del artículo 9**. La atención médica la tiene: el RGPD permite tratar datos de salud para el diagnóstico y la asistencia sanitaria cuando lo hace un profesional sujeto a secreto profesional (art. 9.2.h y 9.3).

La base elegida **cambia lo que puede pedir la persona**. Con consentimiento puede retirarlo y llevarse sus datos; con contrato puede llevárselos pero no «retirar» nada; con obligación legal, ni lo uno ni lo otro; con interés legítimo o público puede oponerse. Por eso la elección no es un trámite: se decide **antes** de usar el dato y se dice en el aviso. El laboratorio te deja practicar con diez usos de la clínica.

> **Laboratorio interactivo: ¿Con qué base?: diez usos de datos de la clínica; elige la base legal de cada uno y mira la explicación**
>
> Para cada uso (cobrar, recordar la cita, enviar promociones, entregar la historia clínica a un juez…) elige una de las seis bases del artículo 6 del RGPD. El laboratorio dice si es la mejor, explica por qué y, en la figura, ilumina qué puedes hacer tú como titular con esa base: retirar el consentimiento, llevarte tus datos u oponerte. Al final muestra tu puntaje.
>
> Ejercicio general basado en el RGPD (art. 6.1); otras leyes agrupan o nombran las bases de otra forma, y en algunos usos caben dos respuestas razonables: el laboratorio las acepta y lo dice. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-lab-1

## Consentimiento de verdad: libre, informado, específico y que se puede retirar

Todos hemos pulsado «Aceptar» sin leer. El RGPD define el **consentimiento** (art. 4.11) como una manifestación de voluntad **libre, específica, informada e inequívoca**, dada mediante una declaración o una clara acción afirmativa. Traducido: nadie puede decidir por ti en silencio.

- **Libre**: no puedes estar obligado. Si dar la cita depende de aceptar promociones, el «sí» no es libre (art. 7.4).
- **Específico**: un sí por cada finalidad. «Aceptar todo» junta usos que no tienen nada que ver.
- **Informado**: sabes quién pide tus datos, para qué los quiere y que puedes retirar el permiso.
- **Inequívoco**: una acción tuya. Una casilla ya marcada no es una acción tuya.
- **Retirable**: **tan fácil retirarlo como darlo** (art. 7.3). Si se dio con un clic, no puede pedirse una carta firmada para quitarlo.
- **Demostrable**: la organización debe poder probar que lo tiene (art. 7.1): fecha, texto que se mostró y versión.

*Diagrama: **Consentimiento que no vale y consentimiento que vale.** A la izquierda, cinco malas prácticas habituales: casilla premarcada, «aceptar todo», letra pequeña, condicionar el servicio y complicar la retirada. A la derecha, su versión correcta. Abajo, lo que la clínica debe guardar para demostrarlo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-4))

Casi todas las leyes de la región piden lo mismo con otras palabras. La nueva ley mexicana de 2025, por ejemplo, exige en su art. 11 pedir de nuevo el consentimiento cuando cambia la finalidad del tratamiento. Es un cambio respecto de la ley de 2010, que aceptaba finalidades «compatibles o análogas».

**Tecnología para esto.** Los sitios web usan **plataformas de gestión del consentimiento** (*consent management platforms*, CMP), como Cookiebot, OneTrust o Klaro (esta última de código abierto), que muestran el aviso de cookies, guardan la elección de cada visitante con su fecha y su versión, y avisan al sitio qué puede cargar. El capítulo 2 mostró cómo se ve desde el lado del visitante.

## Los principios: finalidad, minimización, exactitud, plazo de conservación, seguridad y responsabilidad proactiva

Las bases legales dicen **cuándo** se pueden usar los datos. Los principios dicen **cómo** hacerlo. El artículo 5 del RGPD tiene siete, y casi las mismas ideas, con otros nombres, están en cada ley de la región.

*Diagrama: **Los principios del artículo 5 y cómo se ven en la clínica.** Siete filas: licitud, lealtad y transparencia; limitación de la finalidad; minimización; exactitud; limitación del plazo; integridad y confidencialidad; y responsabilidad proactiva. Cada una con lo que exige y un ejemplo de la clínica. Los plazos de la cámara (30 días) y de los SMS (90 días) son inventados para el curso.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-5))

1. **Licitud, lealtad y transparencia** (*lawfulness, fairness and transparency*): tener una base legal, no engañar y explicar con claridad. La **lealtad** (*fairness*) es no usar los datos de una forma que la persona no esperaría.
2. **Limitación de la finalidad** (*purpose limitation*): se recogen con un fin concreto y no se usan para otro incompatible. El teléfono que diste para recordar tu cita no sirve para venderte un seguro.
3. **Minimización de datos** (*data minimisation*): solo lo necesario. Si una vacuna no necesita tu estado civil, el formulario no debe preguntarlo (lo corregirás en el capítulo 12).
4. **Exactitud** (*accuracy*): datos correctos y actualizados. Un teléfono viejo manda recordatorios a otra persona.
5. **Limitación del plazo de conservación** (*storage limitation*): guardarlos solo el tiempo necesario. Es lo que pasa con la grabación de la cámara, que se borra a los 30 días, o con los recordatorios por SMS, a los 90 (plazos de ejemplo del curso; cada país fija los suyos para la historia clínica).
6. **Integridad y confidencialidad** (*integrity and confidentiality*), o seguridad: proteger los datos con medidas técnicas y de organización adecuadas al riesgo. Es todo lo que aprendiste en los capítulos 3 a 8: cifrar la nómina, usar un segundo factor, que la historia clínica la abra solo su médico.
7. **Responsabilidad proactiva** (*accountability*): la organización no solo cumple, sino que **puede demostrarlo** (art. 5.2): registros, contratos con encargados, un delegado, evaluaciones de riesgo. Hace falta un papel, no solo buena fe.

**Tecnología para esto.** Para demostrar, las organizaciones llevan un **registro de actividades de tratamiento** (*record of processing activities*, RoPA): una lista de qué datos tratan, para qué, con qué base, con quién los comparten y por cuánto tiempo. Puede ser una hoja de cálculo bien llevada o un programa especializado de gobierno de datos. Las herramientas de **prevención de pérdida de datos** (*data loss prevention*, DLP), como las de Microsoft Purview o Google Workspace, vigilan que ciertos datos, por ejemplo una cédula o una tarjeta, no salgan por correo sin protección.

## Datos sensibles y datos de menores: las reglas más estrictas

El capítulo 1 explicó los datos sensibles. El RGPD los llama **categorías especiales de datos** (art. 9): origen étnico o racial, opiniones políticas, convicciones religiosas o filosóficas, afiliación sindical, datos genéticos y biométricos para identificar a una persona, **datos de salud** y vida u orientación sexual. La regla de partida es **la prohibición**, con excepciones: el consentimiento explícito, la asistencia sanitaria con secreto profesional, la protección de la vida, el cumplimiento de una reclamación legal y otras (art. 9.2).

Para la clínica quiere decir dos cosas distintas: tratar datos de salud **para atender al paciente** tiene su excepción; usarlos **para otra cosa** (por ejemplo una campaña que invite a «pacientes con diabetes» a comprar un producto) necesita otra condición, normalmente el consentimiento explícito.

Los **menores** tienen reglas propias. Para los servicios de internet que se ofrecen directamente a niños, el RGPD fija en 16 años la edad desde la que el niño puede consentir solo, y los países de la Unión pueden bajarla hasta 13 (art. 8). Chile, en su ley de 2024, llama niños a los menores de 14 años; Brasil pide el consentimiento de un padre o responsable legal para los datos de niños. En la clínica, el carné de vacunación de un niño lo gestionan sus padres.

## El aviso de privacidad: qué debe decir y cómo leerlo

El **aviso de privacidad** (*privacy notice*) es el documento donde la organización cumple el principio de transparencia. En el RGPD son los artículos 13 y 14; en México la ley lo llama «aviso de privacidad» y lista su contenido en el artículo 15.

*Diagrama: **Seis preguntas que un aviso no puede dejar sin responder.** Quién es el responsable y cómo contactarlo; qué datos recoge; para qué los usa y con qué base legal; con quién los comparte, incluso si salen a otro país; por cuánto tiempo los guarda; y qué derechos tienes y ante quién reclamar.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-diagrama-6))

Cómo se lee uno bueno: busca esas seis respuestas. Un aviso que dice «podremos usar tus datos para fines comerciales y otros» no dice **para qué**; uno que no dice **por cuánto tiempo** incumple un requisito básico, y uno que oculta que los datos salen a otro país esconde justo lo que más te interesa. El de la clínica es el mismo formulario del capítulo 12, y tiene fallos que verás ahora.

> **Laboratorio interactivo: Aviso de privacidad marcado: pasa por un aviso de ejemplo de la clínica y resalta dónde dice qué datos, para qué, con qué base, por cuánto tiempo, con quién y qué derechos**
>
> Elige una categoría y pulsa las frases que la contienen. «Revisar» te dice qué marcaste bien, qué te faltó y qué respuesta **no existe** en el aviso. Cambia entre el aviso original y el corregido para ver qué lo arregla.
>
> El aviso es inventado y corresponde al formulario original de la clínica del curso. Las seis preguntas salen de los artículos 13 y 14 del RGPD. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html#09-lab-2

### Práctica (en el navegador): Busca el aviso de privacidad de un servicio que uses y marca en él las seis respuestas

Hazlo con un sitio o una aplicación que ya uses (una tienda, tu banco, una red social). No necesitas registrarte ni dar ningún dato.

1. Abre el sitio y baja hasta el pie de la página: busca el enlace «Privacidad», «Política de privacidad» o «Aviso de privacidad». En una aplicación del teléfono suele estar en su ficha de la tienda de aplicaciones y en sus ajustes.
2. Copia en un bloc de notas, o subraya, las frases que contestan cada pregunta: quién es el responsable, qué datos recoge, para qué y con qué base, con quién los comparte, por cuánto tiempo los guarda y qué derechos tienes.
3. Anota las que no encuentres y las que estén en palabras tan generales que no digan nada («fines comerciales», «mejorar la experiencia»).

**Qué observar:** cuántas de las seis preguntas se contestan con claridad. Es normal que falte el plazo de conservación o la base legal; si faltan varias, el aviso cumple la forma pero no la transparencia. Si el servicio está en la Unión Europea, el aviso debe mencionar el delegado de protección de datos cuando exista y tu derecho a reclamar ante la autoridad.

> **En la práctica.** Cuando la clínica nombra a su delegado de protección de datos, su primera tarea no es redactar políticas: es hacer el inventario. Revisa los datos que ya tiene (los del capítulo 1), le asigna a cada uso una base legal, comprueba que cada encargado (el estudio contable, Nube Ejemplo) tenga su contrato y apunta todo en el registro de actividades. De esa lista salen después el aviso de privacidad, los plazos de conservación y las respuestas a las solicitudes de derechos del capítulo 10.

## Lo que te llevas

Todo tratamiento de datos necesita una base legal, una finalidad clara y un plazo. Quien decide es el responsable; quien obedece, el encargado, y entre ambos hay un contrato. El consentimiento solo vale si es libre, específico, informado y fácil de retirar, y el aviso de privacidad es donde la organización dice la verdad sobre todo eso. En el capítulo 10 verás qué puedes **exigir** tú como titular.

## Pruébate

### Pruébate

- **¿Quién es el responsable y quién el encargado cuando la clínica manda la nómina al estudio contable externo?**
  Respuesta: La clínica es la responsable (decide para qué y cómo se usan los datos) y el estudio contable es el encargado, que los trata por cuenta de ella, con instrucciones y un contrato escrito.
- **¿Por qué «consiento» no sirve como base legal para guardar las facturas diez años?**
  Respuesta: Porque guardarlas lo manda una ley: la base es la obligación legal, y la persona no puede retirarla. El consentimiento solo sirve cuando el sí puede ser libre y retirable.
- **Un formulario trae una casilla ya marcada que dice «Acepto recibir promociones». ¿Qué le falta para ser un consentimiento válido?**
  Respuesta: Que sea una acción afirmativa de la persona (la casilla debe estar vacía), una finalidad por casilla y que no condicione el servicio.
- **¿Qué principio se rompe si el teléfono entregado para recordar la cita se usa para ofrecer un seguro?**
  Respuesta: La limitación de la finalidad: los datos se recogieron para un fin y se usan para otro incompatible.
- **¿Por qué usar datos de salud para atender al paciente no necesita consentimiento, pero usarlos en una campaña comercial sí?**
  Respuesta: Porque la asistencia sanitaria tiene su propia excepción en el artículo 9 del RGPD (con secreto profesional), mientras que una campaña comercial es otra finalidad que necesita otra condición, normalmente el consentimiento explícito.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ponderación del interés legítimo (*legitimate interests assessment*) y qué tres preguntas se hace una organización antes de usar esa base?
   Pista: busca «legitimate interests assessment ICO» o la guía del Comité Europeo de Protección de Datos.
2. ¿Qué es un corresponsable del tratamiento y qué dice el artículo 26 del RGPD sobre repartir las obligaciones entre dos organizaciones?
3. ¿Qué es el Marco de Transparencia y Consentimiento (*Transparency and Consent Framework*) de IAB Europe y por qué fue cuestionado por las autoridades de protección de datos?
   Pista: busca «IAB Europe TCF decisión autoridad belga».
4. ¿Qué significa que el RGPD sea un reglamento y no una directiva, y qué margen les deja a los países en cosas como la edad del consentimiento de los menores?
5. ¿Qué es el principio de lealtad (*fairness*) y qué ejemplos de uso «desleal» de datos se discuten en las guías europeas?

## Para saber más

### Para saber más

- [Reglamento (UE) 2016/679 (RGPD), texto consolidado en español (BOE)](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) · el texto completo, con sus considerandos, para leer los artículos 5 a 9 y 13 a 14
- [Cooperación internacional en protección de datos (Supervisor Europeo de Protección de Datos)](https://www.edps.europa.eu/data-protection/our-work/subjects/international-cooperation_en) · incluye el Convenio 108 y otros acuerdos, en inglés
- [Directrices 05/2020 del Comité Europeo de Protección de Datos sobre el consentimiento](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052020-consent-under-regulation-2016679_es) · qué es un consentimiento válido, con ejemplos
