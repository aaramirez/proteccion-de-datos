---
titulo: "Segundo factor y llaves de acceso"
curso: "Protección de datos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/07-segundo-factor-y-llaves-de-acceso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
