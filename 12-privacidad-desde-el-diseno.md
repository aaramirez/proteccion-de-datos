---
titulo: "Privacidad desde el diseño y en el trabajo diario"
curso: "Protección de datos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Privacidad desde el diseño y en el trabajo diario

*Hasta aquí protegiste datos que ya existían: los cifraste, les pusiste contraseña, aprendiste a no regalarlos. Este capítulo da un paso atrás y hace la pregunta que viene antes: ¿hacía falta recoger ese dato? La clínica rediseña su formulario de citas para pedir menos, fija cuánto tiempo guarda cada cosa y cuándo la borra, clasifica su información en cuatro niveles, decide quién ve la historia clínica y quién no, y aprende a evaluar el impacto de un sistema nuevo antes de lanzarlo. Al final tienes la regla más barata de todo el curso: el dato más seguro es el que no se recogió.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html.

El material de Computación está en proceso de curado: puede tener errores.

## Privacidad desde el diseño y por defecto: los siete principios de Cavoukian

Imagina que construyes una casa. Puedes poner las cerraduras al final, cuando ya está terminada, y descubrir que la ventana del baño no cierra. O puedes dibujar los planos pensando desde el primer día en quién entra, por dónde y qué se guarda en cada cuarto. Lo segundo es más barato, más seguro y casi nunca se hace.

> **Imagínalo así.** Un cinturón de seguridad que se instala después de fabricar el auto es un parche. Uno que viene en el diseño, y que ya está puesto cuando te sientas, es una protección. La **privacidad desde el diseño** (*privacy by design*) es el cinturón de fábrica: la protección de los datos forma parte de cómo se piensa el servicio, no de un aviso que se pega al final.

La idea tiene nombre y fecha. Ann Cavoukian, entonces Comisionada de Información y Privacidad de Ontario (Canadá), la resumió en 2009 en **siete principios fundamentales**, y desde entonces casi toda guía de privacidad los repite. Cada uno se entiende con un ejemplo de la clínica:

1. **Proactivo, no reactivo; preventivo, no correctivo.** La clínica piensa en la fuga antes de que ocurra, no después de recibir la llamada de un paciente.
2. **Privacidad por defecto.** Si nadie toca nada, el dato ya está protegido: el portal de pacientes nace con el perfil cerrado, y quien quiera compartir algo lo activa a propósito.
3. **Privacidad incorporada al diseño.** Pedir solo lo necesario, cifrar y limitar accesos no son un complemento: son parte del sistema de citas desde el plano.
4. **Funcionalidad completa, suma positiva.** No hay que elegir entre «que el sistema funcione» y «que proteja»: se busca un diseño donde ganen los dos.
5. **Seguridad de extremo a extremo, durante todo el ciclo de vida.** El dato se protege desde que se recoge hasta que se borra, y se borra de verdad.
6. **Visibilidad y transparencia.** Lo que la clínica hace con los datos se puede explicar y comprobar: el aviso de privacidad del capítulo 9 dice la verdad.
7. **Respeto por la persona, centrado en el usuario.** Las decisiones se toman pensando en el paciente: avisos claros, opciones fáciles de encontrar, derechos que se pueden ejercer sin laberintos.

*Diagrama: **Los siete principios de Cavoukian, con un ejemplo de la clínica en cada uno.** Siete tarjetas numeradas: proactivo, privacidad por defecto, incorporada al diseño, suma positiva, seguridad de extremo a extremo, transparencia y centrado en la persona. El 2 y el 3 son los que la ley europea convirtió en obligación.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-1))

No es solo una buena costumbre: el artículo 25 del RGPD (el reglamento europeo del capítulo 11) obliga a los responsables a aplicar «protección de datos desde el diseño y por defecto». El apartado 2 dice, en resumen, que por defecto solo se traten los datos necesarios para cada finalidad. Si la clínica estuviera en la Unión Europea, el formulario de la sección siguiente sería parte de su cumplimiento. En otros países, la idea aparece con otros nombres y con menos o más fuerza legal; el capítulo 11 los comparó. Esto no es asesoría legal: es la forma de pensar que casi todas las leyes comparten.

## Recoger menos: el formulario que pide solo lo necesario

Hay una pregunta simple que se le hace a cada casilla de un formulario: **¿qué pasaría si no la pidiera?** Si la respuesta es «nada», sobra. Se llama **minimización de datos** (*data minimisation*) y es el principio del capítulo 9 puesto en práctica.

La clínica empezó con un formulario de citas que pedía doce cosas: nombre, cédula, fecha de nacimiento, sexo, teléfono, correo, dirección, estado civil, profesión, aseguradora, motivo de la consulta y «¿cómo nos conoció?». Nadie decidió pedirlas todas: se fueron acumulando, porque «por si acaso» es una frase muy persuasiva. Pero reservar una cita necesita saber quién eres, cómo avisarte, qué servicio quieres y a qué hora. Lo demás se puede pedir **después y solo a quien lo necesita**: la fecha de nacimiento y el sexo los pregunta el médico al abrir la historia clínica; la aseguradora, quien cobra, el día de la consulta; la dirección, solo si hay que enviar algo; el estado civil, la profesión y «cómo nos conoció» no los necesita nadie para atender a un paciente.

*Diagrama: **El formulario de citas, antes y después.** A la izquierda, los doce campos originales; a la derecha, los cinco que quedan (nombre, cédula, teléfono, servicio y horario) más el motivo de la consulta, opcional y visible solo para el médico. Cada campo eliminado indica dónde se pregunta, si hace falta, y quién lo hace.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-2))

Un dato que no se recoge tiene tres ventajas que ningún candado iguala: no se puede filtrar, no hay que protegerlo ni responder por él, y no puede usarse mal. La brecha del capítulo 14 lo muestra: el archivo que quedó público tenía nombre, cédula, teléfono, correo, fecha de nacimiento y la última cita de 3.200 personas. Con el formulario nuevo, el correo y la fecha de nacimiento no estarían ahí.

> **Laboratorio interactivo: Rediseña el formulario de citas de la clínica: quita campos y mira cuánto riesgo y cuánta utilidad se pierden**
>
> Cada fila es un campo del formulario original (más el servicio y el horario, que son la cita misma). Pulsa el botón de la derecha de cada fila para cambiar entre «Pedir» (obligatorio), «Opcional» y «Quitar». Arriba verás dos barras: el riesgo de lo que se guarda (si se filtrara) y la utilidad para dar la cita. Con el formulario original (los 14 campos obligatorios), el riesgo es 20 y la utilidad 19. Con el diseño de la clínica (nombre, cédula, teléfono, servicio y horario obligatorios, el motivo opcional y todo lo demás fuera), el riesgo baja a 7,5 y la utilidad solo a 16. Si quitas el teléfono, el nombre, el servicio o el horario, el laboratorio te avisa de que la clínica ya no podría confirmar la cita.
>
> Riesgo y utilidad son una escala de ejemplo de 0 a 3 por campo, no una medición: el riesgo sube con lo sensible que es el dato (la cédula y el motivo de la consulta pesan 3) y la utilidad con lo imprescindible que es para dar la cita. «Opcional» cuenta la mitad de cada una: no todos los pacientes lo llenan, y quien no lo llena no se expone.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-lab-1

## Retener y borrar: plazos por tipo de dato y quién los cumple

Recoger menos es la primera mitad. La segunda es **guardar por menos tiempo**. Un dato que ya no sirve y sigue guardado es un riesgo que crece en silencio: cada año que pasa hay más cuentas que lo abren, más copias y más personas que se fueron de la empresa y aún saben dónde está. Los principios del capítulo 9 lo llaman **limitación del plazo de conservación** (*storage limitation*).

Pero tampoco se puede borrar todo cuanto antes: la ley a veces **obliga** a conservar. Por eso la clínica fija un plazo por cada tipo de dato, y lo escribe. Estos son los de la clínica de ejemplo, inventados para el curso: cada país fija los suyos, sobre todo para la historia clínica, y lo que se muestra aquí no es una norma.

| Tipo de dato | Plazo en la clínica | Por qué |
|---|---|---|
| Historia clínica | 15 años desde la última atención | La salud del paciente y la responsabilidad médica; lo suele fijar una norma sanitaria |
| Facturación | 10 años | Obligaciones tributarias y contables |
| Grabaciones de la cámara de la recepción | 30 días | Solo sirven para aclarar un incidente reciente |
| Recordatorios por mensaje de texto (SMS, *short message service*) | 90 días | Después de la cita no hay para qué guardarlos |
| Candidatos a empleo no contratados | 6 meses | Cubre un reclamo del proceso; después, a la papelera |

*Diagrama: **El ciclo de vida de un dato en la clínica.** Seis etapas en fila: se recoge, se usa, se guarda, se comparte, se conserva por su plazo y se borra. Debajo de cada etapa va una pregunta («¿hace falta?», «¿quién lo ve?», «¿dónde está?», «¿con quién?», «¿cuánto tiempo?», «¿se borró de todas partes?») y, a la derecha, una barra por tipo de dato con su plazo: 30 días, 90 días, 6 meses, 10 años y 15 años.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-3))

Un plazo que nadie cumple no sirve de nada, así que cada uno tiene un **dueño** y una fecha:

- Las grabaciones de la recepción se sobrescriben solas a los 30 días: la regla está en la propia grabadora, no depende de la memoria de nadie.
- Los recordatorios por SMS los borra el sistema de citas con una tarea programada; el técnico de sistemas la revisa cada trimestre.
- Los currículos de candidatos no contratados los borra la persona que llevó el proceso, con una alarma a los 6 meses, y lo anota.
- La historia clínica y la facturación se revisan una vez al año: el delegado de protección de datos pide una lista de lo que venció, y el administrador autoriza el borrado.

«Borrar» incluye las copias: si el dato está en la agenda, en la nube, en una copia de seguridad y en un correo, hay que seguirlo por todos esos sitios. El laboratorio «Borrar de verdad» del capítulo 10 lo recorre. Y cuando la información está en una plataforma de datos con millones de filas, el borrado tiene sus propias técnicas, que explica [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/11-retencion-archivo-y-borrado.html).

## Clasificar la información: pública, interna, confidencial y restringida

No todo lo que guarda la clínica pide el mismo cuidado: el horario de atención puede estar en un cartel en la puerta, y el diagnóstico de un paciente no. Para no decidir caso por caso, las organizaciones usan **niveles de clasificación**: etiquetas que dicen cuánto cuidado merece cada tipo de información. Los nombres cambian, pero casi siempre son cuatro:

| Nivel | Qué es | Ejemplos en la clínica | Cómo se trata |
|---|---|---|---|
| **Pública** | Puede verla cualquiera | Horarios, servicios y precios, el aviso de privacidad | Sin restricciones |
| **Interna** | Es de la clínica, pero no secreta | Procedimientos, el directorio de teléfonos del personal | Solo el personal; no se publica |
| **Confidencial** | Su filtración causa un daño real | Datos de contacto de los pacientes, la facturación, la agenda | Acceso por rol, cifrada al enviar, no sale de los sistemas de la clínica |
| **Restringida** | Su filtración causa un daño grave | Diagnósticos e historias clínicas, la nómina individual, las claves y llaves | Solo quien la necesita, con registro de accesos, cifrada guardada y enviada |

*Diagrama: **Cuatro niveles de clasificación, de menos a más cuidado.** Una escalera de cuatro peldaños (pública, interna, confidencial y restringida), cada uno con ejemplos de la clínica y con tres reglas: quién puede verla, cómo se envía y cómo se destruye. Los datos de salud del capítulo 1 caen en el último peldaño.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-4))

La clasificación sirve para que decisiones pequeñas salgan solas: ¿esta hoja se puede imprimir y dejar sobre el mostrador? Si es interna, sí; si es restringida, no. ¿Se manda por correo normal o cifrada? Una planilla de nómina es restringida: el capítulo 5 mostró qué pasa si se envía sin protección. Se aplica **por documento y por sistema**, y quien crea un archivo es quien lo clasifica, con una etiqueta visible en el título o en el pie.

## Acceso por necesidad: quién de la clínica ve la historia clínica y quién no

La regla se llama **necesidad de saber** (*need to know*) o **mínimo privilegio** (*least privilege*): cada persona accede a los datos que necesita para su trabajo, y a ninguno más. No es desconfianza: es que la mayoría de las filtraciones empiezan con alguien que tenía más acceso del que usaba.

> **Imagínalo así.** En un hotel, la llave de la habitación abre tu habitación, no todas. La camarera tiene una llave maestra solo del piso que limpia, y la gerencia, la de todos los pisos, pero con registro. Nadie lleva una llave que abra todo «por si acaso». Si una llave se pierde, el daño es de un cuarto o de un piso, no de todo el hotel.

En la clínica, ¿quién ve qué? La recepcionista agenda y cancela citas y ve las cuentas para cobrar, pero no los diagnósticos. Los médicos ven y escriben la historia clínica de sus pacientes. La enfermera registra vacunas y signos vitales. La contadora ve la facturación. El administrador ve la nómina. El técnico de sistemas, que es externo, no necesita ver datos de ningún paciente para dar mantenimiento: trabaja con datos de prueba.

*Diagrama: **La matriz de acceso de la clínica.** Filas: recepción, médico, enfermera, contadora, administrador y técnico de sistemas. Columnas: datos de contacto, agenda, historia clínica, facturación, nómina y registro de accesos. Cada celda es «sin acceso», «ver» o «ver y editar»; la mitad de las celdas dicen «sin acceso», y eso es lo que se busca.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-5))

Dos detalles que hacen que funcione. Primero, los accesos **se revisan** cada cierto tiempo: cuando alguien cambia de puesto o se va, sus permisos se quitan ese mismo día. Segundo, hay un **registro de accesos** (el que el capítulo 1 puso entre los metadatos): quién abrió cada historia clínica y cuándo. Si un médico abre la de una persona que no es su paciente, queda anotado y alguien lo revisa. Para las emergencias se puede prever un acceso excepcional, «rompe el cristal», que da permiso inmediato pero deja una alerta.

> **Laboratorio interactivo: Matriz de acceso: asigna roles a cada tipo de dato y mira qué ve cada uno**
>
> Una tabla de seis roles por seis tipos de dato. Pulsa una celda para recorrer «sin acceso», «ver» y «ver y editar». Debajo, elige un rol y mira la ficha de un paciente (P-0042) tal como la vería esa persona: lo que no puede ver aparece tapado. El laboratorio compara tu matriz con la recomendada: marca en naranja lo que das de más (más acceso del necesario) y en azul lo que falta (el rol no podría hacer su trabajo). Puedes cargar «todos ven todo» para ver el punto de partida de muchas organizaciones, y «recomendada» para ver el diseño de la clínica.
>
> Cada celda recorre «sin acceso», «ver» y «ver y editar». La matriz recomendada es la del capítulo: es una propuesta para la clínica de ejemplo, no una norma, y en otra clínica los roles podrían ser distintos. Los datos de la ficha son inventados.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-lab-2

## Evaluación de impacto y registro de actividades de tratamiento

Antes de lanzar algo nuevo (un portal, una cámara, un recordatorio por SMS) conviene preguntarse **qué podría salir mal para las personas**, no para la empresa. Eso es una **evaluación de impacto en la protección de datos** (*data protection impact assessment*, DPIA o EIPD). El RGPD la exige en su artículo 35 cuando un tratamiento puede entrañar un riesgo alto, por ejemplo el de datos sensibles a gran escala. El Considerando 91 aclara que la historia clínica de un médico individual no es «gran escala»; una clínica con tres consultorios, 3.200 pacientes y un portal está en una zona gris. Por eso su delegado recomienda hacerla, al menos en versión corta, antes de abrir el portal.

Una evaluación responde cuatro preguntas, en este orden (el artículo 35.7 las pide en más detalle):

*Diagrama: **Cómo decide la clínica si evalúa el impacto de algo nuevo.** Seis pasos: (1) describir el proyecto y qué datos usa; (2) ¿es necesario y proporcionado? si no, se achica; (3) ¿qué podría salir mal para las personas y qué tan probable y grave es?; (4) ¿qué medidas lo reducen?; (5) ¿el riesgo restante es aceptable? si no, se consulta a la autoridad; (6) se documenta y se revisa cuando el proyecto cambie.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html#12-diagrama-6))

Su compañero es el **registro de actividades de tratamiento** (*records of processing activities*, art. 30 del RGPD): una lista, casi siempre una hoja de cálculo, con **cada cosa que la organización hace con datos personales**. Para cada una anota qué datos, de quién, para qué, con qué base legal, quién los ve, con quién se comparten, cuánto tiempo se guardan y qué medidas los protegen. Los pequeños suelen estar exentos de llevarlo, pero la exención no vale si el tratamiento incluye datos sensibles, como los de salud: la clínica lo tiene. Hay herramientas del mercado para llevarlo (plataformas de gestión de privacidad como OneTrust o Osano, y la hoja de ejemplo que publican varias autoridades), pero una hoja bien llevada cumple igual. Lo que importa es que el registro sea **verdad**: si en la clínica nadie lo abre, es papel.

| Actividad | Datos | Base legal | Quién ve | Plazo |
|---|---|---|---|---|
| Agendar citas | Nombre, cédula, teléfono, servicio, horario | Contrato (la atención) | Recepción, médicos | 15 años (parte de la historia) |
| Recordar la cita por SMS | Nombre, teléfono, hora | Interés legítimo o consentimiento (según el país) | Sistema de citas | 90 días |

Una precisión sobre esa fila: el texto del recordatorio no lleva el servicio, el motivo ni el diagnóstico, solo algo como «tiene una cita el martes a las 10:30». Un SMS se ve en la pantalla bloqueada y puede acabar en un teléfono ajeno (capítulo 4). | Nómina | Nombre, cédula, sueldo, cuenta | Contrato y obligación legal | Administrador, estudio contable | 10 años |

## Para quien construye sistemas: cifrar, no registrar datos personales y pedir consentimiento con claridad

Si trabajas en sistemas, la privacidad desde el diseño se vuelve decisiones muy concretas. Aquí van las cuatro que más se olvidan; cómo se implementan está en otros cursos:

- **Cifrar en tránsito y en reposo**, como en los capítulos 4 y 5: **HTTPS** (la versión segura de la web, con candado en el navegador) en todo el sitio y cifrado de la base de datos y de las copias.
- **No dejar datos personales en los registros** (*logs*). Un registro que dice `error al guardar cita de cédula 1234567890` convierte el archivo de errores, que lee todo el equipo, en una base de datos de pacientes. Se anota un código interno (`P-0042`), nunca la cédula ni el diagnóstico.
- **Usar datos de prueba falsos**, no copias de los reales. Es el error de la brecha del capítulo 14: un técnico exportó la agenda real para «hacer una prueba».
- **Pedir el consentimiento con claridad**: una casilla sin marcar de antemano, un texto que dice para qué, y un botón de retirarlo tan fácil como el de aceptar (capítulo 9).

Cómo se hace en el código: autenticación y sesiones en [Backend y APIs](https://aaramirez.github.io/backend/11-autenticacion.html) y [seguridad de APIs](https://aaramirez.github.io/backend/18-seguridad-de-apis.html); permisos y almacenamiento en el teléfono, en [Aplicaciones móviles](https://aaramirez.github.io/aplicaciones-moviles/temario.html); y cuando hay un modelo de inteligencia artificial (IA) de por medio, [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html).

## En el día a día: pantallas bloqueadas, impresoras, hojas de cálculo compartidas y el chat del trabajo

Muchas fugas no vienen de ningún ataque, sino de hábitos. Cinco para cuidar en cualquier oficina:

- **Bloquea la pantalla al levantarte.** En Windows, pulsa la tecla del logotipo de Windows y la L; en un Mac, Control, Comando y Q. Una recepción con la pantalla abierta muestra la agenda a quien se acerque al mostrador.
- **Las impresoras guardan lo que olvidas.** Un papel con una historia clínica que queda en la bandeja lo lee la siguiente persona. Si se puede, imprime con código en la máquina, y no imprimas lo que puedes ver en pantalla.
- **Las hojas de cálculo compartidas por enlace.** «Cualquiera con el enlace» es un permiso que no se acuerda de a quién se dio. Comparte con personas concretas, no con enlaces abiertos, y con fecha de vencimiento cuando se pueda.
- **El chat del trabajo no es un archivo médico.** Una foto de un resultado de laboratorio por un grupo de mensajería se queda en teléfonos personales y en copias en la nube. Para eso hay un sistema con acceso y registro.
- **El correo, con copia oculta.** Cuando escribes a varias personas, ponlas en «CCO» (copia oculta, *bcc*). Si las pones en «Para» o en «CC», todas verán el correo de todas. Es una de las brechas más comunes que verás en el capítulo 14.

### Práctica (en el navegador): Revisa con quién compartiste documentos en tu nube personal y quita los accesos que ya no hacen falta

Vas a mirar tu propia nube (Google Drive, OneDrive o iCloud Drive) y a buscar los archivos que compartiste con un enlace abierto. Es una práctica sobre **tus** archivos: no toques los de tu trabajo ni los de otras personas. Dedícale diez minutos.

1. Abre tu nube en el navegador: `drive.google.com`, `onedrive.live.com` o `icloud.com` (iCloud Drive).
2. Busca lo que compartiste. En OneDrive, el menú «Compartido» tiene una pestaña «Compartido por ti». En iCloud Drive, la carpeta «Compartido». En Google Drive, en la vista de lista los elementos compartidos llevan junto al nombre un ícono de dos personas; si no lo ves, abre tus carpetas más usadas.
3. Pulsa con el botón derecho en un archivo compartido y elige «Compartir» (o «Administrar acceso»). Mira la línea de acceso general: si dice «Cualquier persona que tenga el enlace», cualquiera con la dirección puede abrirlo.
4. Cambia lo que ya no haga falta: restringe el acceso a personas concretas, o quita a quien ya no tiene por qué verlo. Anota cuántos archivos tenían enlace abierto.

**Qué observar:** cuántos de tus archivos estaban abiertos a «cualquiera con el enlace» y cuántos recordabas. Los menús cambian según la versión: si no encuentras uno, busca «Compartir» o «Administrar acceso» en el menú del archivo. Es la revisión que el capítulo 14 pide hacer cada mes en la clínica.

> **Un caso real.** Un patrón que se repite en muchos operadores y empresas de la región: alguien comparte una carpeta con «cualquiera con el enlace» para resolver un apuro («que el médico vea las fotos desde casa», «que el proveedor baje el archivo»), y el permiso queda abierto meses. Más tarde alguien ajeno, a veces un investigador de seguridad y a veces un delincuente, encuentra el enlace. No hubo ataque ingenioso: solo una puerta sin cerradura. Es el origen de la brecha de la clínica que sigue el capítulo 14.

## Lo que te llevas

El dato más seguro es el que no se recogió, y el segundo más seguro es el que ya se borró. Antes de pedir un dato, pregunta para qué sirve; antes de guardarlo, hasta cuándo; antes de dar acceso, quién lo necesita de verdad. Protege con cerraduras lo que quede, pero empieza por recoger, guardar y compartir menos.

## Pruébate

### Pruébate

- **¿Qué son los principios «por defecto» y «desde el diseño», y en qué se diferencian?**
  Respuesta: «Desde el diseño» es pensar en la privacidad al planear el sistema; «por defecto» es que, si nadie cambia nada, el dato ya está protegido (perfil cerrado, solo lo necesario).
- **El formulario de citas pide estado civil y profesión. ¿Qué pregunta lo deja fuera?**
  Respuesta: ¿Qué pasaría si no lo pidiéramos? No pasa nada: para dar una cita no hacen falta, así que sobran.
- **¿Por qué no basta con «borrar cuanto antes» todos los datos?**
  Respuesta: Porque la ley a veces obliga a conservar (la historia clínica, la facturación); por eso hay un plazo por tipo de dato, con su razón.
- **¿En qué nivel clasificarías la nómina de la clínica y qué cambia al enviarla?**
  Respuesta: Restringida: se envía cifrada, con la clave por otro canal, y solo la ve quien la necesita.
- **¿Para qué sirve el registro de accesos y qué dato de la clínica lo necesita más?**
  Respuesta: Para ver quién abrió qué y cuándo; lo necesitan sobre todo las historias clínicas, para detectar a quien mira lo que no debía.
- **¿Por qué un registro técnico (*log*) con cédulas es un problema aunque la base de datos esté bien protegida?**
  Respuesta: Porque lo leen más personas y se guarda en más sitios sin las mismas protecciones; hay que anotar códigos internos, no datos personales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los «patrones de diseño de privacidad» (*privacy design patterns*) y qué ejemplos propone el sitio de Privacy Patterns?
   Pista: busca «privacypatterns.org».
2. ¿Qué es la «privacidad por defecto» en un teléfono y cómo cambió el permiso de ubicación aproximada en los últimos años?
   Pista: busca «ubicación aproximada permiso Android iOS».
3. ¿Qué diferencia hay entre una evaluación de impacto de privacidad (EIPD) y una evaluación de riesgos de seguridad?
   Pista: busca «DPIA versus security risk assessment».
4. ¿Cómo funciona el acceso «rompe el cristal» (*break-glass*) en los sistemas de salud y qué registra?
   Pista: busca «break the glass acceso historia clínica».
5. ¿Qué dice la norma de tu país sobre cuánto tiempo hay que guardar una historia clínica?
   Pista: busca el nombre de tu país junto a «conservación historia clínica años norma».

## Para saber más

### Para saber más

- [Privacy by Design: The 7 Foundational Principles (Cavoukian)](https://iapp.org/media/pdf/resource_center/pbd_implement_7found_principles.pdf) · el texto original de los siete principios, en inglés
- [Guía de privacidad desde el diseño (AEPD)](https://www.aepd.es/guias/guia-privacidad-desde-diseno.pdf) · la guía de la autoridad española, en español
- [Directrices 4/2019 del CEPD sobre el artículo 25](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-42019-article-25-data-protection-design-and_en) · cómo interpreta la autoridad europea la protección desde el diseño y por defecto, en inglés
- [Reglamento (UE) 2016/679 en el BOE](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) · el texto del RGPD en español (arts. 5, 25, 30 y 35)
