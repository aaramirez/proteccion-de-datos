---
titulo: "Tabla de contenido"
curso: "Protección de datos"
url: https://aaramirez.github.io/proteccion-de-datos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
