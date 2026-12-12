---
titulo: "Qué es cifrar: candados, llaves y huellas"
curso: "Protección de datos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
