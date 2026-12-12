# Protección de datos

> Cifrado, contraseñas, privacidad y las leyes de protección de datos, explicadas para todos: qué son los datos personales, cómo se protegen en tránsito y en reposo, cómo cuidar tus cuentas, qué derechos tienes y qué debe hacer una organización con los datos de sus clientes.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/proteccion-de-datos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Tus datos y quién los quiere

Qué es un dato personal, cuánto dice de ti y quién lo recoge aunque no lo notes.

### 01. Qué son los datos personales

Dato personal, dato sensible, metadato y por qué juntar datos inofensivos identifica a una persona.

- Un dato personal es cualquier cosa que apunta a alguien: nombre, cédula, placa, IP, voz
- Datos sensibles: salud, biometría, origen, religión, orientación y por qué tienen más protección
- Metadatos: lo que dice un mensaje sin leerlo
- Juntar es identificar: fecha de nacimiento, código postal y sexo
- Seguridad y privacidad: dos palabras que no significan lo mismo
- La clínica de ejemplo: qué datos guarda, de quién y para qué

**Laboratorios**

- ¿Quién es?: agrega datos sueltos (ciudad, edad, profesión, auto) y mira cómo se reduce el grupo de personas posibles hasta quedar una
- Inventario de la clínica: arrastra cada dato a su casilla (común, sensible, metadato) y mira qué protección pide cada uno

**Prácticas**

- Busca tu nombre entre comillas en un buscador y anota qué aparece en las dos primeras páginas. Qué observar: cuántos datos tuyos están al alcance de cualquiera y quién los publicó

**Lo que te llevas:** Un dato es personal si, solo o junto con otros, permite saber de quién se trata.

### 02. El rastro que dejas: cookies, permisos y corredores de datos

Cookies, píxeles, huella del navegador, permisos del teléfono y el mercado que compra y vende perfiles.

- Cookies propias y de terceros, y el aviso que todos aceptamos sin leer
- Píxeles de seguimiento y la huella digital del navegador
- Los permisos del teléfono: ubicación, contactos, micrófono y cámara
- Corredores de datos: quién compra y vende perfiles
- Publicidad dirigida: cómo se decide qué anuncio ves
- Patrones oscuros: el botón grande de «Aceptar todo»
- Lo que puedes ajustar: navegador, buscador, permisos y modo privado (y lo que el modo privado no hace)

**Laboratorios**

- Un día de navegación simulado: visita cinco sitios y mira qué terceros reciben cada visita y qué perfil arman de ti
- Dos avisos de cookies, uno honesto y uno con patrones oscuros: mira cuántos clics cuesta rechazar en cada uno

**Prácticas**

- Revisa los permisos de las aplicaciones de tu teléfono (en Android, Ajustes › Privacidad › Administrador de permisos; en iPhone, Ajustes › Privacidad y seguridad). Qué observar: cuántas aplicaciones tienen tu ubicación o tu micrófono y cuántas lo necesitan de verdad
- Abre las herramientas del navegador en un sitio que uses, ve a Almacenamiento › Cookies. Qué observar: cuántas cookies son de dominios distintos al del sitio

**Lo que te llevas:** Si no pagas por el servicio, tus datos suelen ser parte del precio: revisa permisos y terceros.

## Parte 2 · El cifrado, sin matemática

El candado, la llave y la huella: qué protege el cifrado mientras el dato viaja y mientras está guardado.

### 03. Qué es cifrar: candados, llaves y huellas

Cifrado simétrico y asimétrico, la función hash como huella digital y la firma digital, con analogías y sin fórmulas.

- Cifrar es cerrar con llave: el mensaje, el candado y la clave
- Una sola llave para cerrar y abrir: el cifrado simétrico (AES)
- El candado abierto que cualquiera puede cerrar: el cifrado de clave pública
- La huella digital de un archivo: las funciones hash
- Firmar sin tinta: cómo se prueba quién envió algo y que nadie lo cambió
- Codificar no es cifrar: Base64, ZIP sin clave y otras falsas protecciones
- Cómo funciona por dentro está en Criptografía

**Laboratorios**

- Candados animados: Ana y Beto se mandan una caja con un candado compartido y luego con el candado abierto de Beto; mira qué ve el cartero en cada caso
- Huellas: cambia una letra de un documento y mira cómo cambia por completo su hash

**Prácticas**

- Calcula la huella de un archivo descargado y compárala con la que publica el sitio: `Get-FileHash archivo` en PowerShell, `shasum -a 256 archivo` en macOS, `sha256sum archivo` en Linux. Qué observar: que basta un solo byte distinto para que no coincida

**Lo que te llevas:** El cifrado protege el secreto, el hash protege la integridad y la firma protege la autoría.

### 04. Cifrado en tránsito: HTTPS, wifi público, VPN y mensajería

Qué protege el candado del navegador, qué ve quien comparte tu wifi, qué hace una VPN y qué es el cifrado de extremo a extremo.

- El candado del navegador: HTTPS y los certificados
- Qué ve quien comparte tu wifi y qué no ve
- Las VPN: qué esconden, a quién y en quién confías al usarlas
- Cifrado de extremo a extremo: por qué el servidor de mensajería no puede leer
- Lo que sigue a la vista: metadatos, a quién escribes y cuándo
- El correo electrónico y por qué casi nunca va cifrado de extremo a extremo
- TLS por dentro está en Criptografía; la red por dentro, en Redes de computadoras

**Laboratorios**

- El mismo formulario enviado por HTTP y por HTTPS en una red simulada: mira qué captura el vecino del café en cada caso
- Mensajería con y sin cifrado de extremo a extremo: mira qué guarda el servidor y qué podría entregar si se lo piden

**Prácticas**

- Haz clic en el candado de un sitio que uses y abre el certificado. Qué observar: a quién se emitió, quién lo firmó y hasta cuándo vale
- En tu aplicación de mensajería, busca la opción para verificar el código de seguridad de un contacto. Qué observar: que los dos teléfonos muestran el mismo código si nadie se metió en medio

**Lo que te llevas:** HTTPS protege el camino, no el destino: el sitio sigue viendo todo lo que le envías.

### 05. Cifrado en reposo: discos, archivos, copias y la nube

Cifrar el disco y el teléfono, cifrar un archivo antes de enviarlo, copias de seguridad que no se filtran y borrar de verdad.

- El portátil olvidado en el taxi: cifrado de disco con BitLocker, FileVault y LUKS
- El teléfono ya viene cifrado: lo que protege el código de bloqueo
- Cifrar un archivo antes de enviarlo: la planilla de nómina de la clínica
- Dónde va la clave: nunca en el mismo correo que el archivo
- La nube: quién tiene las llaves de lo que guardas ahí
- Copias de seguridad: la regla 3-2-1, copias cifradas y probar que se pueden restaurar
- Borrar de verdad: papelera, formateo y borrado seguro en discos y en SSD

**Laboratorios**

- El caso de la nómina: la clínica envía la planilla por correo de tres formas (sin protección, con clave en el mismo correo, con clave por otro canal) y mira qué obtiene quien intercepta el correo en cada una
- Simulador de copias 3-2-1: provoca un robo, un incendio y un *ransomware* y mira qué copias sobreviven

**Prácticas**

- Comprueba si tu disco está cifrado: Configuración › Privacidad y seguridad › Cifrado del dispositivo (o `manage-bde -status` como administrador) en Windows, Configuración del sistema › Privacidad y seguridad › FileVault en macOS, `lsblk -f` en Linux. Qué observar: si un ladrón del equipo podría leer tus archivos
- Crea un archivo de prueba y comprímelo con clave usando 7-Zip con cifrado AES-256 (o `zip -e` en macOS y Linux), y ábrelo con la clave equivocada. Qué observar: que sin la clave el contenido no se puede leer, pero el nombre del archivo puede quedar a la vista según el formato

**Lo que te llevas:** Cifra lo que guardas y lo que envías, y manda la clave por un canal distinto al del archivo.

## Parte 3 · Contraseñas, cuentas y engaños

La mayoría de las filtraciones empiezan con una cuenta: una contraseña reutilizada, un código entregado o un correo falso.

### 06. Contraseñas que no se adivinan ni se repiten

Cómo se filtran, cómo las guarda un buen sistema, qué las hace fuertes y por qué un gestor de contraseñas.

- Cómo se pierden las contraseñas: filtraciones, adivinanza y relleno de credenciales
- Qué hace fuerte a una contraseña: longitud antes que símbolos
- Frases de contraseña: cuatro palabras al azar
- Cómo debe guardarlas un sistema: hash con sal y lento, nunca en texto plano (la implementación está en Backend y APIs; romperlas, en Seguridad informática)
- El problema real es repetir: una filtración abre todas tus cuentas
- Gestores de contraseñas: cómo funcionan y qué pasa si pierdes la clave maestra
- Las reglas que ya no se recomiendan: cambios cada 90 días y la letra mayúscula obligatoria (NIST SP 800-63B)

**Laboratorios**

- Medidor honesto: escribe una contraseña y mira cuánto tardaría en adivinarse, y por qué `P@ssw0rd!` cae en segundos y `caballo-tostada-nube-lápiz` no
- Relleno de credenciales: una contraseña filtrada de un foro probada contra diez servicios simulados; mira cuántas cuentas abre con y sin contraseñas únicas

**Prácticas**

- Consulta tu correo en Have I Been Pwned (haveibeenpwned.com). Qué observar: en qué filtraciones apareces, en qué año y qué datos se expusieron
- Abre el gestor de contraseñas de tu navegador o de tu teléfono y busca la revisión de seguridad. Qué observar: cuántas contraseñas repites y cuántas aparecen en filtraciones conocidas

**Lo que te llevas:** Una contraseña única y larga por cuenta, guardada en un gestor, vale más que cualquier regla de símbolos.

### 07. Segundo factor y llaves de acceso

SMS, aplicación autenticadora, llave física y *passkeys*: qué protege cada una y cómo no quedarte afuera de tu cuenta.

- Algo que sabes, algo que tienes, algo que eres
- El código por SMS y por qué es el más débil
- La aplicación autenticadora: un código que cambia cada 30 segundos sin conexión
- Llaves físicas y llaves de acceso (*passkeys*): nada que escribir, nada que robar
- Biometría: la huella desbloquea la llave, no viaja al servidor
- Códigos de recuperación y qué hacer si pierdes el teléfono
- Los ataques al segundo factor están en Seguridad informática

**Laboratorios**

- Reloj del código: mira cómo el teléfono y el servidor calculan el mismo código de seis dígitos sin hablarse
- Tres inicios de sesión contra un sitio falso: con SMS, con aplicación y con llave de acceso; mira cuál le entrega la cuenta al atacante

**Prácticas**

- Activa el segundo factor con una aplicación autenticadora o una llave de acceso en tu correo personal, y guarda los códigos de recuperación fuera del teléfono. Qué observar: qué opciones ofrece el servicio y cuál dejó de pedir contraseña

**Lo que te llevas:** El segundo factor más fuerte es el que no se puede escribir en un sitio falso.

### 08. Engaños: *phishing* e ingeniería social

Correos, mensajes y llamadas que piden datos o dinero, las señales que los delatan y qué hacer si caíste.

- Por qué el engaño funciona: urgencia, autoridad y miedo
- *Phishing* por correo: el remitente, el enlace y el dominio parecido
- Por SMS, por WhatsApp y por teléfono: *smishing* y *vishing*
- El fraude del jefe: la transferencia urgente que pide el director
- Voces y videos falsos hechos con IA
- La regla de oro: verificar por otro canal
- Si ya caíste: qué cambiar, a quién avisar y en qué orden

**Laboratorios**

- ¿Real o falso?: diez correos y mensajes de la clínica; marca los falsos y mira las señales que se te pasaron
- Anatomía de un enlace: pasa el puntero sobre direcciones parecidas y mira cuál es el dominio de verdad

**Prácticas**

- Busca en tu bandeja de correo no deseado un mensaje sospechoso y, sin hacer clic, mira el remitente completo y la dirección real de sus enlaces. Qué observar: qué detalles delatan que no viene de quien dice

**Lo que te llevas:** Ante una petición urgente de datos o dinero, verifica por otro canal antes de actuar.

## Parte 4 · Las leyes y tus derechos

Qué puede hacer una organización con tus datos, qué derechos tienes y cómo se ejercen, con el RGPD y las leyes de la región como ejemplos.

### 09. Los principios de la protección de datos

Responsable y encargado, las bases legales, el consentimiento de verdad y los principios que comparten casi todas las leyes.

- De dónde viene: el Convenio 108 (1981), la directiva europea de 1995 y el RGPD (2016)
- Quién es quién: titular, responsable y encargado
- Las bases legales: consentimiento, contrato, obligación legal, interés vital e interés legítimo
- Consentimiento de verdad: libre, informado, específico y que se puede retirar
- Los principios: finalidad, minimización, exactitud, plazo de conservación, seguridad y responsabilidad proactiva
- Datos sensibles y datos de menores: las reglas más estrictas
- El aviso de privacidad: qué debe decir y cómo leerlo

**Laboratorios**

- ¿Con qué base?: diez usos de datos de la clínica (cobrar, recordar la cita, enviar promociones, entregar a un juez); elige la base legal y mira la explicación
- Aviso de privacidad marcado: pasa por un aviso de ejemplo y resalta dónde dice qué datos, para qué, por cuánto tiempo y con quién se comparten

**Lo que te llevas:** Todo tratamiento de datos necesita una base legal, una finalidad clara y un plazo.

### 10. Tus derechos sobre tus datos

Acceso, rectificación, supresión, oposición, portabilidad y no quedar sujeto solo a una decisión automática, y cómo ejercerlos.

- Los derechos ARCO: acceso, rectificación, cancelación y oposición
- El derecho al olvido: el caso de Google en España (2014)
- Portabilidad: llevarte tus datos a otro servicio
- Decisiones automatizadas: el crédito negado por un algoritmo
- Cómo se ejerce un derecho: a quién se escribe, qué se pide y qué plazos hay
- Si no te responden: la autoridad de protección de datos
- Del otro lado: cómo responde la clínica una solicitud sin entregar datos a quien no es

**Laboratorios**

- Redacta una solicitud de acceso con una plantilla guiada y mira cómo la recibe y la tramita la clínica, paso a paso y con los plazos
- Borrar de verdad: un paciente pide que lo borren y se sigue su dato por la agenda, la facturación, las copias y el correo

**Prácticas**

- Pide la copia de tus datos a un servicio que uses (Google Takeout, «Descarga tu información» de Meta o la opción equivalente de otra red social). Qué observar: qué categorías de datos guardan de ti que no esperabas

**Lo que te llevas:** Tus datos siguen siendo tuyos: puedes saber quién los tiene, corregirlos, llevártelos y pedir que los borren.

### 11. Las leyes en el mundo y en la región

El RGPD como referencia, las leyes de América Latina y Estados Unidos, transferencias internacionales y autoridades.

- El RGPD y su alcance fuera de Europa
- América Latina: Brasil (LGPD), México, Colombia, Argentina, Perú, Chile y República Dominicana como ejemplos
- Estados Unidos: leyes por sector (salud, niños) y por estado (California)
- Países sin ley general y lo que protege la constitución (*habeas data*)
- Enviar datos a otro país: transferencias internacionales y nivel adecuado
- Autoridades y sanciones: cómo se investiga y cómo se multa
- Lo que viene: leyes de IA y de datos de salud (lo propio de la IA está en IA responsable)
- Este curso explica las leyes en general y no es asesoría legal

**Laboratorios**

- Mapa comparado: elige un derecho o una obligación (notificar brechas, delegado de datos, multas) y mira cómo lo trata cada ley
- La clínica abre una sede en otro país y contrata una nube extranjera: sigue qué reglas se activan en cada paso

**Lo que te llevas:** Las leyes cambian de país en país, pero comparten los mismos principios y derechos: entender uno ayuda a leer los demás.

## Parte 5 · Proteger datos en una organización

Lo que la clínica, y cualquier empresa, hace para cumplir: diseñar con privacidad, anonimizar bien y responder cuando algo se filtra.

### 12. Privacidad desde el diseño y en el trabajo diario

Minimizar, retener y borrar, clasificar la información, dar acceso solo a quien lo necesita y evaluar el impacto antes de lanzar algo.

- Privacidad desde el diseño y por defecto: los siete principios de Cavoukian
- Recoger menos: el formulario que pide solo lo necesario
- Retener y borrar: plazos por tipo de dato y quién los cumple (el borrado en una plataforma de datos está en Ingeniería de datos)
- Clasificar la información: pública, interna, confidencial y restringida
- Acceso por necesidad: quién de la clínica ve la historia clínica y quién no
- Evaluación de impacto y registro de actividades de tratamiento
- Para quien construye sistemas: cifrar en tránsito y en reposo, no dejar datos personales en los registros y pedir consentimiento con claridad (la implementación está en Backend y APIs, Aplicaciones móviles y Aplicaciones con IA)
- En el día a día: pantallas bloqueadas, impresoras, hojas de cálculo compartidas y el chat del trabajo

**Laboratorios**

- Rediseña el formulario de citas de la clínica: quita campos y mira cuánto riesgo y cuánta utilidad se pierden
- Matriz de acceso: asigna roles (recepción, médico, contabilidad) a cada tipo de dato y mira qué ve cada uno

**Prácticas**

- Revisa con quién compartiste documentos en tu nube personal (Google Drive, OneDrive o iCloud) y quita los accesos que ya no hacen falta. Qué observar: cuántos archivos tenían un enlace abierto a «cualquiera con el enlace»

**Lo que te llevas:** El dato más seguro es el que no se recogió, y el segundo más seguro es el que ya se borró.

### 13. Anonimizar de verdad: seudónimos, k-anonimato y privacidad diferencial

Por qué quitar el nombre no basta, cómo se reidentifica a una persona y las técnicas que sí protegen al compartir datos.

- Seudonimizar no es anonimizar: el dato sigue siendo personal
- Reidentificaciones famosas: el gobernador de Massachusetts (Sweeney, 1997) y el Premio Netflix (2008)
- Generalizar y suprimir: el k-anonimato y sus límites (l-diversidad)
- Privacidad diferencial: agregar ruido medido para que ninguna persona cambie el resultado
- El presupuesto de privacidad ε: cuánta exactitud se cambia por cuánta protección
- Donde ya se usa: el censo de Estados Unidos de 2020 y las estadísticas de los teléfonos
- Datos sintéticos: promesas y riesgos

**Laboratorios**

- Reidentifica a un paciente: una tabla «anónima» de la clínica cruzada con un padrón público; mira cuántos quedan identificados
- Sube k: generaliza edades y códigos postales hasta llegar a k = 5 y mira cuánta información se pierde
- Mueve ε: el promedio de edad de los pacientes publicado con privacidad diferencial, y cómo cambian el error y la protección

**Lo que te llevas:** Anonimizar no es borrar el nombre: es garantizar que nadie pueda volver a la persona, ni cruzando con otros datos.

### 14. Cuando los datos se escapan: brechas y respuesta

Qué es una brecha, cómo se responde en las primeras horas, a quién se avisa y qué se aprende; el caso integrador de la clínica.

- Qué es una brecha: confidencialidad, integridad y disponibilidad
- Cómo ocurren: el correo equivocado, el portátil perdido, el *phishing* y el *ransomware*
- Las primeras horas: contener, evaluar y documentar
- Avisar: a la autoridad (72 horas en el RGPD) y a las personas afectadas
- Casos públicos: Equifax (2017) y Cambridge Analytica (2018)
- La respuesta técnica a incidentes está en Seguridad informática
- Caso integrador: una filtración en la clínica, de la primera alerta al informe final

**Laboratorios**

- Simulacro de brecha: la clínica descubre su base de pacientes en un foro; toma decisiones contra el reloj y mira las consecuencias de cada una
- Redacta el aviso a los pacientes con una plantilla guiada y compáralo con un aviso que confunde

**Prácticas**

- Busca si tu país tiene una autoridad de protección de datos y lee qué pide al notificar una brecha. Qué observar: en cuánto tiempo hay que avisar y qué datos debe incluir el aviso

**Lo que te llevas:** Una brecha se maneja mejor con un plan escrito antes: contener, evaluar, avisar a tiempo y aprender.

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

---

# Qué es cifrar: candados, llaves y huellas

*Cada vez que abres tu banco en el teléfono, mandas un mensaje o guardas una foto en la nube, hay un candado invisible trabajando. Este capítulo lo hace visible sin una sola fórmula: una caja con candado para entender el cifrado con una llave y el de clave pública, una huella digital para saber si un archivo cambió y un sello para saber quién lo envió. Al final sabrás también cuáles son las falsas protecciones, las que parecen candado y son un papel transparente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cifrar es cerrar con llave: el mensaje, el candado y la clave

Imagina que Joaquín, el administrador de una clínica, necesita mandar un papel con los sueldos de sus empleados a otra oficina, y que el papel viaja con un mensajero al que no conoce. Puede mandarlo tal cual, y entonces cualquiera que lo toque lo lee. O puede meterlo en una caja con candado. El mensajero lleva la caja, ve que pesa y que es azul, pero no ve lo que hay dentro.

> **Imagínalo así.** Cifrar es meter un mensaje en una caja y cerrarla con un candado. **El mensaje** es lo que quieres proteger. **La caja cerrada** es el mensaje ya cifrado: sigue viajando a la vista de todos, pero nadie lo entiende. **La llave** es lo único que abre el candado. Toda la seguridad está en la llave, no en que la caja sea secreta: el mensajero puede saber qué marca de candado usas y aun así no abrirlo.

Con las palabras del oficio, el mensaje original se llama **texto en claro** (*plaintext*), el proceso de cerrarlo es **cifrar** (*encrypt*), la caja cerrada es el **texto cifrado** (*ciphertext*), abrirla con la llave es **descifrar** (*decrypt*) y la llave es la **clave** (*key*). Una clave no es más que un número muy grande, o una contraseña de la que se deriva uno. Y el candado es el **algoritmo** (*algorithm*, *cipher* en inglés): la receta pública y conocida que dice cómo mezclar el mensaje con la clave.

Esa última frase es importante y a veces sorprende: los buenos algoritmos son **públicos**. Los usan los bancos, los gobiernos y tu teléfono, y los han intentado romper miles de especialistas durante años. Justamente por eso se confía en ellos: un candado secreto que nadie examinó puede tener una falla que solo descubrirás cuando ya sea tarde. Lo que se mantiene en secreto es la llave.

Hay dos grandes familias de candados, y se distinguen por una pregunta: ¿**la misma llave** cierra y abre, o hay **una llave para cerrar y otra para abrir**? Además existen dos herramientas que no esconden nada pero resuelven dos problemas vecinos: la huella (¿cambió el archivo?) y la firma (¿lo mandó quien dice?). Con ellas se construye casi todo lo que protege tus datos en la red.

## Una sola llave para cerrar y abrir: el cifrado simétrico (AES)

En el **cifrado simétrico** (*symmetric encryption*) la llave que cierra la caja es exactamente la misma que la abre. Es como la cerradura de tu casa: tú y quien vive contigo tienen copias de una misma llave.

*Diagrama: **Una llave para cerrar y para abrir.** Ana (a la izquierda) y Beto (a la derecha) tienen la misma llave, entregada antes por un camino seguro (paso 1, línea punteada de abajo). Ana cierra la caja (2) y el cartero la lleva (3). Durante todo el viaje el cartero solo ve una caja cerrada. Beto la abre con su copia de la llave (4). El problema que deja sin resolver: cómo llegó la llave a Beto sin que nadie la copiara.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-diagrama-1))

El algoritmo simétrico que usa casi todo el mundo se llama **AES** (*Advanced Encryption Standard*, estándar de cifrado avanzado). Lo diseñaron dos criptógrafos belgas, Joan Daemen y Vincent Rijmen (por eso el nombre original, Rijndael), y el Instituto Nacional de Estándares y Tecnología de Estados Unidos (**NIST**, *National Institute of Standards and Technology*) lo adoptó en 2001 como el estándar FIPS 197 (*Federal Information Processing Standards*, normas federales de procesamiento de información), después de un concurso público que duró varios años. Acepta llaves de 128, 192 o 256 bits. Un «bit» es un cero o un uno, y una llave de 128 bits equivale a un número de 39 cifras. Probar todas las llaves posibles, una por una, no es práctico con ninguna tecnología conocida. Por eso, cuando AES falla en la vida real, casi nunca es por el algoritmo sino porque alguien consiguió la llave por otro lado.

AES es **rápido**: los procesadores modernos traen circuitos dedicados para calcularlo, y por eso se usa para cifrar cantidades grandes de datos: un disco completo, una videollamada, un archivo de varios gigabytes. Es lo que hay detrás del cifrado de disco de Windows (**BitLocker**) y de macOS (**FileVault**), del cifrado de tu teléfono (capítulo 5) y de la parte «de verdad» de cada conexión segura del navegador, la que muestra el candado (**HTTPS**, capítulo 4).

Su debilidad ya la viste en la figura: **el problema de la llave compartida**. Si Ana y Beto están lejos y no pueden verse, ¿cómo se pasan la llave? Si la mandan por el mismo cartero, él la copia, y desde entonces puede abrir todo. Durante siglos el cifrado fue solo esto, y todo dependía de que las dos partes pudieran encontrarse antes. Resolver esa dificultad fue una de las ideas más importantes del siglo XX.

## El candado abierto que cualquiera puede cerrar: el cifrado de clave pública

La idea es de 1976, de Whitfield Diffie y Martin Hellman, con aportes de Ralph Merkle, y su primera realización práctica es el algoritmo **RSA** (de Rivest, Shamir y Adleman, publicado en 1977 y 1978). Se llama **cifrado de clave pública** (*public-key cryptography*) o **asimétrico** (*asymmetric*), y se explica con una imagen: un candado que se puede cerrar sin llave.

> **Imagínalo así.** Beto fabrica un candado abierto y una llave que solo abre ese candado. Fabrica muchos candados abiertos idénticos y los deja en una caja a la entrada de su casa, para que cualquiera tome uno. La llave, en cambio, no sale nunca de su bolsillo. Ana toma un candado abierto, mete el mensaje en la caja y **cierra el candado a presión**: cerrar no necesita llave. Desde ese momento ni Ana puede abrir la caja. Solo la llave de Beto abre.

El par se llama **clave pública** (*public key*, el candado abierto, que se reparte a todos) y **clave privada** (*private key*, la llave, que no sale de su dueño). Lo que una cierra, solo la otra abre. Por eso ya no hace falta ningún encuentro previo ni ningún secreto que viaje: el candado puede pasar por las manos del cartero, copiarse mil veces o publicarse en un sitio web.

*Diagrama: **El candado abierto de Beto.** Beto reparte su candado abierto (1); el cartero puede copiarlo, y no importa. Ana cierra la caja con ese candado (2), el cartero la lleva (3) y solo Beto, con su llave privada, puede abrirla (4). El cartero ve el candado abierto y la caja cerrada: con eso no puede leer nada.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-diagrama-2))

El laboratorio te deja repetir las dos escenas y cambiar lo que hace el cartero. Verás que en el caso de la clave pública el cartero ya no puede espiar con solo copiar, pero que existe un truco nuevo: cambiar el candado de Beto por uno propio. No rompe nada, solo engaña a Ana sobre de quién es el candado. Esa pregunta (¿de quién es esta clave pública?) la responden los certificados del capítulo 4.

> **Laboratorio interactivo: Candados animados: Ana y Beto se mandan una caja, primero con una sola llave y después con el candado abierto de Beto**
>
> Elige cómo se cierra la caja y qué hace el cartero, y avanza con «Paso». Con una sola llave, mira qué pasa si la llave viaja por el mismo cartero. Con clave pública, mira qué copia el cartero y por qué no le sirve, y qué pasa si cambia el candado de Beto por uno suyo. Debajo de la figura, el panel «Lo que tiene el cartero» te dice en cada paso si pudo leer el mensaje.
>
> Simulación guionada: no hay cifrado real ni red. El mensaje de Ana es «Cita de P-0042: martes 15 de diciembre de 2026, 10:30, Consultorio 2.». Cambia cómo se cierra la caja y qué hace el cartero, y avanza con «Paso».
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-lab-1

La clave pública resuelve el reparto, pero tiene un precio: es **mucho más lenta** que AES y sirve para mensajes cortos. Por eso, en la práctica, se **combinan**.

Cuando tu navegador abre una conexión segura, usa clave pública (o un procedimiento cercano, el intercambio de Diffie-Hellman) solo para ponerse de acuerdo con el sitio en una llave simétrica nueva. Desde ahí todo el tráfico va con AES. Es como usar el candado abierto para pasarle a Beto, dentro de una caja, la llave de una cerradura común: de ahí en adelante basta esa llave.

Los algoritmos de clave pública de hoy usan además **curvas elípticas** (*elliptic curves*), que logran la misma seguridad que RSA con llaves mucho más cortas. Cómo funciona cada uno por dentro es tema de Criptografía, al final del capítulo.

## La huella digital de un archivo: las funciones hash

Hasta aquí todo servía para **esconder**. Ahora un problema distinto: no quieres esconder el archivo, quieres saber si **alguien lo cambió**. Imagina que descargas un programa y el sitio dice «este es el original». ¿Cómo sabes que lo que bajaste es idéntico a lo que ellos publicaron?

Una **función hash** (*hash function*) es una máquina que recibe cualquier texto o archivo, del tamaño que sea, y devuelve una cadena corta y de largo fijo, su **huella digital** (*digest*, también llamada simplemente *hash*). La más usada hoy es **SHA-256** (*Secure Hash Algorithm*, de 256 bits, que es una de las funciones de la familia SHA-2, estandarizada por el NIST en el estándar FIPS 180-4): su huella siempre mide 64 caracteres (cifras y letras de la «a» a la «f»), sea el archivo un renglón o una película.

> **Imagínalo así.** Piensa en la huella de tu dedo: es chica, es tuya y a partir de ella no se puede reconstruir tu mano. Si dos huellas no coinciden, no es la misma persona. Una función hash saca la «huella» de un archivo: si el archivo cambia aunque sea un punto, la huella es otra.

Tiene tres propiedades que conviene recordar. **Es determinista**: el mismo texto da siempre la misma huella, en cualquier computador del mundo. **No tiene marcha atrás**: de la huella no se puede recuperar el texto (hay muchísimos más textos posibles que huellas, así que ni siquiera hay una respuesta única). Y tiene **efecto avalancha**: un cambio mínimo, de un solo carácter, cambia la huella entera, no un trocito. Mira la figura con la cita de un paciente:

*Diagrama: **Una huella distinta por una sola cifra.** El texto «Cita de P-0042: martes 15 de diciembre de 2026, 10:30, Consultorio 2.» y el mismo texto con «10:31» pasan por SHA-256 y dan dos huellas de 64 caracteres. No se parecen: de los 64 caracteres, 61 son distintos. Abajo, las tres propiedades.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-diagrama-3))

El laboratorio calcula SHA-256 de verdad, con las herramientas criptográficas de tu navegador, y marca en color qué caracteres de la huella cambiaron. Puedes escribir lo que quieras.

> **Laboratorio interactivo: Huellas: cambia una letra de un documento y mira cómo cambia por completo su hash**
>
> El texto de partida es la cita de P-0042. Cambia «10:30» por «10:31» con el botón y verás que 61 de los 64 caracteres de la huella son distintos (143 de 256 bits). Prueba un cambio mínimo (una letra, un espacio al final) y también otros algoritmos: SHA-1 da una huella de 40 caracteres y SHA-512 de 128; el largo no depende del texto, depende del algoritmo.
>
> El cálculo es real: usa `crypto.subtle.digest` de tu navegador, sin enviar nada a ningún servidor. Si borras todo el texto, verás la huella del texto vacío.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-lab-2

Para qué sirve. Para **comprobar descargas**: el sitio publica la huella del instalador y tú calculas la del archivo que bajaste (lo haces en la práctica). Para **detectar alteraciones**: si guardas la huella de un contrato y mañana la huella no coincide, alguien lo cambió. Para **guardar contraseñas** sin guardarlas (capítulo 6, con un ingrediente más). Y para sostener la firma de la siguiente sección. No todas las funciones hash envejecen igual: **MD5** y **SHA-1** (dos funciones hash más antiguas, muy usadas hasta hace unos años) tienen fallas conocidas: en 2017 investigadores de Google y del instituto CWI (*Centrum Wiskunde & Informatica*) de Ámsterdam publicaron la primera **colisión** de SHA-1, dos archivos distintos con la misma huella. Por eso hoy se usa SHA-256 o **SHA-3** (otra familia de funciones hash, estandarizada por el NIST en 2015) para todo lo nuevo.

### Práctica (en la terminal): Calcula la huella de un archivo y mira cómo cambia con un solo carácter

Vas a crear un archivo de texto con la cita de P-0042, calcular su huella SHA-256 con una herramienta que ya trae tu sistema, y repetir con 10:31. Si no abriste nunca una terminal, primero lee [Qué es la terminal](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html); lo que sigue funciona pegando cada línea.

```
# Windows (PowerShell)
[System.IO.File]::WriteAllText("$PWD\cita.txt", "Cita de P-0042: martes 15 de diciembre de 2026, 10:30, Consultorio 2.")
Get-FileHash cita.txt
[System.IO.File]::WriteAllText("$PWD\cita2.txt", "Cita de P-0042: martes 15 de diciembre de 2026, 10:31, Consultorio 2.")
Get-FileHash cita2.txt

# macOS
printf '%s' 'Cita de P-0042: martes 15 de diciembre de 2026, 10:30, Consultorio 2.' > cita.txt
shasum -a 256 cita.txt
printf '%s' 'Cita de P-0042: martes 15 de diciembre de 2026, 10:31, Consultorio 2.' > cita2.txt
shasum -a 256 cita2.txt

# Linux
printf '%s' 'Cita de P-0042: martes 15 de diciembre de 2026, 10:30, Consultorio 2.' > cita.txt
sha256sum cita.txt
printf '%s' 'Cita de P-0042: martes 15 de diciembre de 2026, 10:31, Consultorio 2.' > cita2.txt
sha256sum cita2.txt
```

Si algún día descargas un programa cuyo sitio publica su SHA-256 (por ejemplo, Node.js publica un archivo `SHASUMS256.txt` con la huella de cada descarga), calcula la huella del archivo con el mismo comando y compárala letra por letra con la que publica el sitio.

**Qué observar:** las dos huellas empiezan con `df2d3260` y `20f613dc` y tienen 64 caracteres cada una, igual que las del laboratorio (Windows las escribe en mayúsculas, que es lo mismo). Cambió una sola cifra del archivo y la huella cambió completa. Si tu huella no coincide con la del laboratorio, casi seguro agregaste un salto de línea al final: es un carácter más, y basta para cambiarla. Cuando comparas una descarga, un solo carácter distinto significa que el archivo no es el original.

## Firmar sin tinta: cómo se prueba quién envió algo y que nadie lo cambió

Combina las dos herramientas anteriores y tienes la **firma digital** (*digital signature*). Una firma de tinta prueba que fuiste tú y se pega a un papel. Una firma digital hace las dos cosas y además **se calcula a partir del contenido**: si cambias una coma del documento, la firma ya no vale.

La idea usa la clave pública «al revés». Para cifrar, el candado abierto de Beto lo cierra cualquiera y solo Beto abre. Para firmar, **quien firma usa su llave privada** y **cualquiera comprueba con su clave pública**: lo que solo la llave privada pudo producir, la pública lo reconoce. Como firmar todo un documento sería lento, se firma su **huella**. Los pasos, con la planilla de nómina de la clínica, usando el cálculo de RSA («cerrar la huella con la llave privada»); otras firmas, como **ECDSA** y **Ed25519** (basadas en curvas elípticas), usan otro cálculo con el mismo efecto: solo la llave privada puede producir la firma y cualquiera la comprueba con la pública.

*Diagrama: **Firmar y comprobar.** Joaquín calcula la huella de la planilla (1), la cierra con su llave privada, y eso es la firma (2), y envía planilla y firma (3). El estudio contable calcula la huella de la planilla que recibió (4), abre la firma con la llave pública de Joaquín y obtiene la huella original (5) y compara (6). Si coinciden, la firmó Joaquín y nadie la cambió. Si no, la cambiaron o no la firmó él.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-diagrama-4))

Observa qué prueba cada pieza. El hash prueba que **no cambió nada**. La llave privada prueba **quién la firmó**, porque solo su dueño la tiene. Y esto último solo funciona si estás seguro de que la clave pública es de verdad de Joaquín: es la misma pregunta del candado cambiado, que contesta la firma de una autoridad sobre esa clave, el **certificado**, y que verás en el capítulo 4.

La firma digital está por todas partes sin que la veas. Cuando instalas un programa, tu sistema comprueba que lo firmó su fabricante. Cuando el navegador abre un sitio, comprueba la firma del certificado. Cuando una aplicación del teléfono se actualiza, la tienda comprueba que la firmó quien la subió. Los algoritmos de firma más comunes son RSA, ECDSA y Ed25519. Una advertencia: «firma digital» en el sentido técnico es una operación matemática; si tiene **validez legal**, cuándo y con qué condiciones, depende de las leyes de cada país (y este curso no es asesoría legal).

> **Un caso real.** Codecov es una empresa que mide cuánto de un programa revisan las pruebas automáticas. Muchos equipos de programación las corren en la **integración continua**: un servicio que, cada vez que alguien cambia el código, lo prueba solo, con las claves de acceso del equipo a mano. Para enviar sus resultados, los clientes de Codecov descargaban un pequeño programa de la empresa, el «Bash Uploader». Desde el 31 de enero de 2021 un tercero lo alteró de forma periódica para sacar las credenciales de esos entornos. El 1 de abril de 2021 un cliente lo descubrió porque comparó la huella (`shasum`) del programa descargado con la publicada, y no coincidía. La huella no impidió la alteración, pero la delató. Fuente: [aviso de seguridad de Codecov](https://about.codecov.io/security-update/).

## Codificar no es cifrar: Base64, ZIP sin clave y otras falsas protecciones

El error más común y más caro de todos: creer que algo está protegido porque **no se lee a simple vista**. **Codificar** (*encode*) es cambiar la forma de un dato para poder guardarlo o enviarlo, sin intención de esconderlo, y **no tiene llave**: quien conoce el formato lo deshace.

El ejemplo clásico es **Base64**, un sistema que convierte cualquier archivo en letras y números para que viaje por canales hechos para texto, como el correo. La frase `P-0042: alergia a la penicilina` queda como `UC0wMDQyOiBhbGVyZ2lhIGEgbGEgcGVuaWNpbGluYQ==`, que parece secreto y no lo es: cualquier persona la devuelve a su forma en un segundo, con herramientas de uso libre y sin ninguna llave. Lo mismo vale para el cambio de letras tipo «rot13», para un archivo **ZIP** (el formato que junta y comprime varios archivos en uno) **sin contraseña**, que es solo un paquete y para una hoja de cálculo con el rótulo «oculto» o con la columna escondida: ocultar no es cifrar.

Hay un caso intermedio, peligroso por engañoso: el **ZIP con clave clásica**. Los programas viejos protegían un ZIP con un sistema propio, conocido como **ZipCrypto** (el «cifrado clásico» del formato), que se rompe con herramientas públicas cuando se conoce una parte del contenido. Los programas actuales (como **7-Zip**, un programa gratuito para comprimir archivos) pueden usar AES-256 dentro del mismo formato, y ahí sí hay cifrado de verdad. Si no sabes cuál usó el programa, no puedes saber cuánto protege.

*Diagrama: **¿Quién puede deshacerlo?** Base64 y el ZIP sin clave no tienen llave: cualquiera los abre. El ZIP con clave clásica (ZipCrypto) tiene llave, pero es débil. AES-256 con una clave larga solo lo abre quien tiene la clave. La pregunta que lo resume: si no sé la clave, ¿puedo aun así leerlo?* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html#03-diagrama-5))

Una regla práctica para detectar una falsa protección: pregúntate **qué necesita saber alguien para leerlo**. Si la respuesta es «nada, solo el formato» (Base64, ZIP sin clave), codificaste. Si es «una clave que no está en el mismo lugar», cifraste. Y las dos conviven con un tercero común: **guardar** una contraseña en texto no es protegerla; en el capítulo 6 verás cómo la guarda un sistema bien hecho.

> **En la práctica.** Cuando una empresa te dice «tus datos van cifrados», conviene preguntar tres cosas: **qué se cifra** (¿el camino, el disco, el archivo, todo?), **con qué algoritmo** (AES-256 es una respuesta razonable; «un sistema propio» no) y **quién tiene la llave** (¿solo tú, o también la empresa?). Una empresa seria responde las tres sin dificultad. En los capítulos 4 y 5 verás cómo cambia la respuesta según el caso.

## Cómo funciona por dentro está en Criptografía

Este capítulo tomó la herramienta y la usó. Cómo está construido AES por dentro (sustituciones, mezclas y rondas), por qué RSA funciona (factorizar números grandes es difícil), qué es exactamente una curva elíptica, cómo se arma SHA-256 y por qué la computación cuántica amenaza a los algoritmos de clave pública de hoy es tema del curso de [Criptografía](https://aaramirez.github.io/criptografia/temario.html), con la matemática completa. Para proteger datos de personas no hace falta conocerla: hace falta **elegir bien las herramientas** y **cuidar las llaves**, que es lo que sigue.

## Lo que te llevas

El cifrado protege el **secreto**, el hash protege la **integridad** y la firma protege la **autoría**. Con una llave sola (AES) cierras y abres rápido, pero la llave tiene que llegar por otro camino. Con un par de claves (RSA y curvas elípticas) cualquiera cierra con tu candado abierto y solo tú abres, y por eso en la práctica se combinan: la clave pública acuerda una llave y AES hace el trabajo pesado. La huella revela si un archivo cambió. La firma une huella y clave privada para probar quién lo envió. Y lo que parece candado y no tiene llave (Base64, un ZIP sin clave) no protege nada.

## Pruébate

### Pruébate

- **¿Por qué la seguridad de un cifrado bueno no depende de que el algoritmo sea secreto?**
  Respuesta: Porque los algoritmos públicos han sido examinados por muchos especialistas y su seguridad está en la llave: aunque se conozca la receta, sin la llave no se puede abrir. Un algoritmo secreto nunca examinado puede tener fallas ocultas.
- **Ana y Beto usan una sola llave y se la pasan por el mismo cartero que lleva la caja. ¿Qué pasó con la seguridad?**
  Respuesta: Ninguna: el cartero copió la llave, y con ella abre la caja. El cifrado era bueno; el fallo fue el reparto de la llave.
- **¿Qué ventaja da el candado abierto de Beto frente a la llave compartida, y qué ataque sigue siendo posible?**
  Respuesta: No hay que entregar ningún secreto antes: cualquiera puede cerrar y solo Beto abre. Sigue siendo posible que alguien cambie el candado de Beto por uno suyo si Ana no puede comprobar de quién es.
- **Cambias una coma en un contrato y recalculas su SHA-256. ¿Qué esperas ver?**
  Respuesta: Una huella completamente distinta, de la misma longitud (64 caracteres): un cambio mínimo cambia toda la huella.
- **¿Qué dos cosas prueba una firma digital y con qué llave se hace cada paso?**
  Respuesta: Prueba quién firmó y que el contenido no cambió. Se firma la huella con la llave privada de quien firma y cualquiera lo comprueba con su clave pública.
- **Un archivo dice «cifrado en Base64». ¿Está protegido?**
  Respuesta: No: Base64 es una codificación sin llave y cualquiera la deshace en segundos. Cifrar exige una clave.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un modo de operación (ECB, CBC, GCM) y por qué usar AES sin él puede dejar ver el dibujo de una imagen cifrada?
   Pista: busca «ECB penguin».
2. ¿Qué es una curva elíptica y por qué una llave de 256 bits sobre una curva ofrece una seguridad parecida a la de una llave RSA de 3.072 bits?
   Pista: busca «NIST SP 800-57 strength of algorithms».
3. ¿Qué es un código de autenticación de mensaje (HMAC) y en qué se parece a una huella que solo puede calcular quien tiene una llave?
   Pista: busca «HMAC explicado».
4. ¿Qué es el intercambio de llaves de Diffie-Hellman y cómo logran dos personas ponerse de acuerdo en un secreto hablando en voz alta?
   Pista: busca «Diffie-Hellman explicado con colores de pintura».
5. ¿Por qué se dice que la computación cuántica amenaza a RSA pero no tanto a AES-256, y qué es la criptografía poscuántica?
   Pista: busca «NIST post-quantum cryptography standards».

## Para saber más

### Para saber más

- [FIPS 197: Advanced Encryption Standard (AES), NIST](https://csrc.nist.gov/pubs/fips/197/final) · el estándar oficial de AES, en inglés
- [FIPS 180-4: Secure Hash Standard, NIST](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) · el estándar de SHA-256 y sus hermanas, en inglés
- [Diffie y Hellman, «New Directions in Cryptography» (1976)](https://ee.stanford.edu/~hellman/publications/24.pdf) · el artículo que inventó la clave pública, en inglés
- [SHAttered](https://shattered.io/) · la primera colisión de SHA-1 (2017), explicada por sus autores, en inglés
- [Criptografía: temario](https://aaramirez.github.io/criptografia/temario.html) · AES, RSA, hash y TLS por dentro, con matemática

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

---

# Cifrado en reposo: discos, archivos, copias y la nube

*El capítulo anterior cuidó el camino. Este cuida el lugar donde el dato duerme: el disco del portátil que alguien olvida en un taxi, el teléfono que se cae del bolsillo, la planilla de nómina que viaja por correo, las copias de seguridad y la carpeta de la nube. Verás qué es cifrar un disco y un archivo, por qué la clave nunca debe viajar en el mismo correo que el archivo, quién tiene las llaves de lo que guardas en la nube, cuántas copias hacen falta para que un incendio o un ransomware no acabe con todo, y por qué «borrar» casi nunca borra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html.

El material de Computación está en proceso de curado: puede tener errores.

## El portátil olvidado en el taxi: cifrado de disco con BitLocker, FileVault y LUKS

Un dato **en reposo** (*data at rest*) es el que está guardado: en el disco de un computador, en la memoria de un teléfono, en un archivo, en una copia de seguridad, en un servidor. Es el compañero del dato en tránsito del capítulo 4. Y tiene un riesgo distinto: no lo escucha nadie por el camino, **lo lleva quien se lleva el aparato**.

Piensa en una médica de la clínica que olvida su portátil en un taxi. Dentro hay correo, la agenda, hojas de cálculo con datos de pacientes y, quizá, la planilla de nómina. Quien lo encuentre puede no saber la contraseña de Windows, pero eso no importa: **saca el disco, lo conecta a otro computador como si fuera una memoria USB y lo lee entero**. La contraseña del sistema protege la puerta de entrada; el disco, por detrás, está abierto.

> **Imagínalo así.** Una casa con puerta blindada y todas las paredes de papel. La contraseña de inicio de sesión es la puerta: sirve si entras por ahí. Pero quien lleva la casa entera a otro lugar no entra por la puerta, rompe la pared. Cifrar el disco es **construir las paredes con una caja fuerte**: da igual por dónde intentes entrar si no tienes la llave.

El **cifrado de disco completo** (*full-disk encryption*) cierra con AES (*Advanced Encryption Standard*, capítulo 3) todo lo que hay en el disco: cuando el sistema está apagado o bloqueado, el contenido es una masa de bytes sin sentido. Cada sistema trae el suyo, y los tres son el mismo candado con distinto nombre:

- **BitLocker**, de Windows. Viene en las ediciones Pro, Enterprise y Education; Windows Home y muchos equipos nuevos traen una versión llamada «Cifrado del dispositivo» (*device encryption*), que se activa al iniciar sesión con una cuenta de Microsoft. La llave de cifrado la guarda un chip del equipo, el **TPM** (*Trusted Platform Module*, módulo de plataforma confiable), y solo la entrega si el sistema arranca sin alteraciones.
- **FileVault**, de macOS. Cifra el disco con AES en modo XTS (el modo pensado para discos) y la llave se protege con la contraseña de tu cuenta.
- **LUKS** (*Linux Unified Key Setup*), de Linux, con el módulo `dm-crypt`. Muchas distribuciones ofrecen activarlo al instalar el sistema.

Los tres crean además una **clave de recuperación** (*recovery key*), un código largo que sirve si olvidas la contraseña o el equipo falla. Esa clave es como una llave de repuesto: **no la guardes en el mismo portátil**, y no la pierdas: sin ella y sin contraseña, nadie abre el disco, ni tú ni el fabricante.

*Diagrama: **El portátil en el taxi.** A la izquierda, un disco sin cifrar: el ladrón lo conecta a su equipo y lee la planilla de nómina y las historias clínicas. A la derecha, con BitLocker, FileVault o LUKS: el ladrón hace lo mismo y solo ve bytes sin sentido, porque la llave no está en el disco (la protegen el chip TPM y la contraseña de quien inicia sesión).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-diagrama-1))

Hay algo que el cifrado de disco **no** hace, y conviene entenderlo: protege el equipo **apagado o bloqueado**. Si el portátil está encendido y con la sesión abierta, el disco ya está abierto para quien lo use. Por eso se combina con bloqueo automático de pantalla y, en los equipos de la clínica, con la regla de apagar o bloquear al levantarse. Y desde el punto de vista de la ley: en muchas regulaciones, perder un equipo con los datos **cifrados** de forma adecuada, y con la llave a salvo, no suele exigir avisar a las personas afectadas (en el RGPD, art. 34.3.a) ni, normalmente, a la autoridad si el riesgo es improbable; el incidente se documenta igual. Perderlo sin cifrar sí obliga a avisar (lo ves en el capítulo 14, y la regla exacta depende de cada país).

### Práctica (en la terminal): Comprueba si el disco de tu computador está cifrado

Solo vas a mirar, no a cambiar nada. Elige tu sistema. Si nunca abriste una terminal, lee antes [Qué es la terminal](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html).

```
# Windows (PowerShell, como administrador)
manage-bde -status C:

# macOS
fdesetup status

# Linux
lsblk -f
```

Sin terminal: en Windows 11, **Configuración › Privacidad y seguridad › Cifrado del dispositivo** (si tu edición lo ofrece; en Pro, busca «Administrar BitLocker» en el menú Inicio); en macOS, **Ajustes del Sistema › Privacidad y seguridad › FileVault**. En un computador de trabajo, solo mira: no lo actives ni lo apagues sin hablar con quien lo administra.

**Qué observar:** en Windows, `manage-bde` indica «Estado de conversión: Totalmente cifrado» (o «Totalmente descifrado»); en macOS, «FileVault is On» u «Off»; en Linux, `lsblk -f` muestra `crypto_LUKS` en la columna del tipo de sistema de archivos de la partición cifrada y, debajo, el volumen abierto. La pregunta que debes poder contestar: si un ladrón se llevara este equipo, ¿podría leer mis archivos? Si el disco no está cifrado, la respuesta es sí.

## El teléfono ya viene cifrado: lo que protege el código de bloqueo

Buena noticia: tu teléfono ya hizo este trabajo. Los **iPhone** cifran todos sus datos con una llave que combina tu código con un secreto grabado en el chip del aparato, y los **Android** modernos (obligatorio en los equipos nuevos desde hace años) cifran cada archivo con llaves ligadas a tu bloqueo de pantalla. No hay que activar nada: el cifrado ya está, y lo que falta es la llave.

Esa llave **eres tú**: tu código, tu patrón, tu contraseña. Y de ahí un hecho poco intuitivo: el cifrado del teléfono es tan fuerte como tu código de bloqueo. Un código de **cuatro dígitos** tiene 10.000 combinaciones; uno de **seis**, un millón; una **contraseña alfanumérica** de ocho caracteres, muchísimas más. El teléfono ayuda porque **limita los intentos**: tras varios fallos exige esperas cada vez más largas, y se puede activar que, tras diez intentos fallidos, borre los datos (en iPhone, la opción «Borrar datos»). Esa limitación vive dentro del chip, de modo que un ladrón no puede saltarse el bloqueo probando códigos en otro computador.

Algunas decisiones sencillas, entonces: un **código de seis dígitos o más** (mejor, alfanumérico); **bloqueo automático** corto; la **huella o el rostro** para comodidad (desbloquean la llave, pero siempre existe el código y el teléfono lo pide tras reiniciarse); y, si lo perdiste, **bloquear o borrar a distancia** con las herramientas del fabricante («Buscar» en iPhone, «Encontrar mi dispositivo» en Android). Un teléfono reiniciado está más protegido que uno que acabas de desbloquear.

## Cifrar un archivo antes de enviarlo: la planilla de nómina de la clínica

El cifrado de disco protege el equipo. Pero cuando el archivo **sale** del equipo, por correo, memoria USB (*Universal Serial Bus*) o nube, ese cifrado ya no lo acompaña. Para eso se cifra **el archivo mismo**, con una clave propia.

Mira el caso de la clínica. Cada mes Joaquín Ferrer, el administrador, envía por correo al estudio contable externo la planilla de nómina: `nomina-2026-11.xlsx`, con 14 filas, una por empleado, con cargo, cédula, sueldo y cuenta bancaria. Es el dato de empleados del inventario del capítulo 1, y de los más delicados que tiene la clínica. Hay tres maneras de enviarla:

*Diagrama: **La nómina de noviembre por correo.** A: sin protección, quien intercepta el correo obtiene todo. B: archivo cifrado pero con la clave en el mismo correo, quien intercepta obtiene el archivo y la clave y lo abre. C: archivo cifrado y la clave por otro canal (mensaje de texto, *Short Message Service*, SMS, o llamada): quien intercepta el correo solo tiene bytes sin sentido.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-diagrama-2))

La **forma A** es la costumbre de muchas organizaciones: el archivo adjunto, tal cual. Cualquiera con acceso al correo (el servidor de salida, el del estudio, una cuenta comprometida, un reenvío equivocado) lee la nómina entera. La **forma B** parece segura y no lo es: el archivo está cifrado, pero la clave va escrita en el cuerpo del mismo correo. Es como mandar la caja con candado y la llave pegada con cinta en la tapa. La **forma C** es la correcta: el archivo cifrado viaja por correo y la clave llega por **otro canal**, de modo que quien espía uno no tiene el otro.

Cifrar un archivo es fácil. **Excel** y **Word** modernos lo hacen desde el menú (Archivo › Información › Proteger libro › Cifrar con contraseña) y usan AES. **7-Zip** (gratuito y de código abierto) lo hace con cualquier archivo, con AES-256 (AES con una llave de 256 bits). Cuidado con las «protecciones» que no cifran, que son del capítulo 3: la opción de proteger una hoja o la estructura del libro, o poner una contraseña de «solo lectura», **no cifra** nada, solo impide editar con el programa; quien abre el archivo con otro programa lo lee igual.

Tu turno: el laboratorio cifra de verdad la nómina de ejemplo con AES-256 y te deja ser, a la vez, Joaquín y el atacante.

> **Laboratorio interactivo: El caso de la nómina: la clínica envía la planilla por correo de tres formas y mira qué obtiene quien intercepta el correo en cada una**
>
> Elige la forma de envío (A sin protección, B con la clave en el mismo correo, C con la clave por SMS), la clave (la frase de cuatro palabras o `clinica2026`) y qué intercepta el atacante (solo el correo, o también el SMS). Pulsa «Enviar nomina-2026-11». El laboratorio cifra de verdad la planilla de 14 filas con AES-256 y deja que el atacante intente abrirla. Prueba la forma C con la clave corta: el atacante tiene solo el correo y la adivina igual.
>
> El cifrado es real: AES-256 en modo GCM con una llave derivada de la clave (PBKDF2, 100.000 vueltas), calculado en tu navegador con `crypto.subtle`. La sal y el vector de inicio son fijos para que el resultado se repita; en un programa real son al azar. La nómina de ejemplo no tiene nombres, ni cuentas reales. Si el atacante solo tiene el correo, prueba una lista de ocho claves comunes: con la clave corta la adivina, con la frase no.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-lab-1

La tercera prueba del laboratorio enseña lo que muchos olvidan: la **clave** también tiene que ser buena. Una clave corta y previsible como `clinica2026` cae en una lista de claves comunes en segundos, aunque viaje por otro canal. La que usa Joaquín es una **frase de contraseña** (*passphrase*) de cuatro palabras al azar, `ciruela-farol-marea-bisonte`: larga, fácil de decir por teléfono y de recordar, y muy difícil de adivinar. En el capítulo 6 verás por qué cuatro palabras valen más que una contraseña «con símbolos».

### Práctica (en la terminal): Cifra un archivo de prueba con 7-Zip y ábrelo con la clave equivocada

Vas a crear un archivo de prueba (no uses datos reales de ninguna persona), cifrarlo con una clave y ver qué pasa al abrirlo con otra. Instala 7-Zip desde `https://www.7-zip.org/` (Windows) y, si usas macOS o Linux, trabaja con `zip` (viene instalado) y compara. Si nunca abriste una terminal, lee antes [Qué es la terminal](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html).

```
# Windows (PowerShell)
Set-Content -Path prueba.txt -Value "Sueldo de prueba: 1.000 USD"
& "C:\Program Files\7-Zip\7z.exe" a -t7z -mhe=on -p prueba.7z prueba.txt
& "C:\Program Files\7-Zip\7z.exe" l prueba.7z
& "C:\Program Files\7-Zip\7z.exe" x prueba.7z -oabierto

# macOS
echo "Sueldo de prueba: 1.000 USD" > prueba.txt
zip -e prueba.zip prueba.txt
unzip -l prueba.zip
unzip prueba.zip -d abierto

# Linux
echo "Sueldo de prueba: 1.000 USD" > prueba.txt
zip -e prueba.zip prueba.txt
unzip -l prueba.zip
unzip prueba.zip -d abierto
```

Los comandos de creación (`7z a …` con `-p`, y `zip -e`) te piden la clave dos veces (no se muestra al escribir). Usa una frase de prueba, por ejemplo `estrella-lunes-pino-tomate`. Después, en el listado y en la extracción, escribe una clave **equivocada** primero y la buena después. Con la interfaz gráfica de 7-Zip (clic derecho en el archivo › 7-Zip › Añadir al archivo…) eliges el formato `7z`, escribes la contraseña, el método de cifrado `AES-256` y marcas «Cifrar nombres de archivo».

**Qué observar:** con la clave equivocada el programa responde «contraseña incorrecta» o «Wrong password» y no extrae nada: sin la clave el contenido no se puede leer. Pero fíjate en el listado: con `zip -e` el comando `unzip -l` muestra **el nombre del archivo sin pedir ninguna clave**, y con `7z` y la opción `-mhe=on` (cifrar nombres) te la pide también para listar. Es decir: el nombre del archivo puede quedar a la vista según el formato. Y una advertencia: `zip -e` usa el cifrado tradicional del formato ZIP, que es débil (capítulo 3); para algo sensible, prefiere 7-Zip con AES-256.

## Dónde va la clave: nunca en el mismo correo que el archivo

La regla de oro del cifrado en la oficina cabe en una línea: **la clave viaja por un canal distinto al del archivo**. Si el archivo va por correo, la clave va por una llamada, por un mensaje con cifrado de extremo a extremo (capítulo 4) o se acordó antes en persona. El **canal** es el camino: dos correos distintos son dos mensajes pero **un solo canal**, porque quien controla la bandeja del destinatario los ve ambos.

El SMS, el canal del ejemplo, es mejor que el mismo correo y todavía no es el mejor: los mensajes de texto no van cifrados de extremo a extremo y se pueden desviar con el engaño del cambio de tarjeta SIM (que verás en el capítulo 7). Para una nómina, una **llamada** al contador, o un mensaje por una aplicación con cifrado de extremo a extremo (*end-to-end encryption*, E2EE), es más fuerte; y mejor aún si **cada mes se cambia la clave**, de modo que una clave filtrada abra solo un archivo.

Y la clave no es una nota pegada al monitor. Se guarda en un **gestor de contraseñas** (capítulo 6), no en el escritorio ni en un archivo llamado `claves.txt`. Una regla simple para el equipo: ninguna clave de un archivo sensible viaja dentro del mismo mensaje, hilo de correo o carpeta compartida que el archivo.

## La nube: quién tiene las llaves de lo que guardas ahí

«Nube» es una forma amable de decir **el computador de otra empresa**. La clínica guarda su agenda y su facturación en Nube Ejemplo, un proveedor con centros de datos en otro país (de las consecuencias de eso trata el capítulo 11). Casi todos los proveedores grandes cifran en reposo los datos que guardan, con AES-256, **por defecto**. Es importante, y por eso la pregunta que importa es otra: **¿quién tiene la llave?**

*Diagrama: **Dos modelos de nube.** A la izquierda, el proveedor cifra con su propia llave: el disco robado de su centro de datos no sirve, pero el proveedor puede abrir el archivo, y también un juez que se lo ordene, un empleado malicioso o un atacante que le robe las llaves. A la derecha, tú cifras antes de subir, con tu llave: el proveedor guarda bytes sin sentido y no puede leerlos ni entregarlos; a cambio, si pierdes la llave nadie la recupera.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-diagrama-3))

En el modelo habitual, **el proveedor cifra y el proveedor tiene la llave**. Protege contra el robo físico de los discos y contra ciertos errores, pero no contra el propio proveedor ni contra quien le pueda exigir o robar las llaves. Algunos servicios ofrecen que **tú administres la llave** (en el mercado se llama «llaves administradas por el cliente»), con más control pero con el proveedor aún capaz de usarla. En el otro extremo está el cifrado **antes de subir**, con una llave que solo tienes tú, a veces llamado *zero-knowledge* («conocimiento cero»): herramientas como Cryptomator, que cifra una carpeta antes de que la nube la vea, o servicios como Proton Drive y la protección avanzada de datos de iCloud, funcionan así.

La decisión es un equilibrio. Con la llave del proveedor, recuperas tu cuenta si olvidas la contraseña, la nube puede buscar dentro de tus archivos, previsualizar fotos y compartir enlaces. Con tu propia llave, el proveedor no puede ayudarte a recuperar nada, y las funciones de búsqueda y de compartir se complican. Para datos de salud o de nómina conviene **cifrar antes de subir** lo más delicado, o al menos saber con claridad cuál de los dos modelos tiene el servicio que usas. Y un detalle de higiene ajeno al cifrado: una carpeta de la nube compartida con «cualquiera con el enlace» no está protegida por ningún cifrado, porque el que tiene el enlace tiene acceso (es justo lo que sale mal en la brecha del capítulo 14).

## Copias de seguridad: la regla 3-2-1, copias cifradas y probar que se pueden restaurar

Una **copia de seguridad** (*backup*) es una copia de tus datos guardada aparte para recuperarlos si el original se pierde. Se pierde por muchas razones: un disco que falla, un robo, un incendio, un borrado por error y, cada vez más, el *ransomware* (*ransom*, rescate): un programa malicioso que **cifra tus archivos** (con los mismos algoritmos de este capítulo, pero con una llave que solo tiene el atacante) y pide dinero a cambio de la llave. Una copia a la que el ransomware llega queda cifrada también, y entonces no hay a dónde volver.

La regla clásica para repartir las copias se llama **3-2-1** y se atribuye al fotógrafo Peter Krogh, que la propuso para sus archivos digitales; la recogió después, entre otros, una guía de US-CERT (el equipo de respuesta a emergencias informáticas de Estados Unidos) de 2012. Dice: **3** copias de los datos (el original y dos más), en **2** tipos de medio distintos (por ejemplo, el disco del servidor y un disco externo), con **1** copia fuera del sitio (en otra ciudad o en la nube). Cada número cubre un riesgo: tres copias porque dos pueden fallar a la vez; dos medios porque un fallo de fabricación puede afectar a todos los discos de un tipo; una fuera del sitio porque un incendio o un robo se llevan todo lo que está en el local.

*Diagrama: **La regla 3-2-1.** Tres copias: el original en el servidor de la clínica, una copia en un disco externo que se desconecta después de copiar, y una copia cifrada en la nube de otra ciudad, con versiones que no se pueden borrar. Dos medios distintos. Una copia fuera del sitio. Abajo, qué sobrevive a cada desastre y qué se olvida con frecuencia.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-diagrama-4))

Hoy suele añadirse algo que la regla original no decía: que **al menos una copia esté fuera del alcance del ransomware**. Por eso importa la diferencia entre **sincronizar** y **respaldar**. Una carpeta sincronizada con la nube refleja cada cambio: si el ransomware cifra el original, la nube sincroniza los archivos cifrados. Una verdadera copia guarda **versiones** (y mejor aún, versiones **inmutables**, que nadie puede borrar ni modificar durante un tiempo) o queda **desconectada** (un disco que solo se enchufa para copiar y se guarda aparte).

Dos reglas finales, que son las que más se descuidan. **Cifra las copias**: una copia sin cifrar de la historia clínica perdida o robada es una brecha igual que el original. Y **prueba que se puede restaurar**: una copia que nunca se restauró es una esperanza, no una copia. Elige un archivo al azar cada trimestre y recupéralo. Hay clínicas que descubren, el día del desastre, que sus copias llevaban meses fallando sin avisar.

> **Laboratorio interactivo: Simulador de copias 3-2-1: provoca un robo, un incendio y un ransomware y mira qué copias sobreviven**
>
> Elige cómo guarda la clínica sus copias (disco externo conectado o desconectado, nube sincronizada o con versiones inmutables, copias cifradas o no) y provoca los desastres: robo, incendio, ransomware y falla del disco. Las pérdidas se acumulan hasta que pulses «Reiniciar». Prueba dos configuraciones: la que viene por defecto (disco externo siempre conectado y nube sincronizada) y la que cumple la regla completa (disco desconectado y nube con versiones inmutables).
>
> Simulación: elige cómo se guardan las copias y provoca los desastres en el orden que quieras; las pérdidas se acumulan hasta «Reiniciar». Probar con la configuración por defecto, con solo el disco externo y con las tres copias bien hechas, enseña por qué la regla pide tres copias, dos medios y una fuera del sitio.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-lab-2

## Borrar de verdad: papelera, formateo y borrado seguro en discos y en unidades de estado sólido

Cuando un equipo se vende, se regala o se tira, los datos que contiene deberían quedar **ilegibles**. Y casi nunca lo son, porque «borrar» en un computador no destruye los datos: **quita el aviso de dónde están**. Es como romper el índice de una biblioteca y dejar los libros en las estanterías: nadie los encuentra con facilidad, pero siguen ahí hasta que otro libro ocupe el lugar.

*Diagrama: **Niveles de borrado.** Mandar a la papelera: el archivo sigue entero. Vaciar la papelera: se pierde la ruta, los datos siguen en el disco y programas gratuitos los recuperan. Formateo rápido: se borra el índice, no los datos. Cifrar y destruir la llave (o sobrescribir, en discos duros): casi imposible de recuperar. Destruir el medio: no se recupera.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html#05-diagrama-5))

Las etapas del diagrama, de más fácil a más difícil de recuperar. La **papelera** guarda el archivo intacto. **Vaciarla** libera el espacio pero no sobrescribe el contenido. El **formateo rápido** de un disco borra la tabla de contenido y deja los datos. Con **discos duros mecánicos** (*HDD*), una verdadera solución es **sobrescribir** todo el disco con datos al azar, una vez o más.

En los **discos de estado sólido** (*solid-state drive*, SSD: los de los portátiles y teléfonos actuales) sobrescribir **no es fiable**: el disco reparte las escrituras entre sus celdas para que no se gasten y guarda copias en lugares que el sistema no ve. La solución moderna es otra: si el disco **estuvo cifrado desde el principio**, basta destruir la llave y todo su contenido queda como bytes sin sentido, algo que se llama **borrado criptográfico** (*cryptographic erase*). Por eso el cifrado de disco de la primera sección también ayuda al final de la vida del equipo. Los fabricantes de SSD ofrecen además órdenes propias de borrado seguro (*secure erase* o *sanitize*), y los sistemas traen la función en un menú: «Restablecer este equipo» con la opción de limpiar la unidad en Windows, «Borrar contenido y ajustes» en los Mac con chip de Apple y en el iPhone, y «Restablecer datos de fábrica» en Android, que en un teléfono cifrado destruye las llaves.

Hay un marco de referencia público: la guía **NIST SP 800-88** (del Instituto Nacional de Estándares y Tecnología de Estados Unidos, *National Institute of Standards and Technology*; SP es *Special Publication*, publicación especial; de 2014, revisada en septiembre de 2025 en su Revisión 2) distingue tres niveles: **limpiar** (*clear*, sobrescribir con las herramientas normales), **purgar** (*purge*, un borrado que resiste técnicas de laboratorio, como el borrado criptográfico o la orden de borrado seguro del fabricante) y **destruir** (*destroy*, dejar el medio inutilizable, por ejemplo triturándolo). Para una clínica, un equipo con historias clínicas que se retira merece, al menos, el cifrado desde el principio y un borrado seguro antes de salir; si no hay certeza, se destruye. Cuánto tiempo hay que conservar y cuándo borrar cada dato lo decide la política de retención del capítulo 12.

> **Un caso real.** En 2010, una cadena de televisión de Estados Unidos compró una fotocopiadora usada que una aseguradora de salud, Affinity Health Plan, había alquilado y devuelto. Los discos duros internos de la máquina, que guardan una imagen de cada hoja copiada, todavía contenían información médica de unas 344.000 personas. La aseguradora avisó a la autoridad y en agosto de 2013 el Departamento de Salud de ese país anunció un acuerdo por 1.215.780 dólares: la entidad no había borrado esos discos antes de devolver las máquinas. Es el mismo error de la papelera, a escala: nadie pensó que una fotocopiadora tuviera disco, y nadie lo borró.

## Lo que te llevas

**Cifra lo que guardas y lo que envías, y manda la clave por un canal distinto al del archivo.** El cifrado de disco protege el equipo apagado o bloqueado (BitLocker, FileVault, LUKS), y tu teléfono ya viene cifrado: lo que falta es un código largo. Para un archivo que sale del equipo, como la nómina, se cifra el archivo y la clave viaja por otro canal, y la clave debe ser buena. En la nube, la pregunta es quién tiene la llave. Las copias siguen la regla 3-2-1, con una fuera del alcance del ransomware, cifradas y con restauración probada. Y borrar no destruye: en un disco de estado sólido la salida es cifrar desde el principio y destruir la llave.

## Pruébate

### Pruébate

- **La contraseña de Windows de un portátil perdido es muy buena. ¿Protege el disco si no está cifrado?**
  Respuesta: No. La contraseña protege la entrada por el sistema; quien saca el disco y lo conecta a otro computador lo lee entero. Solo el cifrado de disco lo protege.
- **¿Qué protege el cifrado de disco y qué no?**
  Respuesta: Protege el equipo apagado o bloqueado. No protege si la sesión está abierta, porque con ella el disco ya está abierto para quien use el equipo.
- **Joaquín envía la nómina cifrada y escribe la clave en el cuerpo del mismo correo. ¿Qué lograron él y el atacante?**
  Respuesta: Joaquín no logró nada: el atacante que intercepta el correo obtiene archivo y clave y lo abre. El cifrado era bueno y el canal no.
- **¿Por qué la clave `clinica2026` es mala aunque viaje por otro canal?**
  Respuesta: Porque es corta y previsible: está entre las claves que se prueban primero, y quien tiene el archivo cifrado puede adivinarla sin necesitar el SMS.
- **Una nube cifra todo en reposo con AES-256. ¿Puede el proveedor leer tus archivos?**
  Respuesta: Normalmente sí, porque tiene la llave. Solo no puede si cifras tú antes de subir, con una llave que solo tienes tú.
- **¿Qué significa la regla 3-2-1 y qué riesgo agrega el ransomware?**
  Respuesta: Tres copias, en dos tipos de medio, una fuera del sitio. El ransomware agrega que al menos una copia debe estar fuera de su alcance (desconectada o inmutable), porque una copia sincronizada o conectada también se cifra.
- **Vaciaste la papelera de tu portátil con datos de pacientes y lo regalas. ¿Están borrados?**
  Respuesta: No: quedó solo el aviso de dónde estaban, y programas gratuitos los recuperan. Hay que cifrar el disco desde el principio y borrar con una función de borrado seguro, o destruir el medio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un TPM y qué hace con la llave de BitLocker cuando el sistema arranca?
   Pista: busca «TPM BitLocker PCR».
2. ¿Qué diferencia hay entre «cifrado en reposo» y «cifrado en uso» y qué es la computación confidencial?
   Pista: busca «confidential computing enclave».
3. ¿Por qué el borrado seguro de un SSD con TRIM no es lo mismo que sobrescribir un disco duro?
   Pista: busca «SSD wear leveling secure erase».
4. Con el portátil dormido (no apagado), ¿puede alguien sacar la llave del disco de la memoria, y qué se hace para evitarlo?
   Pista: busca «cold boot attack disk encryption hibernation».
5. ¿Qué significa que una copia de seguridad sea «inmutable» y cómo se logra en la nube?
   Pista: busca «object lock immutable backup».

## Para saber más

### Para saber más

- [NIST SP 800-88 Revisión 2: Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final) · la guía de referencia para borrar y destruir medios, en inglés
- [NCSC (Reino Unido): Mitigating malware and ransomware attacks](https://www.ncsc.gov.uk/guidance/mitigating-malware-and-ransomware-attacks) · copias fuera de línea y cómo protegerse del ransomware, en inglés
- [7-Zip](https://www.7-zip.org/) · el programa gratuito de la práctica, con cifrado AES-256
- [Cryptomator](https://cryptomator.org/) · cifrado de carpetas antes de subirlas a cualquier nube, en inglés
- [Línea de comandos: qué es la terminal](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html) · para quien nunca abrió una terminal

---

# Contraseñas que no se adivinan ni se repiten

*La mayoría de las filtraciones empiezan con una cuenta, y la mayoría de las cuentas se pierden por una contraseña débil o repetida. Este capítulo explica, con dibujos y sin fórmulas, cómo se pierde una contraseña (filtrada, adivinada o probada en muchos sitios), por qué la longitud vale más que los símbolos, qué es una frase de contraseña, cómo debe guardarla un sistema para que una filtración no entregue las claves, por qué repetirla es el error que lo abre todo y cómo un gestor de contraseñas resuelve el problema. En dos laboratorios mides cuánto tarda en adivinarse una contraseña y miras cuántas cuentas abre una sola clave filtrada de un foro de recetas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cómo se pierden las contraseñas: filtraciones, adivinanza y relleno de credenciales

Una **contraseña** (*password*) es un secreto que le demuestra a un sitio que eres tú. Su problema es el de cualquier secreto: solo sirve mientras nadie más lo sepa. Y se pierde de tres maneras que conviene separar, porque cada una pide una defensa distinta.

> **Imagínalo así.** Piensa en la llave de tu casa. La primera manera de perderla es que **otro la pierda por ti**: dejaste una copia al portero del edificio y alguien le roba el llavero (una filtración). La segunda es que alguien **pruebe llaves** en tu cerradura hasta que una gire (adivinanza). La tercera es que usaste la **misma llave para la casa, la bodega y el buzón**: si el ladrón se queda con la de la bodega, probará esa misma en tu puerta (relleno de credenciales).

Con las palabras técnicas, las tres son:

- **Filtración** (*data breach*): un sitio guardó mal sus datos y alguien se llevó la base de usuarios. Tu contraseña no la perdiste tú: la perdió el portero. Es la más frecuente y la que menos controlas.
- **Adivinanza** (*guessing*): probar contraseñas hasta acertar. Hay dos tipos y la diferencia es enorme. En el **ataque en línea** (*online attack*) se prueba en el formulario del sitio, que puede bloquear la cuenta tras unos pocos intentos. En el **ataque sin conexión** (*offline attack*), el atacante ya tiene un archivo robado con las contraseñas guardadas y las prueba en su propio computador, sin que nadie lo bloquee, a la velocidad de sus tarjetas gráficas.
- **Relleno de credenciales** (*credential stuffing*): tomar pares de correo y contraseña robados en un sitio y probarlos, con un programa, en muchos otros. No adivina nada: apuesta a que repetiste la clave.

*Diagrama: **Tres caminos para perder una contraseña.** Arriba, tú con tu contraseña. Camino 1, la filtración: un sitio la guarda y se la roban junto con toda su base. Camino 2, la adivinanza: el atacante prueba claves, en línea contra el formulario (el sitio puede bloquear) o sin conexión contra un archivo robado (nadie lo frena). Camino 3, el relleno de credenciales: la clave filtrada del primer sitio se prueba en otros diez. Los tres terminan en lo mismo: alguien entra a tu cuenta sin que tú hayas hecho nada raro.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-diagrama-1))

Hay una cuarta manera que no es técnica: que **tú se la entregues** a un sitio falso o a una voz convincente por teléfono. Ese es el engaño (*phishing*) y es el tema del [capítulo 8](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html). Aquí vemos lo que pasa cuando nadie te engañó.

> **Un caso real.** En 2012 le robaron a una red social profesional su base de usuarios. Las contraseñas estaban guardadas con una función antigua, sin ningún ingrediente extra por usuario (más abajo verás qué es). Los datos salieron a la venta en 2016: según el servicio Have I Been Pwned, unos 164 millones de correos con su contraseña, y buena parte de esas contraseñas se descifró con rapidez, porque el método de guardado era débil. Cuatro años después del robo, millones de personas seguían usando esa misma clave en otros sitios, y eso fue lo que la hizo valiosa para quien la compró.

Cómo se rompen las contraseñas por dentro, con las herramientas de quien ataca, es tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html). Este capítulo mira el otro lado: qué haces tú, y qué debe hacer un sitio, para que esa filtración no te cueste la cuenta.

## Qué hace fuerte a una contraseña: longitud antes que símbolos

Una contraseña es fuerte si adivinarla **cuesta demasiado**. No si «parece» difícil: si de verdad exige probar una cantidad enorme de posibilidades. Imagina un candado de maleta con ruedas de dígitos. Con tres ruedas hay 1.000 combinaciones y lo abres en un rato. Cada rueda que agregas multiplica el trabajo por diez, y con diez ruedas ya son 10.000 millones. **Agregar una rueda pesa más que complicar una**: por eso el largo manda.

Con una contraseña es igual. Cada carácter nuevo multiplica el trabajo del atacante por el número de caracteres posibles en esa posición (unas 95 posibilidades si se permite todo lo que hay en el teclado). Poner un símbolo en una clave de ocho caracteres hace que cada posición tenga más opciones; poner **cuatro caracteres más** multiplica por 95 cuatro veces. El segundo cambio es mucho más fuerte que el primero.

Pero hay una trampa, y es la mitad del tema: eso solo vale si la contraseña **parece azar de verdad**. Las personas no escogemos al azar. Ponemos una palabra, la primera letra en mayúscula, un número al final (casi siempre el año o `123`) y un signo de cierre (casi siempre `!`). Los atacantes lo saben y lo prueban primero. Por eso `P@ssw0rd!`, que cumple todas las reglas viejas (mayúscula, número, símbolo, nueve caracteres), cae casi al instante: es la palabra *password* con las sustituciones que todo el mundo conoce (`@` por `a`, `0` por `o`) y un signo al final, y esa lista de trucos está en los **diccionarios** de contraseñas que usan los atacantes (un **ataque de diccionario**, *dictionary attack*, prueba primero las contraseñas más usadas y sus variantes, y después el resto).

Para medir de forma honesta, el laboratorio usa el modelo de tiempos del curso, que resume la tabla siguiente. Son tres escenarios, todos con velocidades redondeadas, como órdenes de magnitud de una tarjeta gráfica actual y no como medición exacta:

| Escenario | Velocidad del atacante |
|---|---|
| En línea, contra un sitio que bloquea tras varios intentos | 100 intentos por hora |
| Sin conexión, contra contraseñas guardadas con un hash rápido (**MD5** o **SHA-1**, *Message Digest 5* y *Secure Hash Algorithm 1*, funciones antiguas y veloces, sin sal) | 10.000 millones por segundo (10¹⁰) |
| Sin conexión, contra contraseñas guardadas con un hash lento y bien configurado (bcrypt o Argon2) | 10.000 por segundo (10⁴) |

El **tiempo medio** para acertar es la mitad del tiempo que tomaría probar todas las posibilidades, porque en promedio se acierta a mitad de camino. En el laboratorio, escribe una contraseña y mira los tres tiempos a la vez. El medidor no se deja engañar por los símbolos: primero busca la contraseña en una lista de claves comunes y sus variantes, y solo después cuenta caracteres.

> **Laboratorio interactivo: Medidor honesto: escribe una contraseña y mira cuánto tardaría en adivinarse con los tres tipos de ataque, y por qué `P@ssw0rd!` cae en segundos y `caballo-tostada-nube-lápiz` no**
>
> Escribe una contraseña de prueba (nunca una real: el laboratorio no envía nada, pero no hay razón para arriesgarla) o pulsa un ejemplo. El medidor calcula tres estimaciones y se queda con la más baja, que es la que usaría un atacante inteligente: la contraseña en una lista corta de claves comunes con sus variantes, como frase de palabras, y por fuerza bruta carácter a carácter. Prueba primero `P@ssw0rd!`: cae al instante en los dos ataques sin conexión aunque tenga símbolos. Después prueba `caballo-tostada-nube-lápiz`: con palabras sorteadas, tarda unos 2 días contra un hash rápido y unos 5.800 años contra uno lento. Cambia el origen de las palabras a «elegidas por mí» y mira cuánto se debilita.
>
> Todo corre en tu navegador. Modelo del curso: en línea, 100 intentos por hora; sin conexión contra un hash rápido (MD5 o SHA-1 sin sal), 10.000 millones por segundo; contra un hash lento (bcrypt o Argon2), 10.000 por segundo. Son órdenes de magnitud de una tarjeta gráfica actual, no mediciones exactas. El tiempo medio es la mitad del espacio entre la velocidad. La lista de claves comunes del laboratorio es corta (unas 80 entradas); la de un atacante real tiene millones.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-lab-1

Dos cosas que el laboratorio muestra y que vale la pena fijar. Primero: contra un hash lento, hasta una contraseña corta aguanta años, y contra un hash rápido hasta cuatro palabras sorteadas se pueden romper en un par de días. **Quien guarda la contraseña importa tanto como quien la elige.** Segundo: ocho caracteres sorteados de los 95 del teclado y cuatro palabras sorteadas de una lista de 7.776 dan casi lo mismo, unos 52 bits de «azar» (cada bit extra duplica el trabajo del atacante, como lanzar una moneda más). La diferencia es que `x#9Kp@2q` no se recuerda y cuatro palabras sí.

*Diagrama: **Cuánto tarda en adivinarse, según cómo se guardó.** Barras en escala logarítmica (cada marca es diez veces más) del tiempo medio de adivinanza de siete contraseñas contra un hash rápido y contra uno lento. `P@ssw0rd!` queda al nivel del suelo con los dos. Ocho caracteres al azar sobreviven años contra el hash lento, pero solo unos 4 días contra el rápido. Cuatro palabras sorteadas dan 2 días y 5.800 años. Cinco palabras suben a 45 años y 45 millones de años. Seis palabras (350.000 años contra el hash rápido) y doce caracteres al azar (860.000 años) pasan de cualquier horizonte práctico.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-diagrama-2))

## Frases de contraseña: cuatro palabras al azar

Una **frase de contraseña** (*passphrase*) es una contraseña hecha de palabras: `ciruela-farol-marea-bisonte`. El truco no está en que sean palabras. Está en que **las palabras salgan de un sorteo** y no de tu cabeza. Si piensas «cuatro palabras que me gusten», escogerás cosas como `mi-perro-rex-2020`, y los atacantes ya prueban esas combinaciones. Si las sorteas con dados o con un programa de una lista de 7.776 palabras (la lista larga de la **EFF**, *Electronic Frontier Foundation*, una organización de defensa de los derechos digitales), cada palabra tiene 7.776 posibilidades, y con cuatro hay 7.776 × 7.776 × 7.776 × 7.776, unos 3.700 billones de frases posibles (3,7 × 10¹⁵, o unos 51,7 bits).

La frase tiene tres virtudes: es larga (la defensa que más pesa), se puede recordar (una imagen: una ciruela junto a un farol, en la marea, con un bisonte) y se puede escribir en un teléfono sin sufrir. Su defecto, que el modelo del laboratorio deja ver: cuatro palabras no alcanzan si el sitio guardó mal tu clave. Para la **clave maestra** de tu gestor de contraseñas (más adelante), que protege todo lo demás y que sí debe aguantar el peor caso, usa **cinco o seis**. Con cinco palabras el hash rápido ya tarda unos 45 años, y con seis, cientos de miles.

El sitio de la EFF lo explica con dados de verdad: se tiran cinco dados por palabra y se busca el número en la lista. Existen listas equivalentes en español. Lo importante es el sorteo, no la lista.

### Práctica (en la terminal): Sortea una frase de contraseña con el generador de tu propio computador

Vas a usar un programa de una línea que elige cuatro palabras al azar de la lista larga de la EFF. Solo descarga una lista pública y no cambia nada de tu equipo (en macOS hay que instalar antes una herramienta). Si nunca abriste una terminal, mira primero [Línea de comandos](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html).

```
# Windows (PowerShell)
$p = (Invoke-WebRequest https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt).Content -split "`n" | Where-Object { $_ } | ForEach-Object { ($_ -split "`t")[1].Trim() }
(1..4 | ForEach-Object { $p[[System.Security.Cryptography.RandomNumberGenerator]::GetInt32($p.Count)] }) -join "-"

# macOS
brew install coreutils
curl -s https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt | cut -f2 | gshuf -n 4 | paste -sd- -

# Linux
curl -s https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt | cut -f2 | shuf -n 4 | paste -sd- -
```

En Windows, escribe las dos líneas una tras otra en la misma ventana de PowerShell (la primera guarda la lista y la segunda sortea). En macOS, `shuf` no viene incluido: `brew install coreutils` (Homebrew es un instalador de programas) lo trae con el nombre `gshuf`.

1. Ejecuta el comando dos o tres veces y mira que cada vez salen cuatro palabras distintas.
2. Pega una de las frases en el laboratorio de arriba (con el origen «sorteadas al azar») y compara su tiempo con el de `ciruela-farol-marea-bisonte`.

**Qué observar:** que la frase no tiene ninguna relación contigo ni entre sí, y que aun así la recordarías con una imagen. Que el laboratorio la califica igual que a las otras de cuatro palabras (unos 51,7 bits): lo que protege es el sorteo, no las palabras que salieron. Usa una frase generada aquí **solo para probar**: una contraseña que aparece en pantalla de un tutorial ya no es secreta.

## Cómo debe guardarlas un sistema: hash con sal y lento, nunca en texto plano (la implementación está en Backend y APIs; romperlas, en Seguridad informática)

Hasta aquí hablamos de lo que haces tú. Ahora, del otro lado: qué hace el sitio con tu contraseña apenas la escribes. Hay tres maneras, de la peor a la mejor.

La peor es guardarla **en texto plano** (*plain text*): la base de datos dice `ciruela-farol-marea-bisonte` tal cual. Quien se lleve la base, se lleva todas las claves, y además las puede leer cualquier empleado con acceso. Nadie debería hacerlo hoy, y todavía ocurre.

La segunda es guardar su **hash** (*hash*, función de resumen): una huella digital de la contraseña, como la que viste en el [capítulo 3](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html). La función convierte `ciruela` en una cadena como `8f3a…`, y no hay forma de devolverla a la palabra. Para comprobar tu clave, el sitio calcula el hash de lo que escribiste y lo compara con el que guardó. Pero hay dos problemas. Si dos personas tienen la misma contraseña, tienen el mismo hash, y el atacante puede calcular el hash de las 10 millones de claves más usadas una sola vez y buscar coincidencias en toda la base. Y si la función es rápida (MD5 y SHA-1 son de las viejas, hechas para ser veloces), el atacante prueba miles de millones por segundo.

La tercera es la correcta, y lleva dos ingredientes:

- La **sal** (*salt*): un texto al azar, distinto para cada persona, que se mezcla con la contraseña antes de calcular el hash. No es secreta: se guarda junto al hash. Su trabajo es que dos personas con la misma clave tengan hashes distintos y que el atacante deba atacar **cada cuenta por separado**, sin poder reutilizar nada.
- Un **hash lento** (*slow hash*, o función de derivación de claves, *key derivation function*): una función hecha a propósito para tardar, por ejemplo una décima de segundo. A ti, que inicias sesión una vez, no te molesta. A quien prueba miles de millones de claves, lo vuelve imposible: de 10.000 millones por segundo con un hash rápido se baja a unos 10.000 por segundo. Las funciones recomendadas hoy son **Argon2id** (que también obliga a usar memoria, lo que encarece los ataques con tarjetas gráficas), **bcrypt** y **scrypt**, y, para cumplir ciertas normas, **PBKDF2** (*Password-Based Key Derivation Function 2*). La hoja de recomendaciones de OWASP (*Open Worldwide Application Security Project*, una comunidad que publica guías de seguridad web) prefiere Argon2id.

*Diagrama: **Tres maneras de guardar la misma contraseña.** En texto plano, la base muestra la clave tal cual: quien la roba, la lee. Con un hash rápido y sin sal, la base muestra una huella; dos personas con la misma clave tienen la misma huella y el atacante prueba miles de millones por segundo. Con sal y hash lento (por ejemplo Argon2id), la base guarda la sal y la huella; el servidor, al iniciar sesión, mezcla la sal con lo que escribiste, calcula el hash lento y compara. El atacante que roba la base debe atacar cada cuenta por separado y a unos 10.000 intentos por segundo.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-diagrama-3))

Una consecuencia práctica: **tú no puedes comprobar cómo guarda tu clave un sitio**, y no deberías tener que hacerlo. Por eso las tres defensas que sí dependen de ti importan tanto: contraseña larga, contraseña única y segundo factor (el tema del [capítulo 7](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html)). Una forma de saberlo, aunque sea a la mala: si un sitio te manda tu contraseña por correo cuando dices que la olvidaste, la tiene en texto plano o en algo reversible, y debes dejar de usarlo.

En la clínica de ejemplo hay un portal para pacientes (`portal.clinica.ejemplo.com`) con unas 3.200 cuentas. Quien lo mantiene, el técnico de sistemas externo, decide cómo se guardan esas contraseñas. La pregunta que debe hacerle la clínica no es «¿cifran las contraseñas?», sino «¿guardan sal y un hash lento como Argon2id o bcrypt, y revisan cada contraseña nueva contra las listas de claves filtradas?». Cómo se programa eso, con código, está en [Backend y APIs](https://aaramirez.github.io/backend/11-autenticacion.html).

## El problema real es repetir: una filtración abre todas tus cuentas

Una contraseña de 20 caracteres sorteados no sirve de nada si la usas en doce sitios. La razón es el relleno de credenciales. Cuando un sitio pequeño y descuidado (un foro de recetas, por ejemplo) pierde su base, el atacante no necesita adivinar nada: toma el par «tu correo y tu clave» y lo prueba en correo, redes, tiendas, bancos y aplicaciones de transporte, con un programa, a miles por minuto. Si repetiste la clave, entra. No importa qué tan buena era: fue robada.

Hay un detalle que lo agrava: **el correo es la llave de las demás cuentas**. Casi todos los sitios tienen un botón «olvidé mi contraseña» que manda un enlace al correo. Quien entra al correo puede reiniciar la clave de todo lo demás, aunque esas otras cuentas tuvieran una contraseña única.

*Diagrama: **El efecto dominó del relleno de credenciales.** Un foro de recetas se filtra y su base trae tu correo y tu contraseña. El atacante prueba ese par en diez servicios: en seis repetiste la contraseña y entra; en cuatro la tenías distinta y no entra. Si el correo está entre los seis y no tiene segundo factor, el atacante usa «olvidé mi contraseña» y reinicia también las otras cuatro cuentas. Un segundo factor en el correo corta la cadena en el primer eslabón.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-diagrama-4))

El siguiente laboratorio lo simula con diez servicios y un lector que repite la misma contraseña en seis de ellos. Mira lo que pasa con y sin contraseñas únicas, y con y sin segundo factor en el correo.

> **Laboratorio interactivo: Relleno de credenciales: una contraseña filtrada de un foro de recetas probada contra diez servicios simulados; mira cuántas cuentas abre con y sin contraseñas únicas**
>
> Cada servicio tiene dos casillas: «repite la contraseña del foro» y «segundo factor». Por defecto el lector repite la clave en seis de los diez y no usa segundo factor en ninguno. Pulsa «Paso» para que el atacante pruebe un servicio a la vez, o «Probar todos». Con la configuración por defecto abre 6 de 10 con la clave filtrada. Activa el segundo factor en el correo: baja a 5. Pulsa «Todas únicas (con gestor)»: quedan 0. Fíjate también en la línea del efecto dominó: si el correo cae, el atacante reinicia las contraseñas de los servicios que no tienen segundo factor.
>
> Simulación sin azar y sin red: el atacante prueba los servicios siempre en el mismo orden. La contraseña del foro es la misma que el lector usa en los servicios marcados; si una cuenta tiene segundo factor, la clave correcta no basta para entrar. El «efecto dominó» supone que el atacante, con el correo abierto, usa «olvidé mi contraseña» en los servicios que no tienen segundo factor.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-lab-2

Las dos cifras que quedan del laboratorio resumen el capítulo: **con contraseñas repetidas se abren 6 cuentas de 10; con una distinta por cuenta, ninguna** (fuera del foro mismo, que ya estaba perdido). Esa diferencia, y no el largo ni los símbolos, es lo que separa una filtración ajena de un problema tuyo.

> **En la práctica.** Las dos recepcionistas de la clínica entraban al sistema de agenda con una sola cuenta compartida, `recepcion`, y la contraseña pegada en un papel en el monitor. Parece cómodo, pero tiene tres problemas: cualquiera que pase por la sala de espera la ve; si una recepcionista se va, la clínica cambia la clave de todos; y, sobre todo, el registro de accesos (quién abrió cada historia clínica y cuándo, uno de los metadatos del [capítulo 1](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html)) deja de servir, porque todas las entradas dicen «recepcion». La solución es una cuenta por persona, cada una con su contraseña única guardada en un gestor, no en un papel.

## Gestores de contraseñas: cómo funcionan y qué pasa si pierdes la clave maestra

Si debes tener una contraseña única y larga por cada cuenta (hoy casi todas las personas tienen decenas), la memoria no alcanza. Para eso existe el **gestor de contraseñas** (*password manager*): una caja fuerte digital que genera, guarda y rellena contraseñas por ti. Tú recuerdas **una sola**, la **clave maestra** (*master password*).

> **Imagínalo así.** Piensa en una caja fuerte de hotel con una sola combinación: la tuya. Adentro hay un llavero con una llave distinta para cada puerta. No memorizas las cien llaves; memorizas la combinación de la caja. Y si alguien se roba la caja entera del hotel, no puede abrirla sin tu combinación.

Por dentro: tus contraseñas se guardan en una **bóveda** (*vault*) que se cifra en tu propio dispositivo (idea del [capítulo 3](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html)) con una llave derivada de tu clave maestra mediante un hash lento (el mismo ingrediente de la sección anterior, aquí en tu favor). Lo que se sincroniza entre tus dispositivos es la bóveda ya cifrada: el servicio guarda un bulto ilegible. El gestor rellena solo cuando el sitio coincide con la dirección guardada. Eso tiene una ventaja que se repite en el capítulo de engaños: si el gestor **no ofrece rellenar**, puede que estés en un sitio falso.

*Diagrama: **Cómo funciona un gestor de contraseñas.** Tu clave maestra pasa por un hash lento y produce la llave de la bóveda. La bóveda, cifrada en tu dispositivo, contiene una contraseña única por sitio. Lo que viaja a la nube y a tus otros dispositivos es la bóveda cifrada, nunca tu clave maestra ni las contraseñas legibles. Al entrar a un sitio, el gestor compara la dirección con la guardada y solo entonces rellena. Si pierdes la clave maestra y no hay recuperación, nadie, ni el servicio, puede abrir la bóveda.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html#06-diagrama-5))

Hay tres clases de gestor, y vale la pena conocerlas como ejemplos del mercado:

- **Los del navegador y del sistema**: el administrador de contraseñas de Google (en Chrome y Android), las Contraseñas de Apple (en iPhone, iPad y Mac), el de Microsoft Edge y el de Firefox. Ya vienen instalados, rellenan solos y avisan de las repetidas y filtradas. Su límite es que atan tus contraseñas a un ecosistema.
- **Los independientes**: Bitwarden (de código abierto), 1Password, Proton Pass y otros. Funcionan en cualquier sistema y tienen funciones para compartir con una familia o un equipo.
- **Los locales**: KeePassXC guarda la bóveda en un archivo en tu computador, sin servidor. Máximo control, y la sincronización y la copia de seguridad quedan en tus manos.

**¿Qué pasa si pierdes la clave maestra?** Depende. En los gestores donde el servicio **no puede leer** tu bóveda (la mayoría de los independientes), no hay botón de «olvidé mi contraseña» que sirva: es la contrapartida de que nadie más pueda abrirla. Por eso, al crearla, se guarda un **kit de emergencia** o una **clave de recuperación**, impreso o escrito a mano, en un lugar seguro y fuera del teléfono (en un cajón con llave, no en la misma carpeta de documentos). En los del navegador y del sistema, la recuperación pasa por tu cuenta de Google o de Apple, y por eso esa cuenta merece el mejor segundo factor que tengas.

¿Y si los atacan a ellos? Es el riesgo de poner todos los huevos en una sola canasta. La bóveda cifrada, con una clave maestra larga y un hash lento, es el escenario más resistente que existe para guardar secretos; un gestor sin clave larga o sin segundo factor sí es un riesgo. Por eso la clave maestra es la única que debe ser una frase de cinco o seis palabras sorteadas.

### Práctica (en el navegador): Comprueba si tu correo apareció en filtraciones conocidas, con Have I Been Pwned

Have I Been Pwned (haveibeenpwned.com) es un servicio gratuito que reúne bases filtradas y te dice si tu correo está en alguna. Escribe **solo tu correo**, nunca tu contraseña en este paso. Es seguro: el servicio no te pide registro para consultar un correo.

1. Abre haveibeenpwned.com, escribe tu dirección de correo en el campo de arriba y pulsa «Check».
2. Si aparece «Good news», prueba con otros correos que hayas usado (el de la universidad, uno viejo).
3. Si aparecen filtraciones, anota de cada una el nombre del sitio, el año y los **datos expuestos** (contraseñas, teléfonos, direcciones).
4. Entra a esos sitios, si todavía tienes cuenta, y cambia la contraseña por una única, de un gestor.

**Qué observar:** en cuántas filtraciones apareces, de qué años son y si entre los datos expuestos están contraseñas. Una filtración de hace diez años cuenta: la gente repite claves por años. Si tu correo no aparece, no significa que no te hayan filtrado: significa que ese servicio no lo ha visto.

### Práctica (práctica): Busca en el gestor de contraseñas de tu navegador o teléfono la revisión de seguridad

Casi todos los gestores incluidos en el sistema tienen una pantalla que compara tus contraseñas con listas de filtraciones y cuenta cuántas repites. Es de solo lectura, sobre tus propias contraseñas. Los nombres de los menús cambian entre versiones; esta es la ruta general en cada sistema.

1. En Android, abre Ajustes y busca «Administrador de contraseñas» (suele estar en Google). En Chrome del computador, abre `passwords.google.com` e inicia sesión. Busca «Comprobación de contraseñas» o «Password Checkup».
2. En iPhone y iPad, abre la app **Contraseñas** (en versiones anteriores, Ajustes › Contraseñas) y entra en «Seguridad».
3. En Edge, abre Configuración › Perfiles › Contraseñas y busca el monitor de contraseñas; en Firefox, el panel de «Contraseñas» muestra las cuentas con filtraciones.
4. Anota cuántas contraseñas aparecen como **repetidas**, **débiles** y **filtradas**.

**Qué observar:** cuántas de tus contraseñas repites y cuántas aparecen en filtraciones conocidas. El orden para arreglarlas: primero el correo, después el banco y las cuentas de dinero, y luego el resto. Cambia cada una por una que genere el gestor.

## Las reglas que ya no se recomiendan: cambios cada 90 días y la letra mayúscula obligatoria (NIST SP 800-63B)

Durante años, las normas dijeron lo contrario de lo que sabemos hoy: cambia la clave cada 90 días, usa mayúscula, número y símbolo. Es lo que verás todavía en muchos sitios y en muchas empresas. La guía del **NIST** (*National Institute of Standards and Technology*, instituto de estándares de Estados Unidos) sobre identidad digital, la **SP** (*Special Publication*, publicación especial) 800-63B, [revisión 4, de julio de 2025](https://pages.nist.gov/800-63-4/sp800-63b.html), cambió el consejo con lo que la experiencia enseñó. Dice, entre otras cosas:

- **Una longitud mínima**, no de símbolos: 15 caracteres para una contraseña que sea el único factor, y 8 si va con otro factor. Y permitir al menos 64, para que quepan las frases.
- **Nada de reglas de composición**: no exigir mezclar mayúsculas, números y símbolos. Las personas responden de forma predecible (`Password1!`), y el resultado no es más difícil de adivinar.
- **Nada de cambios periódicos**: solo cambiarla si hay evidencia de que se filtró. Cambiarla cada 90 días lleva a `Verano2025!`, `Otoño2025!`, `Invierno2025!`.
- **Comparar cada contraseña nueva con una lista** de las más usadas y de las que ya se filtraron, y rechazarla si aparece.
- **Aceptar pegar** contraseñas, para que los gestores funcionen, y prohibir las «pistas» de recuperación («¿cómo se llamaba tu mascota?»).

El NIST es una guía del gobierno de Estados Unidos: no obliga a nadie fuera de las agencias federales, pero es la referencia que muchos países y empresas copian. Si en tu empresa todavía exigen cambiar la contraseña cada 90 días, puedes citarla para pedir que lo revisen. Quien la lleva a un sistema ya no pide «una mayúscula»; pide largo, lista de claves filtradas, hash lento y segundo factor.

## Lo que te llevas

**Una contraseña única y larga por cada cuenta, guardada en un gestor, vale más que cualquier regla de símbolos.** Que una sola filtración no te cueste más que esa cuenta.

- La contraseña se pierde por filtración, adivinanza o relleno de credenciales. Contra la primera defiende el sitio; contra las otras dos, tú.
- El largo pesa más que los símbolos, siempre que lo que escribas parezca azar. Cuatro palabras sorteadas para una cuenta; cinco o seis para la clave maestra.
- Un buen sistema guarda sal y un hash lento. Si el sitio lo hace mal, lo único que te queda es que tu clave sea única.
- Repetir es el error que abre todas las cuentas, y el correo es la que más importa.

## Pruébate

### Pruébate

- **¿Por qué `P@ssw0rd!` cae en segundos aunque tenga mayúscula, número y símbolo?**
  Respuesta: Porque no es azar: es una palabra común (*password*) con las sustituciones que todos conocen y un signo al final. Esa lista de variantes está en los diccionarios de los atacantes, que la prueban primero.
- **Cuatro palabras sorteadas y ocho caracteres al azar dan unos 52 bits. ¿Por qué se recomiendan las palabras?**
  Respuesta: Porque dan la misma fuerza pero se pueden recordar y escribir. La fuerza viene del largo y del sorteo, no de los símbolos.
- **¿Qué cambia, para el atacante, que la contraseña esté guardada con sal y un hash lento?**
  Respuesta: Con la sal debe atacar cada cuenta por separado y no puede usar tablas calculadas de antemano; con el hash lento, cada intento cuesta mucho más. Pasa de unos 10.000 millones de intentos por segundo a unos 10.000.
- **En el laboratorio de relleno de credenciales, ¿cuántas cuentas abre una clave filtrada de un foro si la repetiste en 6 de 10 servicios, y cuántas si el correo tiene segundo factor?**
  Respuesta: Abre 6 sin segundo factor; si el correo tiene segundo factor, abre 5. Con contraseñas únicas, ninguna.
- **¿Por qué el NIST ya no recomienda cambiar la contraseña cada 90 días?**
  Respuesta: Porque lleva a variaciones predecibles de la anterior (`Verano2025!`, `Otoño2025!`) y no mejora la seguridad. Solo se cambia si hay evidencia de que se filtró.
- **Pierdes la clave maestra de un gestor donde el servicio no puede leer tu bóveda. ¿Qué pasa y cómo se prepara uno?**
  Respuesta: Nadie puede abrirla, ni el servicio. Se prepara guardando al crearla un kit de emergencia o una clave de recuperación impresa o escrita, fuera del teléfono y en un lugar seguro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **entropía** de una contraseña y por qué se mide en bits?
   Pista: busca «entropía de una contraseña bits».
2. ¿Qué es una **pimienta** (*pepper*) en el almacenamiento de contraseñas y en qué se diferencia de la sal?
   Pista: busca «OWASP password storage pepper».
3. ¿Por qué Argon2id exige **memoria** y no solo tiempo, y qué ventaja le da eso frente a las tarjetas gráficas?
   Pista: busca «Argon2 memory-hard function».
4. ¿Cómo comprueba Have I Been Pwned si una contraseña está filtrada sin recibirla completa?
   Pista: busca «Pwned Passwords k-anonymity».
5. ¿Qué es el **rociado de contraseñas** (*password spraying*): probar una sola clave común contra miles de cuentas? ¿Por qué esquiva el bloqueo tras varios intentos?
   Pista: busca «password spraying vs credential stuffing».

## Para saber más

### Para saber más

- [NIST SP 800-63B-4: Digital Identity Guidelines, Authentication and Authenticator Management (julio de 2025)](https://pages.nist.gov/800-63-4/sp800-63b.html) · la guía vigente sobre contraseñas y su longitud, en inglés
- [Have I Been Pwned](https://haveibeenpwned.com/) · busca tu correo en filtraciones conocidas, en inglés
- [Dados y listas de palabras de la EFF](https://www.eff.org/dice) · cómo sortear una frase de contraseña con dados, en inglés
- [Hoja de la OWASP sobre almacenamiento de contraseñas](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · qué función de hash usar y con qué parámetros, en inglés
- [Seguridad informática, capítulo 8](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html) · cómo se rompen las contraseñas desde el lado del atacante
- [Backend y APIs, capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html) · cómo programar el guardado de contraseñas

---

# Segundo factor y llaves de acceso

*Una contraseña larga y única protege tu cuenta mientras nadie la sepa. El segundo factor protege el día en que alguien la sabe. Este capítulo explica las tres familias de factores, por qué el código por SMS es el más débil, cómo una aplicación autenticadora calcula el mismo código que el servidor sin hablarle, qué son las llaves de acceso (passkeys) y por qué no hay nada que robar en ellas, cómo la huella desbloquea la llave sin viajar al servidor y qué hacer si pierdes el teléfono. Dos laboratorios: uno calcula de verdad el código TOTP con el algoritmo del RFC 6238, y el otro enfrenta el SMS, la aplicación y la llave de acceso a un sitio falso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html.

El material de Computación está en proceso de curado: puede tener errores.

## Algo que sabes, algo que tienes, algo que eres

Un **factor de autenticación** (*authentication factor*) es una forma de demostrar que eres tú. Hay solo tres familias, y conviene conocerlas porque un segundo factor útil siempre es de **otra familia** que la contraseña.

> **Imagínalo así.** Piensa en un cajero automático. Para sacar dinero necesitas la **tarjeta** (algo que tienes) y el **PIN** (*Personal Identification Number*, número de identificación personal; algo que sabes). Quien te roba solo la tarjeta no puede retirar nada, y quien te espía el PIN, tampoco, si no tiene la tarjeta. El segundo factor funciona igual: una contraseña filtrada ya no basta, porque falta lo que está en tu mano.

- **Algo que sabes**: una contraseña, un PIN, una frase de contraseña. Se puede adivinar, filtrar o entregar a un sitio falso (el [capítulo 6](https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html) trata de esto).
- **Algo que tienes**: tu teléfono, una llave física, una tarjeta. Se puede perder, robar o, en el caso de un número de teléfono, clonar (con un cambio de **SIM**, *Subscriber Identity Module*, el chip que guarda tu número).
- **Algo que eres**: tu huella, tu rostro, tu iris. No se pueden cambiar si se filtran, y por eso se usan solo para desbloquear un dispositivo.

La **autenticación de dos factores** (*two-factor authentication*, 2FA; en lo cotidiano, «verificación en dos pasos») usa dos factores; la **autenticación multifactor** (*multi-factor authentication*, MFA) usa dos o más. Lo que cuenta es la **familia**, no el número de pasos: una contraseña y una pregunta secreta («¿cómo se llamaba tu mascota?») son las dos «algo que sabes», y lo que roba una suele robar la otra.

*Diagrama: **Las tres familias de factores.** Algo que sabes (contraseña, PIN, frase), algo que tienes (teléfono, llave física, tarjeta) y algo que eres (huella, rostro, iris), cada una con su punto débil. Debajo, la regla: dos factores valen solo si son de familias distintas. Contraseña más código del teléfono sí cuenta; contraseña más pregunta secreta no.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-diagrama-1))

¿Cuánto ayuda? Un estudio de Google de 2019, con datos de sus propias cuentas, midió qué proporción de ataques frena cada método cuando el atacante ya tiene la contraseña. Un código por **SMS** (*Short Message Service*, servicio de mensajes cortos, el mensaje de texto) bloqueó el 100 % de los ataques automatizados, el 96 % de los de *phishing* masivo y el 76 % de los dirigidos a una persona. Las confirmaciones en el teléfono llegaron al 100 %, 99 % y 90 %. Y entre quienes usaban solo llaves de seguridad físicas, ninguna persona cayó en un *phishing* dirigido durante el estudio. Conclusión práctica: **cualquier segundo factor es mucho mejor que ninguno**, y los más fuertes son los que no se pueden teclear en un sitio falso.

En la clínica de ejemplo, la cuenta de la nube donde viven la agenda y la facturación (Nube Ejemplo) y el correo del administrador, Joaquín Ferrer, son las dos puertas que más valen. Si se abren, se abren los datos de 3.200 pacientes. Por eso son las primeras donde se activa un segundo factor, antes que cualquier otra cosa.

## El código por SMS y por qué es el más débil

El método más extendido es que el sitio te mande un SMS con un código de seis dígitos, que escribes en pantalla. Es fácil de entender y no pide instalar nada, y por eso millones de personas lo usan. Pero es el más débil de los comunes, por una razón de fondo: **el SMS no está atado a tu teléfono, sino a tu número**, y los números se pueden mover.

*Diagrama: **Por dónde se puede robar un código por SMS.** El código viaja del servidor a la red del operador, a la tarjeta SIM y a la pantalla del teléfono. En el punto 1, un cambio de SIM; en el 2, la red de señalización del operador; en el 3, una aplicación con permiso de leer mensajes o la vista previa en la pantalla bloqueada; en el 4, tú mismo, que escribes el código en un sitio falso. Los cuatro puntos son anteriores o posteriores al servidor: el sitio no puede saber que el código se desvió.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-diagrama-2))

- **Cambio de SIM** (*SIM swapping*): el atacante llama al operador, o va a una tienda, haciéndose pasar por ti con datos que ya consiguió, y pide pasar tu número a una tarjeta SIM que él controla. Desde ese momento los SMS le llegan a él. Es el ataque de mayor daño y no necesita tocar tu teléfono.
- **La red de señalización**: los operadores intercambian mensajes entre sí con un protocolo antiguo, el **SS7** (*Signaling System No. 7*). Un atacante con acceso a esa red puede desviar mensajes. Es raro y costoso, y se ha documentado sobre todo contra objetivos de alto valor.
- **Tu propio teléfono**: una aplicación maliciosa con permiso de leer mensajes, o la vista previa del mensaje en la pantalla bloqueada, bastan para exponer el código.
- **El engaño**: un sitio falso te pide el código, tú lo escribes y él lo reenvía al sitio real. El SMS llegó bien; lo entregaste tú. Este caso, el más común, lo ve en detalle el laboratorio más adelante y el [capítulo 8](https://aaramirez.github.io/proteccion-de-datos/08-phishing-e-ingenieria-social.html).

Que el SMS sea débil no quiere decir que sea inútil. Según el estudio de Google, frena la gran mayoría de los ataques masivos y automáticos, que son los más frecuentes. El **NIST** (*National Institute of Standards and Technology*, instituto de estándares de Estados Unidos) lo clasifica como método **restringido**: se permite, pero con conocimiento de sus riesgos, y recomienda ofrecer otras opciones. La regla práctica: **si el servicio solo te deja SMS, actívalo; si te deja algo mejor, usa algo mejor.** Y para proteger el número, pide a tu operador que ponga una contraseña o un PIN a los trámites de tu línea (cambio de SIM y portabilidad).

## La aplicación autenticadora: un código que cambia cada 30 segundos sin conexión

Una **aplicación autenticadora** (*authenticator app*) es un programa en tu teléfono que muestra un código de seis dígitos que cambia cada 30 segundos. Ejemplos del mercado: Google Authenticator, Microsoft Authenticator, Aegis (de código abierto, para Android), 2FAS, y los propios gestores de contraseñas (Bitwarden, 1Password y otros), que también las incluyen.

Lo curioso es que **el teléfono y el servidor no se hablan**. Funciona así, y el laboratorio lo calcula de verdad:

1. **Una sola vez**, al activar el segundo factor, el servidor te muestra un código **QR** (*Quick Response*, respuesta rápida: un cuadrado de puntos que guarda un texto). Ese QR contiene un **secreto compartido**: un texto al azar que solo conocen tú y el servidor. Tu aplicación lo guarda.
2. **Cada 30 segundos**, los dos toman la hora actual, la dividen en pasos de 30 segundos (eso da un **contador** que cambia cada medio minuto) y mezclan el secreto con ese contador mediante una función llamada **HMAC** (*Hash-based Message Authentication Code*, código de autenticación basado en un hash, parecido a la huella del capítulo 3 pero con una llave secreta). Del resultado se quedan con seis dígitos.
3. Como el secreto y la hora son los mismos, **el código es el mismo**. Tú lo lees y lo escribes; el servidor compara con el suyo.

A esto se le llama **TOTP** (*Time-based One-Time Password*, contraseña de un solo uso basada en el tiempo), y está descrito en el **RFC** (*Request for Comments*, solicitud de comentarios, los documentos que definen los estándares de Internet) [6238](https://www.rfc-editor.org/rfc/rfc6238), que se apoya en el [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) (**HOTP**, *HMAC-based One-Time Password*, la versión por contador). Sirve sin conexión y sin señal: el teléfono solo necesita la hora.

*Diagrama: **Cómo se calcula un código TOTP.** Una sola vez, al escanear el QR, el servidor y el teléfono guardan el mismo secreto. Después, cada uno por su lado: toma la hora, la divide en pasos de 30 segundos para obtener un contador, calcula HMAC-SHA1 del contador con el secreto y se queda con seis dígitos. No viaja ningún mensaje entre ellos. En el ejemplo del RFC, el código es 287082.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-diagrama-3))

> **Laboratorio interactivo: Reloj del código: mira cómo el teléfono y el servidor calculan el mismo código de seis dígitos sin hablarse**
>
> Mueve la hora del teléfono (o pulsa «+1 segundo» y «+30 segundos») y mira cómo el código cambia solo al cruzar cada paso de 30. El laboratorio calcula TOTP de verdad con HMAC-SHA1 en tu navegador y reproduce el vector de prueba del [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238): con el secreto `12345678901234567890` y 59 segundos, el código de 8 dígitos es `94287082` y el de 6 dígitos, `287082`. Después desajusta el reloj del servidor unos segundos: mientras quede dentro del paso vecino, el código del teléfono sigue valiendo; con un desfase de uno o dos minutos, el servidor lo rechaza. Abre «Ver el cálculo» para ver cada etapa. Cambia una letra del secreto y mira que los códigos ya no coinciden con el vector.
>
> Es el algoritmo TOTP del RFC 6238 de verdad: HMAC-SHA1 con la API de cifrado de tu navegador, pasos de 30 segundos y truncamiento dinámico. Con el secreto `12345678901234567890` y el reloj en 59 segundos, el código de 8 dígitos es `94287082` (el vector de prueba del RFC) y el de 6 dígitos, `287082`. No viaja nada entre el teléfono y el servidor: cada uno calcula solo. El servidor acepta el paso actual y uno antes y uno después, para tolerar relojes que no coinciden.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-lab-1

Dos detalles prácticos. El servidor suele aceptar el código del paso anterior y del siguiente, además del actual, para tolerar relojes que no coinciden por unos segundos (el laboratorio lo muestra); por eso importa dejar la hora del teléfono en automático. Y el secreto es **todo**: quien lo copie (una foto del QR, una copia de seguridad sin cifrar) puede generar tus códigos desde cualquier lugar. Por eso no se comparte el QR por chat y se guarda con el mismo cuidado que una contraseña.

### Práctica (en la terminal): Calcula tú mismo un código TOTP y compáralo con el de una aplicación autenticadora

Vas a calcular, con un programa corto de Python (suele venir en macOS y Linux; si no, se instala desde python.org, también en Windows), el mismo código de seis dígitos que mostraría una aplicación para un secreto de práctica. Es un secreto inventado que **no corresponde a ninguna cuenta**: úsalo solo para este ejercicio. Si nunca abriste una terminal, mira primero [Línea de comandos](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html).

Guarda este programa como `totp.py`. Usa solo la biblioteca estándar:

```
import base64
import hashlib
import hmac
import struct
import time

secreto = base64.b32decode("JBSWY3DPEHPK3PXP")
paso = int(time.time()) // 30
mac = hmac.new(secreto, struct.pack(">Q", paso), hashlib.sha1).digest()
i = mac[-1] & 15
numero = struct.unpack(">I", mac[i:i + 4])[0] & 0x7FFFFFFF
print(f"{numero % 10**6:06d}")
```

```
# Windows
python totp.py

# macOS y Linux
python3 totp.py
```

1. Ejecuta el programa y anota el código de seis dígitos.
2. Abre tu aplicación autenticadora, elige «agregar cuenta» y luego «ingresar clave de configuración» (o «manualmente»). Escribe `JBSWY3DPEHPK3PXP` como clave, con cualquier nombre de cuenta, y deja el tipo «basado en tiempo».
3. Ejecuta el programa de nuevo y compara su código con el de la aplicación. Cuando termines, borra esa cuenta de práctica de la aplicación.

**Qué observar:** que el programa y la aplicación muestran el mismo código en el mismo momento, y que cambia a la vez en ambos al cruzar un múltiplo de 30 segundos, sin que ninguno hable con el otro. Que el secreto `JBSWY3DPEHPK3PXP` está en Base32 (letras y números 2 a 7), el formato en que lo muestran los servicios al lado del QR.

## Llaves físicas y llaves de acceso (*passkeys*): nada que escribir, nada que robar

Los códigos, de SMS o de aplicación, tienen un defecto común: **son secretos que tú puedes leer y teclear**, y por eso mismo un sitio falso puede pedírtelos. Las llaves de acceso resuelven eso con una idea distinta: **no hay nada que escribir**.

La idea viene de la clave pública que viste en el [capítulo 3](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html). Recuerda el candado abierto de Beto: cualquiera puede cerrarlo, solo Beto lo abre. En una **llave de acceso** (*passkey*) el candado abierto es del sitio: cuando la creas, tu dispositivo fabrica un **par de llaves** para ese sitio, entrega al sitio la **llave pública** (el candado abierto) y guarda la **llave privada** (la que firma) sin que salga nunca. Al iniciar sesión, el sitio te manda un **desafío** al azar, tu dispositivo lo **firma** con la llave privada y el sitio comprueba la firma con la pública. Nunca viaja un secreto.

*Diagrama: **Cómo funcionan las llaves de acceso.** En el registro, el portal pide crear una llave; el autenticador (el teléfono o una llave física) crea un par de llaves para ese sitio tras tu huella o PIN y entrega solo la llave pública. En cada inicio de sesión, el portal manda un desafío al azar, el navegador agrega la dirección real del sitio, tú desbloqueas con tu huella o PIN, el autenticador firma con la llave privada de ese sitio y el portal verifica la firma y te deja entrar.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-diagrama-4))

De ahí salen tres propiedades. La primera: **el servidor no guarda nada que sirva**. Si el portal de pacientes de la clínica sufriera una filtración, solo se robarían llaves públicas, que no permiten entrar a nadie. La segunda: **la firma está atada al sitio**. El navegador, no tú, agrega la dirección real al desafío antes de pedir la firma, y el autenticador solo tiene una llave para `portal.clinica.ejemplo.com`. Si caes en un sitio falso, el navegador ve otra dirección, no hay llave para ella y no firma. No depende de que tú notes que la dirección es falsa. La tercera: **no se repite ni se adivina**. El desafío cambia cada vez, y la llave privada es larga y al azar: ningún humano la elige.

Las llaves de acceso se apoyan en estándares abiertos: **WebAuthn** (*Web Authentication*, autenticación web, del W3C, la organización que define los estándares de la web) y **CTAP** (*Client to Authenticator Protocol*, protocolo entre el navegador y el autenticador), que juntos forman **FIDO2**, de la **FIDO Alliance** (*Fast IDentity Online*, un consorcio de la industria). WebAuthn es una recomendación del W3C desde 2019, y desde 2022 Apple, Google y Microsoft impulsan juntos las llaves de acceso bajo el nombre de *passkeys*.

Hay dos formas de tener una llave de acceso:

- **Llave física** (*security key*): un aparato con conexión **USB** (*Universal Serial Bus*), **NFC** (*Near Field Communication*, comunicación de campo cercano) o Bluetooth, como las YubiKey o las Google Titan. La llave privada vive dentro y no se puede copiar. Se usa para cuentas muy valiosas (el administrador de la nube de la clínica) y como respaldo.
- **Llave de acceso sincronizada**: la llave privada vive en el gestor de tu teléfono o computador y se **sincroniza** cifrada entre tus dispositivos: el llavero de iCloud en Apple, el administrador de contraseñas de Google en Android y Chrome, o gestores como 1Password y Bitwarden (la de Windows Hello, en cambio, es del equipo y no se sincroniza). Si pierdes un aparato, la llave sigue en los demás. Para usarla en un computador ajeno, el teléfono muestra un código QR y se acerca por Bluetooth.

Las limitaciones son reales. No todos los servicios las aceptan todavía. Si todas tus llaves viven en la cuenta de un solo fabricante, esa cuenta pasa a ser tu punto más importante: protégela con el mejor segundo factor que tengas. Y una llave de acceso resiste el *phishing* solo si **no hay un respaldo débil junto a ella**: si el sitio ofrece «¿no tienes tu llave? recibe un SMS», el atacante pide el SMS.

> **Laboratorio interactivo: Tres inicios de sesión contra un sitio falso: con SMS, con aplicación y con llave de acceso; mira cuál le entrega la cuenta al atacante**
>
> Un SMS falso te lleva a un portal que imita al de la clínica y reenvía todo al portal real. Avanza con «Paso» y mira los tres inicios de sesión a la vez: con el código por SMS y con el de la aplicación, el sitio falso te pide el código, tú lo escribes y él lo reenvía antes de que venza: el atacante entra. Con la llave de acceso, el navegador ve otra dirección, no hay llave para ella y no firma: el atacante no recibe nada. Después activa el respaldo por SMS en el portal y repite: el atacante elige el eslabón más débil.
>
> Simulación guionada: no hay red ni se pide ninguna clave real. Un SMS de «confirma tu cita» te lleva a un portal falso (`portal.clinica-ejemplo.example`, un dominio reservado para ejemplos) que reenvía todo al portal real. Los tres inicios de sesión avanzan a la vez, con el mismo ataque.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-lab-2

*Diagrama: **Los tres métodos frente a un sitio falso.** Con un código por SMS o de la aplicación, tú compruebas el sitio a simple vista, escribes el código y el sitio falso se lo reenvía al real: el atacante entra. Con una llave de acceso, quien compara la dirección es el navegador: no firma para un sitio que no es el registrado, y no hay nada que tú puedas escribir. La resistencia es la del método más débil que el portal deje usar.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html#07-diagrama-5))

## Biometría: la huella desbloquea la llave, no viaja al servidor

Cuando una llave de acceso te pide «tu huella», parece que el servidor la verifica. No es así. La **biometría** (*biometrics*) se usa **solo para desbloquear la llave dentro de tu dispositivo**. Tu teléfono guarda una representación matemática de tu huella o de tu rostro en un chip protegido (el *Secure Enclave* de Apple, el chip de seguridad de los Android recientes y el de los computadores con Windows), compara en el dispositivo y, si coincide, libera la llave privada para firmar. **Ni la huella ni su representación salen del dispositivo, y el servidor jamás las recibe.** Lo único que el servidor recibe es la firma.

Eso resuelve el problema de la familia «algo que eres»: una huella no se puede cambiar si se filtra, y por eso no debe guardarse en un servidor ni enviarse. Usada así, es solo una cerradura local. Dos precisiones. La primera: si no hay huella o rostro disponible, el dispositivo pide un **PIN** local, que no es la contraseña de ningún sitio (si alguien lo ve, necesita además el dispositivo). La segunda: un PIN corto es mejor que ninguno, pero uno largo es mejor, y conviene saber que una persona puede ser obligada a poner el dedo con más facilidad que a decir un PIN. En el [capítulo 1](https://aaramirez.github.io/proteccion-de-datos/01-que-son-los-datos-personales.html) viste que los datos biométricos son sensibles y por eso tienen más protección legal; el diseño de las llaves de acceso es una manera técnica de respetarla: el dato más delicado nunca sale de tu mano.

## Códigos de recuperación y qué hacer si pierdes el teléfono

Un segundo factor que no puedes usar es un candado sin llave. Si pierdes el teléfono, o te lo roban, o lo cambias, necesitas una forma de volver a entrar sin que esa forma sea una puerta trasera para el atacante. Tres defensas, por orden:

1. **Códigos de recuperación** (*recovery codes*): al activar el segundo factor, muchos servicios te dan una lista de entre 8 y 10 códigos de un solo uso. Cada uno sirve una vez en lugar del segundo factor. Imprímelos o escríbelos a mano y guárdalos **fuera del teléfono**: en un cajón con llave, no en una foto del mismo aparato que podrías perder. Si los guardas dentro de un gestor, que no sea el de la cuenta que protegen. El NIST recomienda que tengan una entropía alta (al menos 64 bits).
2. **Un segundo dispositivo o método registrado**: dos llaves físicas (una en uso, otra guardada), o una aplicación autenticadora en dos teléfonos, o una llave de acceso sincronizada. Que haya al menos dos maneras de entrar.
3. **El proceso de recuperación del propio servicio**: casi siempre pasa por un correo o un teléfono de respaldo y por una espera. Es la parte más débil de cualquier sistema (el atacante puede intentar recuperar la cuenta en vez de atacarla), por eso conviene mantener al día el correo y el número de recuperación.

Si pierdes el teléfono: bloquéalo y pide al operador que suspenda la línea o cambie la SIM; entra a tus cuentas más importantes desde otro aparato con un código de recuperación o una llave de repuesto; revoca el dispositivo perdido en la página de seguridad de la cuenta; y registra el segundo factor en el teléfono nuevo. Si usas una aplicación autenticadora, comprueba antes de cambiar de teléfono si permite **transferir** las cuentas a uno nuevo: algunas lo hacen de forma cifrada y otras, no.

> **En la práctica.** Joaquín Ferrer es el único administrador de la cuenta de Nube Ejemplo de la clínica, y el segundo factor llega por SMS a su celular personal. Si cambia de número, pierde el teléfono o deja de trabajar en la clínica, nadie puede entrar a la agenda ni a la facturación. La solución tiene tres partes: un **segundo administrador** con su propio segundo factor, **dos llaves físicas** (una en uso y otra en la caja fuerte de la clínica) y los **códigos de recuperación** impresos en esa misma caja, con una nota de quién puede abrirla. Y un papel con un procedimiento escrito: «si Joaquín no está, esto se hace así».

### Práctica (práctica): Activa un segundo factor, de preferencia una llave de acceso o una aplicación autenticadora, en tu correo personal

El correo es la cuenta que más importa, porque con él se reinician todas las demás contraseñas. Hazlo en el correo que más usas. Los menús cambian un poco con el tiempo; la ruta general es la misma en cada servicio: la configuración de seguridad de la cuenta.

1. Entra a la página de seguridad de tu cuenta: en Google, `myaccount.google.com` y la sección «Seguridad»; en Microsoft, `account.microsoft.com` y «Seguridad»; en una cuenta de Apple, Ajustes › tu nombre › «Inicio de sesión y seguridad».
2. Busca «Verificación en dos pasos» (o «autenticación de dos factores») y actívala.
3. Si el servicio ofrece **llaves de acceso** (en Google, `g.co/passkeys`), crea una en tu teléfono. Si no, elige una **aplicación autenticadora** antes que SMS.
4. Cuando te dé **códigos de recuperación**, imprímelos o cópialos a mano. No los dejes en una captura de pantalla.
5. Registra un segundo método (otro teléfono, o una segunda llave) si el servicio lo permite.

**Qué observar:** qué opciones ofrece el servicio y en qué orden las presenta (si pone el SMS primero, es el más cómodo, no el más seguro); si, después de activar la llave de acceso, el servicio dejó de pedirte la contraseña o la sigue pidiendo; y cuántos métodos de respaldo quedaron activos (el más débil es el que decide).

## Los ataques al segundo factor están en Seguridad informática

Este capítulo muestra qué protege cada método. Cómo se ataca cada uno en detalle (el cambio de SIM con ingeniería social, la **fatiga de notificaciones**, en que el atacante dispara aprobaciones hasta que te cansas, y el *phishing* en tiempo real con servidores intermedios) lo explica [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html), desde el lado del atacante y con laboratorios propios. Para ti, como persona o como empleado de una clínica, el mensaje cabe en una línea: **mientras más cerca de una llave de acceso, menos hay que desconfiar de ti mismo.**

## Lo que te llevas

**El segundo factor más fuerte es el que no se puede escribir en un sitio falso.**

- Un segundo factor vale si es de otra familia que la contraseña. Cualquiera es mucho mejor que ninguno.
- El SMS depende del número de teléfono, que se puede mover; la aplicación autenticadora calcula el código sin conexión con un secreto que no debe copiarse; la llave de acceso firma con una llave privada atada al sitio, y por eso resiste el engaño.
- La huella o el rostro solo desbloquean la llave en tu dispositivo: nunca viajan.
- Antes de que lo necesites, guarda los códigos de recuperación fuera del teléfono y registra un segundo método.

## Pruébate

### Pruébate

- **¿Por qué una contraseña y una pregunta secreta no cuentan como dos factores?**
  Respuesta: Porque las dos son «algo que sabes»: lo que roba o adivina una suele robar la otra. Un segundo factor debe ser de otra familia: algo que tienes o algo que eres.
- **¿Por qué el código por SMS se considera el segundo factor más débil, si es difícil de adivinar?**
  Respuesta: Porque no depende de tu teléfono sino de tu número: se puede desviar con un cambio de SIM o por la red del operador, un programa con permisos puede leerlo, y tú mismo puedes entregarlo en un sitio falso.
- **Con el mismo secreto y la misma hora, ¿por qué el teléfono y el servidor calculan el mismo código sin comunicarse?**
  Respuesta: Porque el código sale de aplicar HMAC al secreto compartido y a un contador que es la hora dividida en pasos de 30 segundos: mismas entradas, misma salida.
- **¿Qué se roba si hacen una filtración del portal que usa llaves de acceso?**
  Respuesta: Solo las llaves públicas, que no permiten entrar a nadie: sirven para comprobar firmas, no para producirlas. La llave privada nunca sale del dispositivo.
- **¿Por qué una llave de acceso resiste el *phishing* aunque no notes que el sitio es falso?**
  Respuesta: Porque el navegador agrega la dirección real del sitio al desafío y el autenticador solo tiene una llave para el sitio verdadero: en el falso no firma. La comprobación no depende de ti.
- **Pierdes el teléfono que tenía tu aplicación autenticadora. ¿Qué te habría evitado quedarte fuera?**
  Respuesta: Códigos de recuperación guardados fuera del teléfono, un segundo método registrado (otra llave u otro dispositivo) o una transferencia previa de las cuentas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **fatiga de MFA**: bombardear con avisos de «¿eres tú?» hasta que alguien acepta? ¿Cómo la frena la coincidencia de números?
   Pista: busca «MFA fatigue number matching».
2. ¿Qué es **SS7** y por qué se podía usar para desviar mensajes de texto?
   Pista: busca «SS7 vulnerabilidades SMS».
3. ¿Cómo se usa un teléfono como llave de acceso en un computador ajeno, con un código QR y Bluetooth?
   Pista: busca «passkeys hybrid transport QR».
4. ¿Qué es la **atestación** (*attestation*) de una llave FIDO y por qué una empresa podría exigir un modelo de llave concreto a sus empleados?
   Pista: busca «FIDO attestation enterprise».
5. ¿Qué es una llave **no extraíble** y por qué el NIST no admite las sincronizables en el nivel más alto de garantía (AAL3, *Authenticator Assurance Level 3*, nivel 3 de garantía del autenticador)?
   Pista: busca «NIST SP 800-63B syncable authenticators».

## Para saber más

### Para saber más

- [NIST SP 800-63B-4: Digital Identity Guidelines, Authentication and Authenticator Management (julio de 2025)](https://pages.nist.gov/800-63-4/sp800-63b.html) · qué métodos admite cada nivel de garantía, en inglés
- [RFC 6238: TOTP, Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) · el algoritmo que calcula el laboratorio, con su vector de prueba, en inglés
- [Web Authentication (WebAuthn), W3C](https://www.w3.org/TR/webauthn-3/) · la especificación del protocolo de las llaves de acceso, en inglés
- [passkeys.dev](https://passkeys.dev/) · una guía clara sobre llaves de acceso, en inglés
- [webauthn.guide](https://webauthn.guide/) · una introducción interactiva a WebAuthn, en inglés
- [Google: qué tan eficaz es la higiene básica de la cuenta contra el secuestro (2019)](https://security.googleblog.com/2019/05/new-research-how-effective-is-basic.html) · el estudio de donde salen las cifras del capítulo, en inglés
- [Seguridad informática, capítulo 8](https://aaramirez.github.io/seguridad-informatica/08-autenticacion-y-sesiones.html) · los ataques al segundo factor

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

---

# Las leyes en el mundo y en la región

*No existe una ley mundial de protección de datos: cada país tiene la suya, y una clínica puede quedar sujeta a varias a la vez. Este capítulo ordena el mapa. Parte del RGPD europeo, que sirve de referencia y llega más lejos de lo que parece, recorre las leyes de América Latina y de Estados Unidos, explica qué pasa cuando los datos cruzan una frontera y cómo investiga y multa una autoridad. Todo lo dicho es un resumen general, con el estado de las leyes al 9 de diciembre de 2026, y no es asesoría legal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html.

El material de Computación está en proceso de curado: puede tener errores.

## El RGPD y su alcance fuera de Europa

Una ley de tránsito vale dentro del país donde se escribió. Pero imagina una ley que dijera: «si tu coche pasa por mi calle, o si sales a buscar clientes a mi calle, mis reglas te alcanzan, estés donde estés». Algo así hace el **RGPD** (*General Data Protection Regulation*, GDPR), el Reglamento (UE) 2016/679, que se aplica desde 2018. Es la ley que más ha influido en el resto del mundo, y por eso este curso la usa como referencia.

Su **artículo 3** dice cuándo se aplica a una organización:

- Si tiene un **establecimiento** en la Unión Europea (UE), aunque los datos se traten fuera.
- Si está fuera, pero **ofrece bienes o servicios** a personas que están en la UE.
- Si está fuera, pero **vigila el comportamiento** de personas que están en la UE (por ejemplo, con rastreadores en su sitio web).

En esos casos la organización de fuera debe, además, designar un **representante** en la UE (art. 27). Por eso se habla del **efecto extraterritorial** del RGPD. Una clínica que atiende turismo médico y capta pacientes europeos queda dentro, esté donde esté. Una que solo atiende a su barrio, no.

*Diagrama: **¿Se le aplica el RGPD a la clínica?** Cuatro casos del artículo 3: con establecimiento en la UE; fuera pero ofreciendo servicios a personas en la UE (con representante, art. 27); fuera pero vigilando su comportamiento; y fuera, atendiendo solo a vecinos de su ciudad, donde no se aplica y rige la ley de su propio país.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-2))

La UE no está sola. Más de un centenar de países tienen hoy alguna ley de protección de datos, y muchas copian la estructura del RGPD: los mismos principios (capítulo 9), casi los mismos derechos (capítulo 10) y una autoridad. En Europa, además, existe el **Convenio 108** (*Convention 108*) del Consejo de Europa, de 1981, el primer tratado internacional del tema, abierto también a países de fuera de Europa; su versión modernizada (el «108+», de 2018) todavía no está en vigor porque faltan ratificaciones.

## América Latina: Brasil, México, Colombia, Argentina, Perú, Chile y República Dominicana

En la región cada país tiene su ley. Lo que sigue es una fotografía al 9 de diciembre de 2026, con las leyes más recientes en primer plano.

*Diagrama: **Siete países de América Latina.** Para cada uno, su ley principal, su autoridad y el estado: Brasil (LGPD, 2018), México (ley federal de 2025), Colombia (Ley 1581 de 2012), Argentina (Ley 25.326 de 2000), Perú (Ley 29733 de 2011 con reglamento nuevo de 2025), Chile (Ley 21.719, que rige desde el 15 de octubre de 2027) y República Dominicana (Ley 172-13).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-1))

- **Brasil.** La **LGPD** (*Lei Geral de Proteção de Dados*, Lei 13.709 de 2018) se parece mucho al RGPD: las mismas ideas, diez bases legales y una autoridad, la **ANPD**. Las multas son de hasta el 2 % del ingreso de la empresa en Brasil, con tope de 50 millones de reales por infracción (art. 52). En 2026 la Unión Europea y Brasil se reconocieron mutuamente como países con nivel adecuado de protección.
- **México.** Una **nueva Ley Federal de Protección de Datos Personales en Posesión de los Particulares** se publicó el 20 de marzo de 2025 y rige desde el día siguiente. Reemplazó a la de 2010. El INAI, que era la autoridad, desapareció y sus funciones pasaron a la **Secretaría Anticorrupción y Buen Gobierno**. Mantiene los derechos **ARCO** y el aviso de privacidad (capítulo 9). Para el sector público hay una ley distinta.
- **Colombia.** La **Ley 1581 de 2012** es la ley general, con la **Superintendencia de Industria y Comercio** como autoridad. Hay una ley aparte, la 1266 de 2008, para datos financieros y de crédito. Su Constitución (art. 15) reconoce el derecho a la intimidad y a conocer, actualizar y rectificar la información que de ti existe.
- **Argentina.** La **Ley 25.326 de 2000** es una de las más antiguas de la región. La UE la reconoció como adecuada en 2003. Su autoridad es la **Agencia de Acceso a la Información Pública** (AAIP). Hay un proyecto de reforma para actualizarla; no cuentes con él hasta que se publique.
- **Perú.** La **Ley 29733 de 2011** se mantuvo, pero su **reglamento** nuevo (Decreto Supremo 016-2024-JUS) rige desde el 31 de marzo de 2025: agrega la notificación de incidentes y, en ciertos casos, un oficial de datos. La autoridad es la Autoridad Nacional de Protección de Datos Personales, en el Ministerio de Justicia.
- **Chile.** La **Ley 21.719**, publicada el 13 de diciembre de 2024, reforma la vieja ley de 1999 (19.628) con un modelo más cercano al RGPD y crea una **Agencia de Protección de Datos Personales**. Estaba prevista para el 1 de diciembre de 2026, pero la **Ley 21.855**, publicada el 23 de noviembre de 2026, **aplazó su entrada en vigor al 15 de octubre de 2027**. Hasta entonces sigue vigente la ley antigua.
- **República Dominicana.** La **Ley 172-13 de 2013** protege los datos personales y su Constitución (art. 44) reconoce el *habeas data*, un recurso judicial (lo verás más abajo). Para saber qué autoridad aplica la ley y cómo se hace valer, consulta el texto vigente.

Una observación práctica: casi todas estas leyes comparten el esquema que ya conoces (principios, bases, derechos, deberes del responsable y una autoridad) pero difieren en detalles que importan: los plazos, las multas, si exigen un delegado y si reconocen la portabilidad. El laboratorio de este capítulo te deja compararlos.

> **Laboratorio interactivo: Mapa comparado: elige un derecho o una obligación y mira cómo lo trata cada ley**
>
> Elige una dimensión (plazo para responder a un derecho, avisar de una brecha, multas, delegado o portabilidad) y mira cómo la trata cada ley. Donde hay un número, se dibuja una barra; donde las unidades no se pueden comparar (multas en monedas distintas), se muestra el texto. Al pulsar una ley verás el artículo y el detalle de cada dato.
>
> Estado al 9-12-2026. Los datos de cada ley se confirmaron con su texto o con la autoridad; antes de actuar, consulta la versión vigente. Las barras comparan unidades iguales solo dentro de cada dimensión. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-lab-1

## Estados Unidos: leyes por sector (salud, niños) y por estado (California)

Estados Unidos no tiene una ley general de protección de datos como la UE. Tiene un **mosaico**: leyes federales para ciertos sectores y leyes propias de cada estado.

*Diagrama: **El mosaico estadounidense.** A nivel federal, leyes por sector: HIPAA (*Health Insurance Portability and Accountability Act*, salud, 1996), COPPA (*Children's Online Privacy Protection Act*, menores de 13 años en línea, 1998) y GLBA (*Gramm-Leach-Bliley Act*, finanzas, 1999). A nivel de estado, leyes generales de privacidad del consumidor, con California (CCPA, *California Consumer Privacy Act*, reformada por la CPRA, *California Privacy Rights Act*) como ejemplo: derecho a saber, borrar, corregir y optar por que no vendan ni compartan tus datos, con 45 días para responder.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-5))

- **Salud: HIPAA.** Protege la información médica que tienen clínicas, aseguradoras y sus proveedores. Para una clínica estadounidense es la ley central.
- **Niños: COPPA.** Los servicios en línea dirigidos a menores de 13 años necesitan permiso de los padres.
- **Finanzas: GLBA.** Avisos de privacidad y salvaguardas para bancos y similares.
- **Estados: California.** La **CCPA**, reformada por la **CPRA**, da derecho a saber qué recogen de ti, a borrar, a corregir y a optar por que no vendan ni compartan tus datos (la señal **Global Privacy Control** del capítulo 10 sirve para eso). Responde en 45 días, ampliables otros 45. Tiene una agencia propia, la CPPA (*California Privacy Protection Agency*). Si una brecha expone ciertos datos, cada consumidor afectado puede reclamar una indemnización de 107 a 799 dólares por consumidor y por incidente (cifras vigentes desde el 1-1-2025; son distintas de las multas de la agencia, que son por infracción). Desde el 1-1-2026, además, el aviso de una brecha debe llegar a las personas en 30 días naturales y, si afecta a más de 500 residentes, al Fiscal General en 15 días. Otros estados han aprobado leyes parecidas, cada una con sus propios umbrales y definiciones.

## Países sin ley general y lo que protege la constitución (*habeas data*)

Hay países sin una ley general de protección de datos y, aun donde la ley es débil, la **constitución** puede dar una base. En América Latina se extendió una figura: el ***habeas data*** (en latín, «que tengas los datos»), un recurso judicial rápido para que una persona pueda **conocer, corregir o borrar** lo que un registro público o privado guarda de ella. Nació en la Constitución de Brasil de 1988 y se extendió a otras de la región.

Algunos ejemplos: Colombia (art. 15 de la Constitución), Argentina (art. 43), Perú (art. 200), México (art. 16, que reconoce los derechos ARCO), Chile (art. 19, n.º 4) y República Dominicana (art. 44). En Brasil, además, una enmienda de 2022 añadió la protección de datos personales a la lista de derechos fundamentales. La utilidad es práctica: si la autoridad no responde, o no hay autoridad, el *habeas data* abre la puerta del juzgado, y no hace falta esperar a que exista una ley moderna.

## Enviar datos a otro país: transferencias internacionales y nivel adecuado

Piensa en una carta con datos de pacientes que sale del país. Al cruzar la frontera, el sobre pasa a otro sistema legal: ¿lo protegerán igual allá? Las leyes responden con una regla de fondo: **los datos no se envían a donde la protección sea más débil sin una garantía**. Es lo que se llama una **transferencia internacional** (*international data transfer*).

La clínica de ejemplo guarda sus datos en **Nube Ejemplo**, un proveedor con un centro de datos en otro país. Es un caso común. El RGPD (arts. 44 a 49) deja cuatro caminos:

1. **Decisión de adecuación** (*adequacy decision*): la Comisión Europea ya dijo que el país ofrece un nivel de protección equivalente. Entre otros, la tienen Japón, Argentina (2003) y Brasil (2026). Se puede enviar sin más trámite.
2. **EE. UU. y el Marco de Privacidad de Datos** (*Data Privacy Framework*, DPF): una decisión de 2023 permite enviar datos a empresas estadounidenses que estén certificadas en el marco. Un recurso contra esa decisión fue rechazado en 2025 y hay una apelación pendiente.
3. **Garantías adecuadas** (art. 46): por ejemplo, las **cláusulas tipo** de la Comisión, un contrato modelo que el proveedor firma. Se suma un análisis del riesgo del país de destino.
4. **Excepciones puntuales** (art. 49): como el consentimiento explícito e informado del paciente para un envío concreto. No es el camino habitual.

*Diagrama: **Cuatro caminos para enviar datos a la nube de otro país.** A la izquierda, la clínica; a la derecha, Nube Ejemplo en otro país. En el medio: país con adecuación, EE. UU. con empresa certificada en el DPF, garantías adecuadas como las cláusulas tipo, o la excepción puntual del consentimiento. La nube actúa como encargado y pide su contrato (art. 28).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-3))

Las leyes de la región usan la misma lógica:

- **Chile** (arts. 27 a 29): se puede transferir a países con nivel adecuado o con cláusulas contractuales.
- **Brasil** (arts. 33 a 36): añade el consentimiento específico.
- **Colombia** (art. 26 de la Ley 1581): prohíbe enviar datos a países sin nivel adecuado, con excepciones, entre ellas los datos médicos por razones de salud.
- **México** (art. 35): distingue entre encargar el tratamiento a un proveedor que trabaja por tu cuenta, como la nube (la **persona encargada**), y **transferir** los datos a terceros distintos de ella. La transferencia exige que el aviso de privacidad incluya una cláusula donde la persona titular acepta o no.

> **Laboratorio interactivo: La clínica abre una sede en otro país y contrata una nube extranjera: sigue qué reglas se activan en cada paso**
>
> Elige la ley del país de la sede, adónde viajan los datos y si hay pacientes que viven en la UE. Con «Paso» verás cómo se activan las reglas: el alcance de la ley, el contrato con la nube, la transferencia, la notificación de brechas y la autoridad. Reinicia para probar otra combinación.
>
> Resumen de principios generales, sin casos concretos ni excepciones: cada ley tiene más requisitos. UMA y UTM son unidades de cuenta de México y de Chile que cambian cada año. Chile: la Ley 21.719 rige desde el 15-10-2027 (Ley 21.855); antes sigue la ley de 1999. El destino «con adecuación» y «DPF» se refiere a las decisiones de la UE. No es asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-lab-2

### Práctica (en el navegador): Lee la sección de transferencias de un servicio que uses

Abre la política de privacidad de un servicio de salud, de un banco o de una aplicación que uses y busca la sección sobre **transferencias internacionales** o «dónde se guardan tus datos». Casi siempre hay una frase como «podemos transferir tus datos a países fuera de tu región». Si no la hallas, usa el buscador de la página con «transfer», «país», «extranjero» o «international».

1. Anota **a qué países** envían tus datos o si dicen solo «terceros países».
2. Busca **qué garantía** nombran: «cláusulas contractuales tipo», «Marco de Privacidad de Datos», «decisión de adecuación» o el consentimiento.
3. Busca **cómo contactarlos** para preguntar y ante qué autoridad puedes reclamar.

**Qué observar:** si te dicen el país o solo hablan de «terceros»; qué garantía citan; y si el aviso menciona la autoridad de tu país. Una política que dice «transferimos a cualquier lugar» sin nombrar una garantía es una señal de alerta.

## Autoridades y sanciones: cómo se investiga y cómo se multa

Las leyes no se cumplen solas. Cada país tiene una **autoridad de protección de datos** (capítulo 10) que recibe reclamos de las personas, investiga por su cuenta (por ejemplo, tras una brecha), puede pedir información y auditar, y sanciona.

En el RGPD, los **poderes correctivos** (art. 58.2) van de menos a más: advertir, ordenar que se cumpla con un derecho, **limitar o prohibir** un tratamiento, **suspender el envío de datos** a otro país e imponer una **multa**. La multa (art. 83) puede llegar a **10 millones de euros o el 2 % de la facturación mundial anual** para fallas de obligaciones como la seguridad o el registro, y a **20 millones de euros o el 4 %** para fallas de principios, bases legales, derechos o transferencias; se aplica la cifra más alta. Antes de multar la autoridad pondera la gravedad, la intención y si la organización cooperó.

*Diagrama: **Cómo actúa una autoridad.** Entra un caso (un reclamo o una investigación de oficio), la autoridad investiga y decide con los poderes del artículo 58.2. Las multas del artículo 83 tienen dos niveles: hasta 10 millones de euros o 2 %, y hasta 20 millones o 4 % de la facturación mundial anual.* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-4))

Otras leyes dan otras cifras, siempre con la misma idea de proporcionalidad:

| Ley | Tope de multa | Fuente |
|---|---|---|
| RGPD | 20 M€ o 4 % de la facturación mundial | art. 83.5 |
| Brasil (LGPD) | 2 % de la facturación en Brasil, tope de 50 millones de reales por infracción | art. 52 |
| México (ley de 2025) | hasta 320,000 UMA (Unidad de Medida y Actualización) en las faltas más graves; puede duplicarse con datos sensibles | art. 59 |
| Chile (Ley 21.719) | hasta 20,000 UTM (Unidad Tributaria Mensual); en reincidentes, hasta el 2 % o 4 % de los ingresos | desde el 15-10-2027 |
| Colombia | hasta 2,000 salarios mínimos mensuales | art. 23 de la Ley 1581 |
| California | 2,663 o 7,988 USD por infracción, según sea o no intencional (cifras 2025) | CPPA |

La UMA, la UTM y el salario mínimo son unidades de cuenta que cambian cada año: la tabla da el tope **legal**, no un monto en moneda de hoy. Y, en la práctica, la multa suele ser solo una parte del costo: están también las órdenes de suspender el tratamiento, las indemnizaciones y la pérdida de confianza de los pacientes.

## Lo que viene: leyes de IA y de datos de salud

El mapa sigue cambiando. Tres movimientos a seguir, siempre con fechas que pueden moverse:

*Diagrama: **Lo que viene, al 9-12-2026.** 26-3-2027: aplicación general del Espacio Europeo de Datos de Salud (EHDS, *European Health Data Space*). 15-10-2027: entra en vigor la ley chilena. 2-12-2027 y 2-8-2028: obligaciones de IA de alto riesgo de la ley europea de IA, tras el aplazamiento por el Reglamento (UE) 2026/1744 (el *Digital Omnibus* de IA). 2029: uso secundario de datos de salud del EHDS. Sin fecha: el Omnibus que toca el RGPD (propuesta 2025/0360(COD), distinta del Omnibus de IA), el Convenio 108+ y el recurso contra el Marco de Privacidad de Datos UE-EE. UU. (DPF).* ([ver el diagrama](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html#11-diagrama-6))

- **Datos de salud en la UE.** El Reglamento (UE) 2025/327 crea el **Espacio Europeo de Datos de Salud**, el EHDS: da a las personas más control sobre su historial y permite, con reglas, usar datos de salud para investigación. Se aplica de forma general desde el 26 de marzo de 2027 y el uso secundario, desde 2029.
- **Inteligencia artificial.** La **ley europea de IA** pone reglas a los sistemas de «alto riesgo», entre ellos varios de salud. Un paquete de simplificación de la IA, el **Digital Omnibus** de IA (Reglamento (UE) 2026/1744), aplazó esas obligaciones al 2 de diciembre de 2027 (anexo III) y al 2 de agosto de 2028 (anexo I). Lo propio de la IA se explica en el curso de **IA responsable**.
- **Cambios al RGPD.** Es otro paquete, no el de la IA: la Comisión Europea propuso en 2025 un *Omnibus* distinto (2025/0360(COD)) que toca el RGPD. Está en negociación; el texto vigente sigue siendo el de 2016.

Mientras tanto, **Chile** estrena su ley en octubre de 2027 y **México** sigue desarrollando la suya. Si trabajas con datos, conviene revisar, una vez al año, qué cambió.

## Este curso explica las leyes en general y no es asesoría legal

Este capítulo, y todo el curso, **explica** las leyes con ejemplos y **no es asesoría legal**. Resume artículos de leyes reales, pero las leyes cambian, tienen excepciones y se interpretan según el caso, el país y el sector. Los plazos, las multas y las fechas que ves aquí son los vigentes al 9 de diciembre de 2026 según las fuentes oficiales consultadas (los diarios oficiales y las autoridades de cada país); pueden haber cambiado cuando lo leas.

Antes de tomar una decisión que tenga consecuencias (cómo guardar historias clínicas, qué decirle a un paciente que reclama, a qué nube enviar datos), **consulta a un abogado especializado de tu país** o al delegado de protección de datos de tu organización, y revisa el texto vigente en la fuente oficial. Las leyes de este capítulo tienen enlaces al final.

> **En la práctica.** Cuando una clínica con sede en un país decide atender por teleconsulta a pacientes de otro, el equipo legal suele armar una **tabla de leyes aplicables**: una fila por país, con la ley, la autoridad, los plazos para responder, los topes de multa y si exige transferencias con garantías. Esa tabla es, en miniatura, el laboratorio de este capítulo. Se revisa cada vez que cambia una ley, y el delegado de protección de datos es quien la mantiene al día.

## Lo que te llevas

Las leyes cambian de país en país, pero comparten los mismos principios y derechos: entender una ayuda a leer las demás. El RGPD es la referencia y puede alcanzar a quien está fuera de Europa. En América Latina cada país tiene su ley, con novedades recientes en México (2025) y Chile (rige desde octubre de 2027). Los datos no cruzan fronteras sin una garantía. Y nada de esto es asesoría legal: ante una decisión importante, consulta la fuente oficial y a una persona experta de tu país.

## Pruébate

### Pruébate

- **¿Por qué una clínica fuera de la UE puede quedar sujeta al RGPD?**
  Respuesta: Porque el art. 3 lo aplica a quien ofrece bienes o servicios a personas que están en la UE o vigila su comportamiento, aunque no tenga establecimiento allí.
- **¿Qué cambió en Chile con la Ley 21.855 de noviembre de 2026?**
  Respuesta: Aplazó la entrada en vigor de la Ley 21.719 del 1 de diciembre de 2026 al 15 de octubre de 2027; hasta entonces sigue la ley antigua de 1999.
- **¿Qué es una decisión de adecuación y para qué sirve?**
  Respuesta: Es una resolución de la Comisión Europea que dice que un país protege los datos de forma equivalente, y permite enviarle datos sin trámites adicionales.
- **¿Qué diferencia hay entre un mosaico como el de Estados Unidos y una ley general como el RGPD?**
  Respuesta: En un mosaico hay leyes por sector (salud, niños, finanzas) y por estado; una ley general cubre todos los datos personales y todos los sectores de un país o bloque.
- **¿Para qué sirve el *habeas data* si no hay una autoridad que responda?**
  Respuesta: Es un recurso judicial rápido para conocer, corregir o borrar tus datos en un registro, que depende de la constitución y no de una ley específica.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué países tienen hoy una decisión de adecuación de la Comisión Europea y cuál fue la última en añadirse?
   Pista: busca «adequacy decisions European Commission».
2. ¿Qué es una cláusula contractual tipo y qué obligaciones concretas le pone al proveedor de la nube?
3. ¿Cuál es la diferencia entre la multa de un tope fijo y la multa como porcentaje de la facturación, y a quién favorece cada una?
4. ¿Qué leyes de protección de datos existen en tu país y cuál es su autoridad? ¿Cuándo se reformaron por última vez?
5. ¿Qué es el Marco de Privacidad de Datos UE-EE. UU. y qué pasó con sus antecesores, Safe Harbor y Privacy Shield?
   Pista: busca «Schrems I» y «Schrems II».

## Para saber más

### Para saber más

- [Reglamento general de protección de datos (texto consolidado en español)](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) · el texto oficial del RGPD, en el BOE
- [Ley Federal de Protección de Datos Personales en Posesión de los Particulares (México)](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf) · la ley de 2025, en la Cámara de Diputados
- [ANPD, autoridad de Brasil](https://www.gov.br/anpd/pt-br) · la autoridad de la LGPD, en portugués
- [Cooperación internacional en protección de datos (Supervisor Europeo de Protección de Datos)](https://www.edps.europa.eu/data-protection/our-work/subjects/international-cooperation_en) · incluye el Convenio 108, en inglés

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
