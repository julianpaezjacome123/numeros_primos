🧮 Detector de Números Primos (Neon/Cyberpunk Edition)

¡Bienvenido al Detector de Números Primos! Olvídate de esas páginas aburridas con fondo blanco y letras grises de los 90s. Esta es una herramienta matemática empapada en luces de neón, partículas flotantes y animaciones reactivas, todo empaquetado en un solo y glorioso archivo .html.

¿Por qué? Porque las matemáticas no tienen que ser aburridas, y porque podíamos hacerlo.

✨ Características Principales

Matemática Optimizada: No somos salvajes. En lugar de usar un bucle for primitivo que divida tu número por cada maldito número anterior a él (lo cual freiría tu navegador con números grandes), usamos un algoritmo optimizado que comprueba divisores solo hasta la raíz cuadrada del número.

A prueba de tontos: Validaciones estrictas. Te avisa si metes decimales, si dejas el campo vacío, o si intentas romper a JavaScript pasando el infame límite de Number.MAX_SAFE_INTEGER (9,007,199,254,740,991).

Por qué no es primo: Si el número no es primo, la app no te deja en visto con un simple "Falso". Te dice exactamente qué divisor arruinó la fiesta (el más pequeño encontrado).

Motor de Partículas (Canvas): * Un fondo persistente estilo "Matrix" con números de neón flotando.

🎉 ¡Celebraciones! Si aciertas un número primo, explota confeti geométrico en pantalla.

💥 ¡Explosiones! Si el número tiene divisores, prepárate para una explosión roja estilo game over.

Cero Dependencias (Casi): Solo usamos Tailwind CSS a través de CDN para no escribir CSS como cavernícolas. No necesitas Node.js, no hay carpeta node_modules pesando 2GB, ni procesos de compilación (build).

🚀 Cómo usarlo (Instalación)

Esta es la mejor parte. La "instalación" es básicamente un chiste:

Descarga o clona este repositorio para obtener el archivo index.html.

Hazle doble clic al archivo.

Se abrirá en tu navegador favorito (Chrome, Firefox, Edge, Safari, el que sea).

Escribe un número y dale a "Analizar".

Disfruta del show de luces.

🤓 La "Brujería" (Para los Nerds)

Si te preguntas cómo es que logramos que valide un número de 15 dígitos en una fracción de milisegundo sin que la pestaña se congele, aquí está el truco. La complejidad de nuestro algoritmo es O(√n), mucho más eficiente que la típica O(n).

El código hace esto paso a paso:

Descartes básicos: Si es menor o igual a 1, chao. Si es 2 o 3, ¡bingo, es primo!

Fuera pares y múltiplos de 3: Si num % 2 === 0 o num % 3 === 0, sabemos que no es primo de inmediato. Esto elimina 2/3 de los números enteros del universo en dos líneas de código.

La optimización $6k \pm 1$: Todos los números primos mayores a 3 se pueden escribir de la forma $6k + 1$ o $6k - 1$. Así que iteramos desde el 5, saltando de 6 en 6, y comprobando tanto i como i + 2.

El límite de la raíz: Y lo más importante, el bucle se detiene en la Math.sqrt(num). ¿Por qué? Porque si un número $N$ no es primo, debe tener factores $a \times b = N$. Si ambos factores fueran mayores que $\sqrt{N}$, entonces $a \times b$ sería mayor que $N$, lo cual es imposible. Por lo tanto, al menos uno de los factores debe ser menor o igual a la raíz cuadrada. Matemáticas, hijo.

⚠️ Limitaciones Conocidas

JavaScript tiene un límite para la precisión de los enteros. Si intentas analizar números por encima de 9,007,199,254,740,991, los cálculos se vuelven inestables y perderán precisión. El script tiene un candado de seguridad para evitar que cruces ese límite.

Si dejas la pestaña abierta mucho tiempo y tu celular es de hace 10 años, el motor de partículas del <canvas> en el fondo podría drenar tu batería. ¡Avisado estás!

👨‍💻 Autoría

Elaborado por Julian Paez Jacome (asistido por una IA muy sarcástica y amigable 🤖).

Desarrollado en 2026. Porque el futuro es ahora.