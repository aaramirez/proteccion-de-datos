---
titulo: "Cifrado en reposo: discos, archivos, copias y la nube"
curso: "Protección de datos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/05-cifrado-en-reposo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
