---
titulo: "Cuando los datos se escapan: brechas y respuesta"
curso: "Protección de datos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuando los datos se escapan: brechas y respuesta

*Tarde o temprano, a toda organización se le escapan datos: un correo al destinatario equivocado, un portátil perdido, una carpeta compartida con el enlace abierto. Lo que distingue a una buena organización no es que nunca le pase, sino lo que hace en las primeras horas. Este capítulo explica qué es una brecha, cómo ocurren las más comunes, qué se hace en el orden correcto (contener, evaluar, documentar), a quién y cuándo se avisa, y qué aprendieron Equifax y Cambridge Analytica. Cierra con el caso integrador del curso: la clínica descubre que la agenda de sus 3.200 pacientes estuvo publicada un mes, y lo seguimos desde la llamada de un paciente hasta el informe final.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es una brecha: confidencialidad, integridad y disponibilidad

Una **brecha de datos** (*data breach*) o, en el lenguaje del RGPD (el Reglamento General de Protección de Datos europeo, del capítulo 11), una **violación de la seguridad de los datos personales** (art. 4, apartado 12) es cualquier incidente que causa la **destrucción, pérdida, alteración, comunicación o acceso no autorizados** a datos personales, sea por accidente o a propósito. Fíjate en dos cosas. Primero, no hace falta un atacante: un empleado que manda un correo a quien no debía provoca una brecha. Segundo, no solo se trata de que alguien **lea** lo que no debía: también cuenta que el dato se **cambie** o que **desaparezca**.

Por eso la seguridad de la información se mira con tres ojos, que se conocen por sus siglas en inglés, **CIA**: confidencialidad, integridad y disponibilidad.

> **Imagínalo así.** El archivo de historias clínicas de la clínica es como una caja fuerte con un cuaderno dentro. **Confidencialidad**: solo la abre quien debe (si alguien extraño lee el cuaderno, hay brecha). **Integridad**: lo escrito es lo que se escribió (si alguien cambia en secreto una alergia, hay brecha, y puede ser mortal). **Disponibilidad**: la caja se abre cuando hace falta (si un incendio o un secuestro de los datos la deja inaccesible el día de una emergencia, hay brecha). Las tres se pueden romper sin que se rompa la otra.

*Diagrama: **Los tres tipos de brecha, con ejemplos de la clínica.** Un triángulo con tres vértices. Confidencialidad: alguien no autorizado ve datos (la carpeta de la agenda abierta a cualquiera). Integridad: alguien cambia datos sin permiso (una alergia modificada en una historia clínica). Disponibilidad: los datos dejan de estar disponibles (un *ransomware*, un programa malicioso que cifra los archivos y pide un pago por la llave, cifra la agenda un lunes de consulta). El RGPD cuenta las tres como brecha.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-diagrama-1))

## Cómo ocurren: el correo equivocado, el portátil perdido, el *phishing* y el *ransomware*

La imagen del hacker encapuchado es poco representativa. Casi todas las brechas vienen de cuatro puertas que ya conoces del curso, más una quinta que se olvida:

1. **El error humano.** Un correo al destinatario equivocado, una lista de pacientes puesta en «Para» en lugar de «CCO» (copia oculta), una planilla adjunta que no era. Es una de las causas más frecuentes en los informes de las autoridades. Los errores se reducen con diseño (el capítulo 12): confirmación antes de enviar, cifrado de lo restringido, copias ocultas por defecto.
2. **El dispositivo perdido o robado.** Un portátil olvidado en el taxi, un teléfono con la agenda. Perderlo sigue siendo un incidente que se **documenta**, y rompe la disponibilidad si no hay copia de lo que tenía. Pero si el disco está cifrado de forma sólida (capítulo 5) y la llave no está comprometida, el ladrón se lleva una caja que no puede abrir, y normalmente no hay que avisar a las personas (RGPD, art. 34, apartado 3, letra a) ni, si el riesgo es improbable, a la autoridad (art. 33). Es el caso en que cifrar cambia la obligación de avisar.
3. **El *phishing* y el fraude.** Alguien entrega su clave en un sitio falso o hace una transferencia al «jefe» (capítulo 8). Con la cuenta ajena, el atacante entra como si fuera esa persona.
4. **El *ransomware*.** El programa del esquema anterior: cifra los archivos de la organización y pide un pago por la llave. Rompe la **disponibilidad** y, muchas veces, también la confidencialidad: los atacantes suelen copiar los datos antes de cifrarlos y amenazan con publicarlos.
5. **El permiso abierto.** Una carpeta compartida con «cualquiera con el enlace», un servicio en la nube mal configurado, una base de datos sin contraseña. No hay ataque ingenioso: la puerta estaba sin cerradura, y un buscador, un investigador o un delincuente la encuentra. Es la brecha de la clínica de este capítulo.

*Diagrama: **Cinco puertas por las que se escapan los datos.** Cinco tarjetas con una flecha hacia «brecha»: error humano (correo equivocado), dispositivo perdido, *phishing*, *ransomware* y permiso abierto. Cada tarjeta indica qué propiedad rompe (confidencialidad, disponibilidad o ambas) y la defensa del curso que la cierra (capítulos 5, 8, 12 y este).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-diagrama-2))

## Las primeras horas: contener, evaluar y documentar

Lo que se hace en las primeras horas decide casi todo, y hay un orden. Tres verbos, en este orden:

**Contener** (*contain*): detener la fuga antes de entenderla del todo. Cerrar el enlace compartido, desconectar el equipo infectado de la red, cambiar la clave de la cuenta comprometida, pedir que se retire lo publicado. Es como cortar el agua en una tubería rota: primero se corta, luego se busca la causa. Un detalle crítico: **antes de borrar o apagar nada, se preserva la evidencia**. Una carpeta borrada a toda prisa se lleva el registro de quién la abrió, y sin ese registro nadie sabrá qué pasó.

**Evaluar** (*assess*): contestar cuatro preguntas. ¿Qué datos eran (qué campos, de qué personas)? ¿Cuántas personas? ¿Desde cuándo y hasta cuándo estuvo expuesto? ¿Quién pudo accederlos (el registro de accesos de la nube o del sistema)? Y de ahí sale lo que decide cómo se avisa: **¿qué riesgo corren las personas?**, que no es lo mismo que el riesgo de la clínica. Se considera qué se puede hacer con los datos (suplantar identidad, estafar, discriminar), qué tan fácil es, qué tan grave y cuántos afectados hay. Una lista de teléfonos y cédulas de 3.200 personas sirve para que un estafador escriba mensajes convincentes: riesgo alto.

**Documentar** (*document*): anotar todo, desde el principio, con hora: qué se supo, cuándo, quién lo supo, qué se hizo y por qué. El RGPD obliga a documentar **toda** brecha, también las que no se avisan (art. 33, apartado 5). La razón es práctica: la hora del conocimiento marca el reloj del aviso, y la autoridad pedirá ver cómo se decidió.

*Diagrama: **La respuesta a una brecha, con su reloj de 72 horas.** Una línea de tiempo de 72 horas empieza en el momento en que la clínica tiene conocimiento (T0). Primeras horas: contener (cerrar la fuga y preservar la evidencia), evaluar (qué datos, cuántas personas, desde cuándo, qué riesgo) y documentar (todo con su hora). Antes de las 72 horas: avisar a la autoridad. Si el riesgo para las personas es alto: avisar también a las personas, sin demora. Al final: informe y lecciones. Si no se llega a avisar dentro de las 72 horas, el aviso explica el retraso.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-diagrama-3))

## Avisar: a la autoridad (72 horas en el RGPD) y a las personas afectadas

Hay dos avisos distintos, con reglas distintas, y es común confundirlos. Todo lo que sigue es del RGPD, como referencia: otras leyes tienen otros plazos, y esto no es asesoría legal.

**Aviso a la autoridad de protección de datos** (art. 33). El responsable debe notificar a la autoridad **sin dilación indebida y, de ser posible, a más tardar 72 horas después de haber tenido constancia** de la brecha, salvo que sea improbable que suponga un riesgo para los derechos y libertades de las personas. Si no llega a tiempo, el aviso debe explicar el motivo del retraso. Si todavía no se sabe todo, se puede avisar **por fases**: primero lo que se sabe y después el resto. El aviso debe incluir: la naturaleza de la brecha (con las categorías y el número aproximado de personas y de registros), el contacto del delegado de protección de datos, las posibles consecuencias y las medidas tomadas o propuestas. Y si quien sufre la brecha es un **encargado** (el estudio contable, el proveedor de la nube), debe avisar al responsable **sin dilación**, y el responsable es quien avisa a la autoridad.

**Aviso a las personas afectadas** (art. 34). Solo cuando es **probable un riesgo alto** para ellas. Se les avisa **sin dilación indebida**, con un lenguaje claro y sencillo, y diciendo qué pasó, a quién consultar, qué consecuencias puede haber y qué se hizo; y casi siempre, qué pueden hacer ellas para protegerse (cambiar una clave, desconfiar de un mensaje). Hay excepciones: si los datos estaban **cifrados** de forma que nadie puede leerlos, si el responsable tomó después medidas que eliminan el riesgo alto, o si avisar uno por uno exigiría un esfuerzo desproporcionado (entonces se hace un comunicado público).

El incumplimiento se sanciona. Las obligaciones de los artículos 25 a 39 (que incluyen estos avisos) están sujetas a multas de **hasta 10 millones de euros o el 2 % de la facturación mundial**, y la violación de los principios básicos (capítulo 9) y de los derechos (capítulo 10), de **hasta 20 millones o el 4 %** (art. 83). En ambos casos el tope es **la cifra que sea mayor** entre el monto fijo y el porcentaje. En otros países, los plazos y los montos son otros. Dos ejemplos, para que veas la variedad (comprueba siempre el texto vigente): en Brasil, la autoridad (la ANPD, *Autoridade Nacional de Proteção de Dados*) fijó en 2024 un plazo de **tres días hábiles** para comunicar un incidente que pueda causar riesgo o daño relevante; en Colombia, según la Superintendencia de Industria y Comercio, los incidentes de seguridad se reportan al Registro Nacional de Bases de Datos en **15 días hábiles**. En Estados Unidos, la norma de notificación de brechas de la ley de salud (HIPAA, *Health Insurance Portability and Accountability Act*) pide avisar a las personas sin demora injustificada y a más tardar a los **60 días**.

*Diagrama: **Dos avisos, dos reglas.** Dos columnas. A la autoridad (art. 33): cuándo, sin dilación y de ser posible en 72 horas; a quién, la autoridad de protección de datos; cuándo no hace falta, si es improbable que haya riesgo; qué lleva, naturaleza, número de personas, contacto del delegado, consecuencias y medidas. A las personas (art. 34): cuándo, sin dilación y solo si el riesgo es alto; a quién, a cada persona afectada (o comunicado público); cuándo no hace falta, si los datos estaban cifrados o el riesgo ya no existe; qué lleva, lo mismo en lenguaje claro y qué puede hacer cada persona.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-diagrama-4))

## Casos públicos: Equifax (2017) y Cambridge Analytica (2018)

> **Un caso real.** **Equifax (2017).** Equifax, una de las tres grandes agencias de crédito de Estados Unidos, sufrió entre mayo y julio de 2017 el robo de datos de unos **147 millones de personas**: nombres, números de seguro social, fechas de nacimiento y direcciones, entre otros. Los atacantes entraron por una vulnerabilidad conocida en un componente de software (Apache Struts) cuya corrección ya estaba disponible meses antes, y que la empresa no había aplicado. La brecha se descubrió a finales de julio y se anunció el 7 de septiembre de 2017. En julio de 2019, Equifax acordó pagar al menos **575 millones de dólares**, hasta 700, en un acuerdo con la Comisión Federal de Comercio (FTC, *Federal Trade Commission*), la Oficina de Protección Financiera del Consumidor (CFPB, *Consumer Financial Protection Bureau*) y los estados. Lecciones: **actualizar a tiempo**, saber qué sistemas se tienen y dividir la red para que un acceso no abra todo. Y que una empresa de datos de millones de personas acumula un riesgo a la medida de lo que guarda.

> **Un caso real.** **Cambridge Analytica (2018).** Aquí nadie «entró» a ningún sistema. En 2014, una aplicación de pruebas de personalidad en Facebook recogió, además de los datos de quienes la instalaron, los de sus **amigos**, que nunca habían dado su permiso. Esos datos se pasaron a la consultora Cambridge Analytica, contra las reglas de la propia plataforma. En marzo de 2018, la prensa lo reveló, y Facebook estimó que los datos de **hasta 87 millones de personas** se habían compartido de forma inadecuada. En julio de 2019, la FTC anunció (24 de julio) que Facebook acordó pagar **5.000 millones de dólares**, por violar la orden que la propia FTC le había impuesto en 2012; un tribunal federal aprobó el acuerdo en 2020. Lección: una brecha puede ser un **uso más allá de lo permitido**, no solo un robo. Esa es la finalidad del capítulo 9: los datos se dieron para una cosa y se usaron para otra.

Los dos casos muestran la misma regla desde ángulos distintos: la mayor parte del daño de una brecha no ocurre en el momento de la fuga, sino en **cómo se maneja después**: cuánto tarda en descubrirse, qué se dice y a quién, y qué se arregla para que no se repita. La respuesta técnica a incidentes (aislar equipos, analizar registros, buscar al intruso) se estudia en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/12-deteccion-y-respuesta.html); este capítulo se queda con las decisiones que toma una organización, y con las personas afectadas.

## Caso integrador: una filtración en la clínica, de la primera alerta al informe final

Lo que sigue es el caso con el que cierra el curso. Reúne casi todo lo anterior: una carpeta abierta (capítulo 12), un SMS (mensaje de texto, *short message service*) falso (capítulo 8), datos personales de 3.200 pacientes (capítulo 1), un técnico externo (capítulo 9), un registro de accesos, un plazo legal y un aviso a los pacientes.

**Cómo empezó.** El martes 3 de noviembre de 2026, el técnico de sistemas, que es externo y trabaja por horas, creó en la nube de la clínica una carpeta compartida con «cualquiera con el enlace» y subió una exportación de la agenda (`agenda-export-2026-11-03.csv`) para hacer una prueba. Tenía a los **3.200 pacientes**, con nombre, cédula, teléfono, correo, fecha de nacimiento y la fecha y el servicio de su última cita. **Sin diagnósticos.** Terminó la prueba y nadie cerró la carpeta.

*Diagrama: **La brecha de la clínica, del 3 de noviembre al 18 de diciembre de 2026.** Una línea de tiempo con los hitos: martes 3-11, la carpeta se comparte con «cualquiera con el enlace»; viernes 20-11, el registro de accesos muestra 41 aperturas desde esta fecha; lunes 7-12 a las 09:40, un paciente llama por un SMS falso y otro encuentra el archivo en un foro; 10:15, contención (se quita el enlace); 10:30 a 14:00, evaluación; 14:00, el delegado abre el expediente; martes 8-12, aviso a la autoridad y a los 3.200 pacientes; jueves 10-12 a las 09:40, límite de las 72 horas; viernes 18-12, informe final.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-diagrama-5))

**Lunes 7 de diciembre, 09:40.** Un paciente llama a la recepción: recibió un SMS «de la clínica» con su nombre y la fecha de su última cita, que le pide pagar una «multa por inasistencia» de 12,50 USD en un enlace. Es un *smishing* (capítulo 8) y el mensaje lleva datos reales. Casi a la vez, otro paciente avisa que encontró un archivo con los datos de muchos pacientes publicado en un foro. A las 09:40 la clínica **tiene conocimiento** del incidente: el reloj de 72 horas empieza aquí. Si se aplica el RGPD, vence el **jueves 10 de diciembre a las 09:40**. (Las directrices del Comité Europeo de Protección de Datos hablan de «certeza razonable» de que ocurrió un incidente con datos personales; una llamada con un SMS falso y un archivo publicado ya la da.)

**10:15, contención.** Joaquín Ferrer, el administrador, y el técnico encuentran la carpeta y quitan el enlace público. **Antes de borrar nada**, guardan el registro de accesos de la nube.

**10:30 a 14:00, evaluación.** Responden las cuatro preguntas. ¿Qué datos? Nombre, cédula, teléfono, correo, fecha de nacimiento y fecha y servicio de la última cita. Aunque no hay diagnósticos, el servicio de la última cita («Vacunación», «Consulta general») dice que la persona fue atendida: puede considerarse un dato relativo a la salud y se trata con cuidado. ¿Cuántas personas? 3.200. ¿Desde cuándo? Desde el 3 de noviembre (34 días con el enlace abierto). ¿Quién accedió? El registro dice que el enlace se abrió **41 veces desde el 20 de noviembre**, desde direcciones que la clínica no conoce. Con eso, la conclusión: no se puede descartar que haya copias circulando, ya hay un fraude en marcha y los datos sirven para suplantar la identidad de 3.200 personas. **Riesgo alto.**

**14:00, el delegado.** El delegado de protección de datos abre el expediente (el registro de brechas, art. 33.5), recibe la cronología y asume la comunicación con la autoridad.

**Martes 8 de diciembre, los avisos.** Dentro del plazo y con más de un día de margen, Joaquín, como responsable, avisa a la autoridad, por fases: lo que se sabe y lo que falta. El mismo día se avisa a los 3.200 pacientes, por correo y por SMS, **sin enlaces** (sería idéntico al ataque) y con un teléfono para consultas.

**Viernes 18 de diciembre, el informe final.** La clínica cierra el expediente con las lecciones: borrar toda exportación de prueba y usar datos de prueba falsos (capítulo 12), prohibir los enlaces abiertos en la nube de la clínica (solo se comparte con personas con nombre), revisar los accesos de la nube cada mes, y repasar con todo el personal cómo detectar un SMS falso.

> **Laboratorio interactivo: Simulacro de brecha: la clínica descubre su base de pacientes en un foro; toma decisiones contra el reloj y mira las consecuencias de cada una**
>
> Es lunes 7 de diciembre, 09:40: el reloj de 72 horas corre. En cada paso eliges entre tres opciones (por ejemplo, qué hacer con la carpeta: borrarla de inmediato, quitar el enlace y guardar el registro, o esperar a mañana) y ves la consecuencia: cuánto tiempo gastas, qué quedó establecido y cómo se mueve el reloj. Al final, el laboratorio compara tu camino con el que siguió la clínica: aviso a la autoridad el martes 8-12, dentro del plazo, y aviso a los pacientes sin enlaces. Reinicia y prueba otro camino.
>
> Los plazos son los del RGPD como referencia (art. 33): 72 horas desde que la clínica tuvo conocimiento, a las 09:40 del lunes 7-12-2026, hasta el jueves 10-12-2026 a las 09:40. No es asesoría legal y otras leyes tienen otros plazos. Los tiempos de cada decisión son aproximados, pero respetan el caso real de la clínica: contener a las 10:15, evaluar hasta las 14:00 y avisar el martes 8-12.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-lab-1

El aviso a los pacientes es el que más se hace mal: un correo que parece otro *phishing*, que minimiza o que habla como un abogado. Un buen aviso tiene seis partes, que son las que pide el artículo 34 y la buena práctica: **qué pasó, qué datos, qué puede pasar, qué hicimos, qué debes hacer tú, y a quién llamar**. Y está escrito para alguien que no sabe nada de seguridad.

> **Laboratorio interactivo: Redacta el aviso a los pacientes con una plantilla guiada y compáralo con un aviso que confunde**
>
> Armas el aviso de la clínica eligiendo, para cada una de las seis partes, entre tres redacciones: una clara, una que minimiza o culpa a otro y una que confunde con jerga o con un enlace. El aviso se arma en vivo en el panel y una lista de verificación marca qué partes cumplen. Después, cambia a «Un aviso que confunde» y mira, anotado frase por frase, qué hace mal.
>
> Las seis partes son las que pide el artículo 34 del RGPD y la buena práctica: qué pasó, qué datos, qué puede pasar, qué se hizo, qué debe hacer la persona y a quién consultar. El aviso va por correo y por SMS, sin enlaces. Las direcciones y fechas son las del caso ficticio de la clínica.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html#14-lab-2

### Práctica (en el navegador): Busca la autoridad de protección de datos de tu país y lee qué pide al notificar una brecha

Vas a leer una página oficial y no a enviar nada. El objetivo es que sepas dónde se avisa de una brecha en tu país y qué se exige antes de que te toque.

1. Busca el nombre de la autoridad de tu país con la lista de miembros de la Asamblea Global de Privacidad (`globalprivacyassembly.org/participation-in-the-assembly/members/`) o, en Europa, la del Comité Europeo de Protección de Datos (`edpb.europa.eu/about-edpb/about-edpb/members_en`). En Iberoamérica, la Red Iberoamericana de Protección de Datos (`redipd.org`) enlaza a las autoridades de cada país.
2. Entra al sitio de la autoridad y busca «brecha», «violación de seguridad» o «incidente de seguridad».
3. Lee la página sobre cómo y cuándo notificar y anota tres cosas: el plazo, qué datos debe incluir el aviso y si hay un formulario.
4. Si tu país no tiene una autoridad o ley general, anótalo y busca si alguna norma sectorial (salud, banca, telecomunicaciones) exige avisar.

**Qué observar:** en cuánto tiempo hay que avisar y qué datos pide el aviso, y si coincide con las 72 horas del RGPD o con otro plazo. Cada país es distinto y las páginas cambian: confirma siempre en el sitio oficial. Compara lo que encuentres con los seis elementos del aviso a los pacientes del laboratorio.

## Lo que te llevas

Una brecha se maneja mejor con un plan escrito antes: contener sin borrar la evidencia, evaluar qué datos y qué riesgo corren las personas, avisar a la autoridad a tiempo y a las personas con palabras claras, y aprender para que no se repita. Nadie está libre de que se le escapen datos; lo que cuenta es la hora a la que se actuó.

## Pruébate

### Pruébate

- **¿Cuáles son las tres propiedades de CIA y qué brecha es cada una?**
  Respuesta: Confidencialidad (alguien no autorizado ve datos), integridad (alguien los cambia) y disponibilidad (dejan de estar disponibles, por ejemplo, por un *ransomware*).
- **¿Por qué se preserva la evidencia antes de borrar la carpeta expuesta?**
  Respuesta: Porque el registro de accesos es lo que dice quién la abrió y cuándo; sin él no se puede evaluar el daño ni demostrar qué se hizo.
- **¿Cuándo empieza a correr el plazo de 72 horas del RGPD?**
  Respuesta: Desde que la organización tuvo conocimiento de la brecha (en el caso de la clínica, a las 09:40 del lunes), no desde que se produjo ni desde que se terminó de investigar.
- **¿Se avisa siempre a las personas afectadas?**
  Respuesta: No: solo cuando hay probabilidad de riesgo alto, y hay excepciones, como que los datos estuvieran cifrados.
- **¿Por qué el aviso a los pacientes de la clínica no lleva enlaces?**
  Respuesta: Porque el ataque usa un mensaje falso con un enlace; un aviso real con un enlace se parece al engaño y enseña a hacer clic. Se da un teléfono para consultas.
- **¿Qué fue Cambridge Analytica y por qué cuenta como brecha si nadie entró a un sistema?**
  Respuesta: Datos de hasta 87 millones de personas se compartieron más allá de lo permitido; es un uso indebido de datos, no un robo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dicen las directrices 9/2022 del Comité Europeo de Protección de Datos sobre cuándo se considera que el responsable «tuvo conocimiento» de una brecha?
   Pista: busca «EDPB guidelines 9/2022 personal data breach notification awareness».
2. ¿Qué es un registro de brechas y qué debe contener según el RGPD?
   Pista: busca «art. 33.5 RGPD documentación de brechas».
3. ¿Cómo se evalúa la gravedad de una brecha? ¿Qué factores propone la agencia europea de ciberseguridad (ENISA, *European Union Agency for Cybersecurity*)?
   Pista: busca «ENISA recommendations for a methodology of the assessment of severity of personal data breaches».
4. ¿Qué es el *doxing* y cómo se relaciona con las brechas de datos?
   Pista: busca «doxing qué es».
5. ¿Qué debe hacer una organización si un encargado (un proveedor) sufre una brecha con los datos que la organización le confió?
   Pista: busca «art. 33.2 RGPD encargado notifica sin dilación».

## Para saber más

### Para saber más

- [Directrices 9/2022 del CEPD sobre la notificación de brechas de datos personales](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-92022-personal-data-breach-notification-under_en) · cómo interpretan las autoridades europeas el plazo, el riesgo y el contenido del aviso, en inglés
- [Guía para la gestión y notificación de brechas de seguridad (AEPD)](https://www.aepd.es/guias/guia-brechas-seguridad.pdf) · la guía de la autoridad española, en español
- [Reglamento (UE) 2016/679 en el BOE](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) · el texto del RGPD en español (arts. 4.12, 33, 34 y 83)
- [Informe del Congreso de EE. UU. sobre la brecha de Equifax (2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf) · cómo ocurrió la brecha de 2017, en inglés
- [Facebook (2018): «An Update on Our Plans to Restrict Data Access on Facebook»](https://about.fb.com/news/2018/04/restricting-data-access/) · donde la empresa estimó hasta 87 millones de personas, en inglés
