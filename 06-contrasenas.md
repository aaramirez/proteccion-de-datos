---
titulo: "Contraseñas que no se adivinan ni se repiten"
curso: "Protección de datos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/proteccion-de-datos/06-contrasenas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
