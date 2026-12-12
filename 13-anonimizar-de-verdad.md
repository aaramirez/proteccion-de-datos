---
titulo: "Anonimizar de verdad: seudónimos, k-anonimato y privacidad diferencial"
curso: "Protección de datos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Anonimizar de verdad: seudónimos, k-anonimato y privacidad diferencial

*La clínica quiere compartir con una universidad una tabla de sus pacientes para estudiar enfermedades por edad y por barrio. Le quita los nombres y la llama «anónima». Este capítulo, el más técnico del curso, muestra por qué eso no basta: cruzas esa tabla con un padrón público y 14 de 20 pacientes recuperan su nombre. Luego aprendes las técnicas que sí protegen: generalizar hasta que cada persona se confunda con al menos otras cuatro (k-anonimato), ver dónde falla esa idea (l-diversidad) y agregar ruido medido para que ninguna persona cambie el resultado (privacidad diferencial, con el parámetro ε). Cada idea va primero con un dibujo y un ejemplo, y después con su fórmula corta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html.

El material de Computación está en proceso de curado: puede tener errores.

## Seudonimizar no es anonimizar: el dato sigue siendo personal

Compartir datos tiene mucho valor: una universidad puede descubrir que cierta enfermedad se concentra en un barrio, o un ministerio puede planear dónde abrir un consultorio. Pero los datos de salud de una persona no se regalan. La salida que casi todo el mundo imagina es «le quito el nombre y listo». Este capítulo explica por qué esa salida no funciona, y qué hay que hacer en cambio.

Conviene empezar por separar dos palabras que se confunden. **Seudonimizar** (*pseudonymise*) es reemplazar lo que identifica directamente (el nombre, la cédula) por un código: donde decía «Rosalba Quintero» ahora dice `P-0042`. Quien guarda la tabla de equivalencias entre códigos y nombres puede volver atrás. **Anonimizar** (*anonymise*) es lograr que **nadie** pueda volver a la persona, ni con esa tabla ni cruzando los datos con otras fuentes. La primera es una medida de seguridad útil; la segunda es un estado casi imposible de alcanzar a medias.

> **Imagínalo así.** Un baile de máscaras. Si todos llevan antifaz, nadie sabe quién es quién... hasta que alguien se fija en la estatura, en el traje, en cómo camina, en con quién llegó. El antifaz oculta el nombre, no a la persona. Los datos seudonimizados son el baile de máscaras: el código tapa el nombre, pero la edad, el barrio y el sexo siguen señalando a alguien.

La ley hace la misma distinción. El RGPD (Reglamento General de Protección de Datos, del capítulo 11) define la seudonimización en el artículo 4, apartado 5, y aclara en el Considerando 26 que los datos seudonimizados **siguen siendo datos personales**: se les aplican todas las reglas del curso. Solo los datos anónimos, aquellos de los que ya no es posible identificar a nadie con medios razonablemente probables, quedan fuera. Pero «razonablemente probables» incluye cruzar con otras fuentes que existan hoy y que puedan existir mañana.

Hay una trampa parecida con los **hashes** del capítulo 3. Reemplazar la cédula por su huella SHA-256 parece anónimo, porque la huella no se puede invertir. Pero una cédula de 10 dígitos admite como mucho diez mil millones de valores: un atacante calcula la huella de todos y compara, y con un hash rápido una tarjeta gráfica lo hace en segundos (las velocidades del capítulo 6). Una huella de un dato con pocas posibilidades es un seudónimo débil, no un anonimato.

Para pensar con orden conviene clasificar las columnas de una tabla en tres grupos:

- **Identificadores directos**: apuntan a una persona por sí solos (nombre, cédula, correo, teléfono). Se quitan o se sustituyen siempre.
- **Cuasi-identificadores** (*quasi-identifiers*): no identifican solos, pero **juntos** sí (edad, código postal, sexo, profesión). Es el grupo traicionero.
- **Atributos sensibles**: lo que se quiere estudiar y proteger (el diagnóstico).

*Diagrama: **Cruzar dos tablas.** A la izquierda, la tabla «anónima» de la clínica (edad, código postal, sexo y diagnóstico, sin nombre). A la derecha, un padrón público (nombre, edad, código postal y sexo). Donde una fila de la izquierda coincide en los tres campos con una sola fila de la derecha, el cruce le pone nombre al diagnóstico. Donde coinciden dos personas, el cruce no puede decidir: esa fila se salva por ahora.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-diagrama-1))

> **Laboratorio interactivo: Reidentifica a un paciente: una tabla «anónima» de la clínica cruzada con un padrón público; mira cuántos quedan identificados**
>
> Hay dos tablas: 20 pacientes sin nombre (edad, código postal de 5 dígitos, sexo y diagnóstico) y un padrón público de 29 vecinos con nombre, edad, código postal y sexo. Marca con qué campos cruzas. Con los tres a la vez (edad, código postal y sexo), 14 de los 20 pacientes quedan identificados: su combinación aparece una sola vez en el padrón y el diagnóstico recibe un nombre. Los 6 restantes comparten su combinación con otra persona del padrón, y el cruce no puede decidir entre ellas. Cruza solo con el sexo, o solo con la edad, y prácticamente nadie queda identificado: son los **tres juntos** los que identifican. Pulsa una fila para ver a quién apunta.
>
> Todos los nombres y datos son inventados. Una fila queda «identificada» cuando su combinación de campos aparece exactamente una vez en el padrón: ahí el diagnóstico recibe un nombre. Pulsa el número de una fila de la tabla de la clínica para ver con quién coincide (se pintan en azul las filas del padrón que coinciden). Las filas en naranja son las identificadas. Fíjate en que el sexo solo, o la edad solo, casi no identifican: es la combinación la que lo hace.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-lab-1

## Reidentificaciones famosas: el gobernador de Massachusetts (Sweeney, 1997) y el Premio Netflix (2008)

La idea de que unos pocos datos corrientes identifican no es teoría. En 1997, **Latanya Sweeney**, entonces estudiante de posgrado en el MIT, hizo la demostración que cambió la conversación. La Comisión de Seguros de Grupo (GIC, *Group Insurance Commission*) de Massachusetts había publicado, para investigación, los registros hospitalarios de los empleados del estado, sin nombres, direcciones ni números de seguro social: «anónimos». Sweeney consiguió la lista de votantes de Cambridge (la ciudad donde vivía el gobernador William Weld), que traía nombre, dirección, fecha de nacimiento, sexo y código postal, y cruzó las dos tablas. En su artículo de 2002 cuenta que seis personas tenían la fecha de nacimiento del gobernador, tres de ellas eran hombres y solo una vivía en su código postal. Su historial médico estaba en el archivo «anónimo».

*Diagrama: **Cómo se encontró al gobernador, en tres filtros.** De todos los votantes de Cambridge, seis tenían su fecha de nacimiento; al exigir también el sexo quedan tres; al exigir el código postal, queda uno. Cada dato es inofensivo; los tres juntos son una huella. Es el mismo embudo del laboratorio de la sección anterior.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-diagrama-2))

Años más tarde, Sweeney midió cuánta gente podía ser identificada así. Con datos del censo de Estados Unidos de 1990, mostró que **el 87 %** de la población (216 millones de 248 millones) era única en la combinación de **fecha de nacimiento completa, sexo y código postal de 5 dígitos** («Simple Demographics Often Identify People Uniquely», Carnegie Mellon, 2000). Es la cifra que abre el curso: con tres datos, casi todos somos «únicos».

El segundo caso muestra que no hace falta un nombre en ninguna tabla. En 2006 Netflix publicó, para un concurso de recomendación de películas, las calificaciones de unos 500.000 suscriptores, sin nombres: solo códigos. En 2008, **Arvind Narayanan y Vitaly Shmatikov** (Universidad de Texas) demostraron que quien conociera **un poco** de las calificaciones de alguien (por ejemplo, las que había publicado en IMDb, un sitio público de reseñas) podía encontrar su registro en el conjunto y descubrir todo lo demás que había calificado, incluidas películas que revelaban opiniones políticas o su orientación sexual. El método toleraba errores en lo que el atacante sabía: no hacía falta coincidir exactamente. Según el propio anuncio de Netflix en 2010, la empresa canceló la segunda edición del concurso, en parte por preocupaciones de privacidad.

Dos lecciones. Una: los datos de **comportamiento** (qué ves, qué compras, adónde vas) son tan identificadores como los demográficos, porque cada persona deja un patrón único. Otra: la identificación no depende de lo que tú sabes hoy, sino de **qué otras tablas existen**. Cada fuente nueva que se publica o se filtra hace «menos anónimas» a todas las anteriores.

## Generalizar y suprimir: el k-anonimato y sus límites (l-diversidad)

Si el problema es que la combinación de cuasi-identificadores es única, la solución parece clara: **hacerla menos única**. Eso es el **k-anonimato** (*k-anonymity*), propuesto por Pierangela Samarati y Latanya Sweeney (1998) y desarrollado por Sweeney (2002). Una tabla es k-anónima si cada combinación de cuasi-identificadores aparece **en al menos k filas**. Con $k = 5$, cada persona se confunde con al menos otras cuatro que tienen exactamente los mismos datos visibles, y quien intente identificarla tiene, a lo sumo, una probabilidad de $1/k = 20\,\%$ de acertar. Dicho con una fórmula, para cada fila $r$ de la tabla:

$$
|\{\, r' : q(r') = q(r) \,\}| \;\ge\; k,
$$

donde $q(r)$ es el conjunto de cuasi-identificadores de la fila. Lo que dice, en palabras: en cualquier fila que mires, hay al menos $k$ filas (contándola a ella) que se ven idénticas.

Dos operaciones logran eso:

- **Generalizar** (*generalise*): hacer menos precisos los datos. La edad exacta, 26, pasa a ser «20 a 29» (una década). El código postal `17031` pasa a ser `170**` (los tres primeros dígitos, una zona más grande).
- **Suprimir** (*suppress*): quitar un valor o una fila entera que no se puede confundir con nadie, por rara.

*Diagrama: **De datos exactos a cuatro grupos de cinco.** A la izquierda, algunas filas con datos exactos (edad, código postal, sexo, diagnóstico). A la derecha, la tabla ya generalizada con las edades en décadas y el código postal en sus tres primeros dígitos: quedan cuatro grupos de cinco personas, k = 5. Dos de los grupos tienen el mismo diagnóstico en las cinco filas: ahí el k-anonimato no basta (l-diversidad = 1).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-diagrama-3))

El costo es que se **pierde información**: un estudio que necesite edades exactas ya no puede hacerse. Siempre hay un equilibrio entre protección (k grande) y utilidad (datos precisos), y el trabajo del anonimizador es encontrar la generalización **mínima** que alcanza el k elegido. Para tablas grandes se usan herramientas: **ARX** es un programa libre y gratuito de la Universidad Técnica de Múnich que busca esa generalización mínima y mide la pérdida de información; ejemplo del mercado, hay más.

> **Laboratorio interactivo: Sube k: generaliza edades y códigos postales hasta llegar a k = 5 y mira cuánta información se pierde**
>
> Tres controles: cuánto generalizar la edad (exacta, rangos de 5 años, décadas, rangos de 20 años o toda), cuántos dígitos del código postal mostrar y si se muestra el sexo. La tabla de la derecha se agrupa sola y se pinta por grupos. Con la edad en décadas y el código postal en sus 3 primeros dígitos se llega a **k = 5**, con cuatro grupos de cinco personas, y la información conservada es del 70 %. Con datos exactos, k = 1 (cada fila es única). Mira que, aun con k = 5, hay grupos donde las cinco personas tienen el mismo diagnóstico.
>
> Cada color es un grupo de filas que se ven idénticas. «Información conservada» es 100 % menos el promedio de lo que generalizaste cada campo (la edad sobre 4 niveles, el código postal sobre 5 y el sexo sobre 1), una medida sencilla pensada para el laboratorio. En la barra de k, el límite es 5. La barra de l muestra el grupo con menos diagnósticos distintos: si vale 1, hay un grupo donde saber que alguien pertenece a él revela su diagnóstico.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-lab-2

El k-anonimato tiene **límites** que conviene conocer:

- **Ataque de homogeneidad** (*homogeneity attack*): si las cinco personas de un grupo tienen el mismo diagnóstico, saber que alguien está en ese grupo basta para saber su diagnóstico, aunque nadie pueda decir cuál de las cinco es. En nuestra tabla pasa en dos grupos: los cinco del grupo de hombres de 20 a 29 años tienen asma, y las cinco mujeres de 40 a 49 años, hipotiroidismo.
- **Conocimiento previo** (*background knowledge attack*): si el atacante sabe que cierta persona no tiene diabetes, la elimina del grupo y las demás probabilidades suben.
- **Muchas columnas**: cuantos más cuasi-identificadores hay, más difícil es agrupar sin destruir los datos; con docenas de columnas, el k-anonimato exige generalizar tanto que no queda nada útil.

La respuesta al primer límite es la **l-diversidad** (*l-diversity*, Machanavajjhala y otros, 2006): además de ser k-anónimo, cada grupo debe tener **al menos $l$ valores distintos** del atributo sensible. En la clínica, un grupo con cinco diagnósticos distintos tiene $l = 5$; uno con asma cinco veces, $l = 1$, y ese no pasa. Una versión más fina, la **t-cercanía** (*t-closeness*), pide que la distribución del atributo sensible en cada grupo se parezca a la de toda la tabla. Pero todas estas técnicas comparten una debilidad: **dependen de qué sabe el atacante**, y eso no se puede acotar. Por eso nació otra idea, que no depende de él.

## Privacidad diferencial: agregar ruido medido para que ninguna persona cambie el resultado

Cambia de enfoque: en vez de transformar la tabla, protege **la respuesta**. Una **estadística** (un promedio, un conteo) se publica con un poco de ruido al azar, y ese ruido se mide para que el resultado sea casi el mismo con una persona o sin ella. Se llama **privacidad diferencial** (*differential privacy*) y la propusieron Cynthia Dwork, Frank McSherry, Kobbi Nissim y Adam Smith en 2006.

> **Imagínalo así.** Piensa en una encuesta sobre algo incómodo, por ejemplo «¿has faltado a la consulta sin avisar?». Cada persona lanza una moneda en secreto. Si sale cara, responde la verdad; si sale sello, lanza otra vez y responde «sí» con cara y «no» con sello. Nadie sabe si cada «sí» es verdad o fue la moneda, así que **cada persona tiene una excusa creíble**. Pero con mil respuestas, la proporción real se puede estimar con bastante precisión, porque el azar de la moneda se conoce y se compensa. Es una variante (la de «respuesta forzada») de la **respuesta aleatorizada** que propuso el estadístico Stanley Warner en 1965, y es el germen de la privacidad diferencial.

La definición formal usa dos conjuntos de datos **vecinos**, $D$ y $D'$, que difieren en una sola persona. Un mecanismo aleatorio $M$ es $\varepsilon$-diferencialmente privado si, para cualquier conjunto $S$ de posibles resultados:

$$
\Pr[M(D) \in S] \;\le\; e^{\varepsilon}\,\Pr[M(D') \in S].
$$

En palabras: la probabilidad de ver cualquier resultado cambia, a lo sumo, en un factor $e^{\varepsilon}$ si una persona entra o sale. Con $\varepsilon$ pequeño, ese factor está cerca de 1, y mirando el resultado es imposible saber si alguien en particular estaba en los datos. Fíjate en lo que **no** promete: no dice que nadie aprenda nada del grupo (que fumar se asocia a cierta enfermedad es un hecho del grupo), sino que **tu participación** no cambia lo que se aprende.

La forma más sencilla de lograrlo es el **mecanismo de Laplace**. Se necesita saber cuánto puede cambiar la estadística si una sola persona cambia sus datos: esa es la **sensibilidad** $\Delta$. Se suma ruido que sigue la **distribución de Laplace** de escala $b$ (una campana con colas más pesadas que la normal, centrada en cero) con

$$
b = \frac{\Delta}{\varepsilon}.
$$

Veámoslo con el ejemplo de la clínica: el promedio de edad de sus 3.200 pacientes. Si las edades están acotadas entre 0 y 100, una persona que cambie su edad de 0 a 100 mueve el promedio, a lo sumo, $\Delta = 100/3\,200 = 0{,}03125$ años. El promedio verdadero es de **41,6 años**. Con $\varepsilon = 1$, la escala es $b = 0{,}03125$: el promedio publicado se aparta del verdadero, en promedio, unos 0,03 años (menos de 12 días). Con $\varepsilon = 0{,}01$, $b = 3{,}125$: el error típico es de unos 3 años, y la protección es mucho mayor.

*Diagrama: **Dos mundos casi iguales.** Tres paneles, uno por cada valor de ε (0,1, 1 y 10). En cada uno, dos curvas de Laplace: el resultado publicado si una persona está en los datos y si no está (separadas por Δ = 0,03125 años). Con ε = 0,1 las curvas se superponen casi por completo: el resultado no delata a nadie, pero tiene mucho ruido. Con ε = 10 las curvas están casi separadas: el resultado es preciso, pero distingue con facilidad un mundo del otro. El factor máximo entre las dos probabilidades es e^ε: 1,1; 2,7 y 22.026.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-diagrama-4))

Hay dos hipótesis escondidas que conviene decir en voz alta. La primera: el rango de edades (0 a 100) debe ser **público y fijo**, no calculado de los datos, porque si no, el rango mismo delataría a alguien. La segunda: la protección vale para **una** publicación. Si publicas muchas estadísticas sobre los mismos datos, los errores se promedian y el ruido se cancela: por eso la garantía se **acumula**. Publicar dos veces con $\varepsilon$ cuesta $2\varepsilon$ en total. Es la idea del presupuesto.

## El presupuesto de privacidad ε: cuánta exactitud se cambia por cuánta protección

El parámetro $\varepsilon$ es el botón entre dos perillas que no se pueden tener al máximo a la vez: **más protección** (menor $\varepsilon$, más ruido, menos exactitud) o **más exactitud** (mayor $\varepsilon$, menos ruido, menos protección). Se le llama **presupuesto de privacidad** (*privacy budget*) porque cada publicación gasta una parte, y cuando se agota, no se publica más sobre esos datos. Para el promedio de edad de la clínica:

| ε | Escala del ruido $b = 0{,}03125/\varepsilon$ | Error típico | Factor $e^{\varepsilon}$ | Lectura |
|---|---|---|---|---|
| 0,01 | 3,125 años | unos 3 años | 1,01 | Protección muy fuerte, dato todavía útil |
| 0,1 | 0,3125 años | unos 4 meses | 1,11 | Fuerte |
| 1 | 0,03125 años | unos 11 días | 2,72 | Valor corriente en la práctica |
| 10 | 0,003125 años | unas 27 horas | 22.026 | Protección muy débil |

El tamaño del grupo importa muchísimo. Con 3.200 pacientes, una persona mueve poco el promedio y se puede proteger sin dañarlo. Si la clínica quisiera publicar el promedio de edad **de un grupo de 32 personas** (los vacunados de un día), $\Delta = 100/32 = 3{,}125$ años y, con $\varepsilon = 1$, el error típico sería de 3 años; con $\varepsilon = 0{,}1$, de 31 años, y el promedio no serviría para nada. Las estadísticas de grupos pequeños son siempre las más caras de proteger. No hay una regla universal para elegir $\varepsilon$: es una decisión de política (cuánta protección se exige y cuánta exactitud se necesita), y quien publica debería decir qué valor usó.

> **Laboratorio interactivo: Mueve ε: el promedio de edad de los pacientes publicado con privacidad diferencial, y cómo cambian el error y la protección**
>
> Un deslizador mueve ε de 0,01 a 10 (en escala logarítmica). Para cada valor, el laboratorio suma al promedio verdadero (41,6 años) un ruido de Laplace de escala 0,03125/ε, con una semilla fija: siempre verás los mismos números. Pulsa «Publicar otra vez» para ver cómo cambia el valor publicado y cuánto presupuesto se gasta. Las curvas de abajo muestran el mundo «con esta persona» y «sin ella»: cuanto más se superponen, más protegida está. Cambia el tamaño del grupo (3.200, 320 o 32) para ver por qué los grupos pequeños cuestan más.
>
> El promedio verdadero de edad es 41,6 años, con edades acotadas de 0 a 100. Una persona puede mover el promedio como mucho Δ = 100/n (con n = 3.200, Δ = 0,03125 años). El ruido es de Laplace con escala b = Δ/ε y la semilla es fija (mulberry32 con la semilla 2026), así que cada publicación numerada da siempre el mismo resultado. Con los tamaños de 320 y 32 pacientes el promedio verdadero se sigue tomando como 41,6 para poder comparar.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html#13-lab-3

## Donde ya se usa: el censo de Estados Unidos de 2020 y las estadísticas de los teléfonos

La privacidad diferencial no es solo teoría de laboratorio. El caso más grande es el **censo de Estados Unidos de 2020**. La oficina del censo comprobó, con pruebas internas, que las tablas publicadas en 2010 permitían reconstruir buena parte de los registros individuales: bastaba combinar miles de tablas publicadas sobre cada manzana. Para 2020 adoptó la privacidad diferencial. En junio de 2021 fijó el presupuesto total de los datos de redistribución de distritos en $\varepsilon = 19{,}61$ (17,14 para los datos de personas y 2,47 para los de viviendas), y lo repartió entre niveles geográficos y tablas con un algoritmo propio llamado TopDown.

> **Un caso real.** El censo de 2020 es el ejemplo de lo que cuesta. Un valor de $\varepsilon$ de 19,61 es alto frente a lo que se recomienda para publicar una sola estadística, pero se aplica a una cantidad enorme de tablas y niveles geográficos. Los usuarios del censo, como los planificadores de pueblos pequeños, advirtieron que el ruido afectaba a los datos de áreas pequeñas y de poblaciones minoritarias, justo donde más importa la exactitud. La oficina publicó datos de demostración con varios valores de ε para que los usuarios compararan. Es una discusión abierta: dónde poner el equilibrio entre privacidad y exactitud es una decisión política tanto como técnica.

En los teléfonos y navegadores se usa la variante **local**: el ruido se añade **en tu dispositivo, antes de enviar nada**, como en la moneda de la encuesta. Así la empresa no ve nunca el dato verdadero de nadie y aun así puede estimar tendencias. Google lo usó desde 2014 en Chrome con una técnica llamada RAPPOR (*Randomized Aggregatable Privacy-Preserving Ordinal Response*) para saber qué configuraciones cambian los usuarios, y Apple describe un sistema parecido para sus estadísticas de uso (por ejemplo, qué emojis se usan más). Para quien quiera programar, hay bibliotecas de código abierto como la **biblioteca de privacidad diferencial de Google** y **OpenDP** (de la Universidad de Harvard y colaboradores), que ya traen el mecanismo de Laplace y la contabilidad del presupuesto.

## Datos sintéticos: promesas y riesgos

Una última idea, popular y a menudo mal entendida: en vez de publicar los datos reales (aunque sean anonimizados), se publican **datos sintéticos** (*synthetic data*): filas inventadas por un modelo que aprendió, de los datos reales, cómo se relacionan la edad, el barrio y los diagnósticos. Si el modelo es bueno, la tabla nueva se parece estadísticamente a la real y **ninguna fila corresponde a una persona real**.

La promesa es atractiva: los investigadores reciben datos que se comportan como los verdaderos, sin el riesgo de buscar a una persona concreta. Pero «sintético» no es lo mismo que «anónimo». Los riesgos son tres:

- **El modelo puede memorizar.** Si aprende demasiado bien un caso raro (un paciente de 105 años con una enfermedad poco común), lo reproduce casi igual, y la fila «inventada» es la de una persona real.
- **Ataques de pertenencia** (*membership inference*): con acceso al modelo o a los datos sintéticos, a veces se puede decir si una persona estuvo en los datos de entrenamiento.
- **Pérdida de lo que el modelo no vio.** Solo aparecen las relaciones que el modelo aprendió; lo inesperado, que es lo que un estudio quiere descubrir, puede perderse.

Por eso los datos sintéticos serios se **combinan con las otras técnicas**: se entrenan con privacidad diferencial y se prueban midiendo cuánto se parece cada fila sintética a alguna real. Hay bibliotecas libres para generarlos (por ejemplo, SDV, *Synthetic Data Vault*), pero la regla es la misma de todo el capítulo: nada se llama anónimo hasta que se intentó reidentificar y no se pudo.

> **En la práctica.** La clínica recibe una solicitud de la universidad. Su delegado de protección de datos propone esta secuencia: (1) quitar nombre, cédula, teléfono y correo; (2) generalizar edad y código postal hasta k = 5 con una herramienta como ARX, y comprobar que ningún grupo tiene un solo diagnóstico; (3) si la universidad solo necesita estadísticas (cuántos casos por zona), publicar esas con privacidad diferencial en lugar de la tabla; (4) firmar un contrato que **prohíba intentar reidentificar** y limite el uso; y (5) guardar en el registro de actividades de tratamiento (capítulo 12) qué se compartió, con quién y con qué técnica. Ninguna técnica sola alcanza; juntas, sí reducen mucho el riesgo.

### Práctica (en el navegador): Calcula tu k en una hoja de cálculo

Vas a repetir, con fórmulas, lo que hace el laboratorio 13-lab-2: contar cuántas personas comparten cada combinación de datos (el k) y subirlo generalizando. Usa Google Sheets o Excel en línea, con una hoja nueva. Los datos son inventados: no uses datos reales.

1. Copia estas 20 filas, con su encabezado, y pégalas en la celda A1 (las cuatro columnas quedan en A, B, C y D, de la fila 1 a la 21). Si al pegar todo queda en una sola columna, usa «Datos > Dividir texto en columnas» (en Excel, «Datos > Texto en columnas»).

```
edad	cp	sexo	diagnostico
26	17031	F	anemia
22	17022	F	migraña
22	17011	F	gastritis
24	17011	F	alergia estacional
21	17012	F	depresión
27	18031	F	migraña
28	18012	F	depresión
22	18031	F	anemia
21	18022	F	gastritis
27	18012	F	lumbalgia
22	17022	M	asma
26	17031	M	asma
21	17031	M	asma
27	17031	M	asma
28	17011	M	asma
46	17022	F	hipotiroidismo
42	17031	F	hipotiroidismo
42	17021	F	hipotiroidismo
42	17031	F	hipotiroidismo
41	17021	F	hipotiroidismo
```

2. En E1 escribe «k» y en E2 esta fórmula, que cuenta cuántas filas tienen la misma edad, código postal y sexo que la fila 2. Arrástrala hasta E21. En Google Sheets en español usa `CONTAR.SI.CONJUNTO` y separa con punto y coma; en inglés es `COUNTIFS` y se separa con comas.

```
=CONTAR.SI.CONJUNTO($A$2:$A$21;A2;$B$2:$B$21;B2;$C$2:$C$21;C2)
=COUNTIFS($A$2:$A$21,A2,$B$2:$B$21,B2,$C$2:$C$21,C2)
```

3. En F1 escribe «k mínimo» y en F2 `=MIN(E2:E21)`. Mira el resultado: es el k de la tabla tal como está.
4. Generaliza. En G1 escribe «década» y en G2 `=ENTERO(A2/10)*10` (en inglés, `=INT(A2/10)*10`). En H1 escribe «zona» y en H2 `=IZQUIERDA(B2;3)` (en inglés, `=LEFT(B2,3)`). Arrastra las dos hasta la fila 21.
5. En I1 escribe «k nuevo» y en I2 la misma cuenta de antes, pero sobre las columnas G, H y C: `=CONTAR.SI.CONJUNTO($G$2:$G$21;G2;$H$2:$H$21;H2;$C$2:$C$21;C2)` (en inglés, `=COUNTIFS($G$2:$G$21,G2,$H$2:$H$21,H2,$C$2:$C$21,C2)`). Arrástrala y calcula el mínimo en J2 con `=MIN(I2:I21)`.
6. Mira la diversidad. En K1 escribe «mismo diagnóstico» y en K2 `=CONTAR.SI.CONJUNTO($G$2:$G$21;G2;$H$2:$H$21;H2;$C$2:$C$21;C2;$D$2:$D$21;D2)` (en inglés, `COUNTIFS` con comas). Arrástrala. Donde K sea igual a I, todo el grupo comparte el mismo diagnóstico.

**Qué observar:** al principio, 18 de las 20 filas tienen k = 1 (el k mínimo es 1): cada una es única por su edad, código postal y sexo. Tras generalizar, el k mínimo es 5, en cuatro grupos de cinco filas. Pero en dos de esos grupos (los cinco hombres de veintitantos y las cinco mujeres de cuarenta y tantos) K también vale 5: las cinco filas tienen el mismo diagnóstico, asma y hipotiroidismo. Su l es 1: son k-anónimos y aun así revelan el diagnóstico de quien esté ahí. Es la razón de la l-diversidad. Si tus números no coinciden, revisa el separador de las fórmulas y que los datos empiecen en A1.

### Práctica (en la terminal): Publica un promedio con ruido de Laplace en tu computador, con Python

Vas a escribir un programa corto que hace lo que hace el laboratorio 13-lab-3 y que no usa ninguna biblioteca. Necesitas Python 3 (si nunca abriste una terminal, mira [Línea de comandos](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html)). Trabaja con datos inventados: no uses datos reales.

Guarda este programa como `ruido.py`. Si no tienes un editor, abre el Bloc de notas (en macOS, TextEdit en modo «texto sin formato»; en Linux, cualquier editor de texto), pega el programa, elige «Guardar como», escribe `ruido.py` entre comillas y en «Tipo» elige «Todos los archivos»: así no queda como `ruido.py.txt`. Guárdalo en una carpeta que puedas abrir con la terminal, como Documentos, y colócate en ella antes de ejecutarlo.

```
import math
import random

verdadero = 41.6            # promedio de edad de los 3.200 pacientes (dato de ejemplo)
n = 3200
sensibilidad = 100 / n      # una persona mueve el promedio, a lo sumo, 100/3200 = 0,03125
azar = random.Random(2026)  # semilla fija: siempre salen los mismos números

def laplace(escala):
    u = azar.random() - 0.5
    return -escala * math.copysign(1, u) * math.log(1 - 2 * abs(u))

for epsilon in (0.01, 0.1, 1, 10):
    escala = sensibilidad / epsilon
    print(f"epsilon={epsilon:<5} escala={escala:.5f} publicado={verdadero + laplace(escala):.3f}")
```

```
# Windows
python ruido.py

# macOS y Linux
python3 ruido.py
```

Después cambia `n = 3200` por `n = 32` y vuelve a ejecutarlo.

**Qué observar:** con `n = 3200` y la semilla 2026, `epsilon=0.01` publica 37.117 (unos 4,5 años por debajo del verdadero, coherente con una escala de 3,125) y con 0.1, 1 y 10 el valor sale entre 41.601 y 41.604. Cuidado con esa coincidencia: es un efecto de esta semilla, que da números al azar muy pequeños, y no la regla. Con `epsilon=0.1` la escala es 0,3125 y el error típico es de unos 0,3 años (unos 4 meses); con 1 es de unos 0,03 años y con 10, de unos 0,003. Cambia la semilla y verás errores de ese tamaño, no siempre tan cercanos a 41,6. Con `n = 32` la escala del ruido es cien veces mayor y con `epsilon=0.01` sale −406.674, una edad imposible: los grupos pequeños se pagan caro. Tu salida debe coincidir con estas cifras, porque la semilla es fija; cambia el número de `Random(2026)` y verás otros valores con la misma escala.

## Lo que te llevas

Anonimizar no es borrar el nombre: es garantizar que nadie pueda volver a la persona, ni cruzando con otros datos. Quitar el nombre es seudonimizar, y el dato sigue siendo personal. El k-anonimato generaliza hasta que cada persona se confunde con otras, la l-diversidad vigila que ese grupo no comparta el mismo diagnóstico, y la privacidad diferencial protege la respuesta con ruido medido por un presupuesto ε. Ninguna técnica sola alcanza, y ningún dato se llama anónimo antes de intentar reidentificarlo.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre seudonimizar y anonimizar, y por qué la ley trata distinto a cada una?**
  Respuesta: Seudonimizar reemplaza identificadores por códigos y quien tiene la tabla puede revertirlo, así que el dato sigue siendo personal; anonimizar hace imposible volver a la persona y por eso queda fuera de la ley.
- **¿Por qué reemplazar la cédula por su hash SHA-256 no anonimiza?**
  Respuesta: Porque hay pocas cédulas posibles: se calcula el hash de todas y se compara.
- **En el laboratorio, ¿por qué cruzar solo por sexo no identifica a nadie y cruzar por edad, código postal y sexo identifica a 14?**
  Respuesta: Porque el sexo tiene solo dos valores y todos se repiten muchas veces; la combinación de los tres campos aparece pocas veces, y en 14 casos una sola vez.
- **Una tabla es 5-anónima pero en un grupo las cinco personas tienen asma. ¿Qué se puede saber de alguien de ese grupo y qué técnica lo evita?**
  Respuesta: Se sabe que tiene asma, aunque no cuál de las cinco es; lo evita pedir l-diversidad (al menos l valores distintos del atributo sensible por grupo).
- **¿Qué significa que un promedio se publique con ε = 0,1?**
  Respuesta: Que la probabilidad de ver cualquier resultado cambia como mucho en un factor e^0,1 ≈ 1,1 si una persona entra o sale de los datos: el ruido es grande y la protección fuerte.
- **¿Por qué publicar el mismo promedio muchas veces con ruido nuevo daña la privacidad?**
  Respuesta: Porque el promedio de los valores publicados cancela el ruido y se acerca al verdadero: cada publicación gasta parte del presupuesto.
- **¿Por qué un dato sintético puede no ser anónimo?**
  Respuesta: Porque el modelo puede memorizar y reproducir filas reales, sobre todo las raras.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Laplace y en qué se diferencia de la normal?
   Pista: busca «Laplace distribution double exponential».
2. ¿Qué es el «mecanismo gaussiano» y cuándo se prefiere a Laplace?
   Pista: busca «Gaussian mechanism differential privacy (ε, δ)».
3. ¿Qué es un ataque de reconstrucción de una base de datos a partir de estadísticas publicadas?
   Pista: busca «Dinur Nissim reconstruction attack».
4. ¿Cómo funciona DP-SGD (*differentially private stochastic gradient descent*) para entrenar modelos con privacidad diferencial?
   Pista: busca «Abadi deep learning with differential privacy».
5. ¿Qué decía la guía del Grupo de Trabajo del Artículo 29 sobre técnicas de anonimización (2014) y qué tres riesgos señalaba?
   Pista: busca «Opinion 05/2014 on anonymisation techniques singling out linkability inference».

## Para saber más

### Para saber más

- [Sweeney: «Simple Demographics Often Identify People Uniquely» (2000)](https://dataprivacylab.org/projects/identifiability/paper1.pdf) · la cifra del 87 %, en inglés
- [Sweeney: «k-anonymity: a model for protecting privacy» (2002)](https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf) · incluye el caso del gobernador Weld, en inglés
- [Narayanan y Shmatikov sobre el conjunto de datos del Premio Netflix](https://arxiv.org/abs/cs/0610105) · la desanonimización de 500.000 suscriptores, en inglés
- [Dwork y Roth: «The Algorithmic Foundations of Differential Privacy»](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf) · el libro de referencia, en inglés
- [Oficina del Censo de EE. UU.: parámetros clave del censo de 2020](https://www.census.gov/newsroom/press-releases/2021/2020-census-key-parameters.html) · el presupuesto ε = 19,61, en inglés
- [ARX, herramienta de anonimización de datos](https://arx.deidentifier.org/) · programa libre con k-anonimato, l-diversidad y t-cercanía, en inglés
