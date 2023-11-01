Descripción de los contenidos de la materia LABORATORIO IV divididos por clase

## PYTHON

***Clase 1***

- Creación de diagrama UML para el proyecto "laboratorio_usuarios"
- Creación de la base de datos
- Creación y pruebas para Clase UsuarioDAO y menu_app_usuario
- Se generan las opciones del menú
- Realización de prueba final

***Clase 2***

- Profundizando en Python con sistemas numéricos
- Decimal, binario, octal y hexadecimal
- Decimal, Binario, Octal y Hexadecimal Ahora con int('valor', base)
- Tipo float como constructor y comienzo de exponencial
- Exponencial negativo y positivo
- Valor Infinito Positivo y negativo

***Clase 3***

- Parte 1: Trabajamos con el constructor bool()
- Parte 2: Utilizamos el tipo str (String)
- Parte 3: Trabajamos con las Colecciones
- Parte 4: Sentencia de control if else
- Parte 5: Terminamos con ciclos
- 3.1 Concatenación de String
- 3.2 Clase help()
  - Parte 1: Consulta con la clase str (String)
  - Parte 2: Consulta con el módulo math

***Clase 04***

- Cuestionario DISEÑO

***Clase 05***

- Profundizando en String - 18 de Septiembre de 2023.
- 5.1 Documentación -> doc string
- 5.2 Dunder doc (__doc__) -> parte 1 y 2
- 5.3 String inmutables
- 5.4 Método join para colecciones a cadenas -> Parte 1 y 2
- 5.5 Método split cadena a lista -> Parte 1 y 2

***Clase 06***

- Profundizando en String -> Parte 2
- 6.1 Parámetro posicional de tipo String
- 6.2 Avanzamos desde una tupla
- 6.3 Uso del método format() -> utilizamos place holder 
- 6.4 Uso del template literal
- 6.5 Uso del método print() para dar formato en la salida
- 6.6 Máquinas Virtuales -> Aporte de Francisco Rodeles

***Clase 07***

- Proyecto en Python -> será para analizar el código
- 7.1 Proyecto en Python by Virginia Castellano -> Presentación
- 7.2 Abriendo un poco el código y explicando lo que sucede
  - Acceso al repositorio [GitHub Repository](https://github.com/virginiacastellano/Ecommerce.git)

***Clase 08***

- Python en Entorno Profesional -> Parte 1
- 8.1 Vamos a entrar en los diferentes enlaces -> leer la información e instalar
  - Se debe instalar la terminal de Linux en Windows
  - Activar linux en Windows 10
  - Guía de instalación en Windows desde Microsoft [Microsoft WSL Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install)
  - Introducción a WSL -> lectura y guía de instalación subsistema windows [Microsoft WSL Introduction](https://docs.microsoft.com/en-us/windows/wsl/about)

***Clase 09***

- Python en Entorno Profesional -> Parte 2
- 9.1 Terminal Linux -> Comandos para iniciar Python Profesional
- 9.2 Comandos para utilizar e instalar dependencias
- 9.3 Más instalaciones por hacer y extensiones para VSC
- 9.4 Configuraciones, instalaciones para solucionar posibles errores
- 9.5 Cómo se ejecutan desde la terminal los archivos .py
- 9.6 Creamos el repositorio en GitHub desde la terminal
  - Recuerda que para crear el repositorio debes utilizar el comando -> git init
- 9.7 Solucionamos fallas en GitHub
  - Comandos a agregar
  - Paso 1: ls -al ~/.ssh
  - Paso 2: ssh-keygen -t ed25519 -C "tu_correo@mail.com"
  - Paso 3: Enter file in which to save the key (/root/.ssh/id_ed25519): NO COLOCAR NADA SOLO ENTER
  - Paso 4: Enter passphrase (empty for no passphrase): password
  - Paso 5: Enter same passphrase again: password   => ingresamos de nuevo la contraseña
  - Paso 6: The key fingerprint is: nos genera un código personal con nuestro correo
  - Paso 7: eval `ssh-agent -s`
  - Paso 8: ssh-add ~/.ssh/id_ed25519
  - Paso 9: nos pide el password de nuevo
  - Paso 10: cat ~/.ssh/id_ed25519.pub
  - Paso 11: copy and paste en github.perfil Settings => SSH and GPG Keys
  - Paso 12: New SSH key
  - Paso 13: Colocar un título
  - Paso 14: Pegar el código que obtuvimos desde la terminal en Ubuntu => create
  - Paso 15: ahora hacemos un git push origin master o main => elegir una de las dos
    - Si elegiste master y era main, va a crear la rama master o viceversa

***Clase 10***

- Python en Entorno Profesional -> Parte 3
- 10.1 Configuramos el .gitignore y el README.md
- 10.2 Creamos la carpeta game con el archivo main.py
  - El código está en el siguiente [enlace a GitHub](https://github.com/virginiacastellano/Ecommerce/blob/master/game/main.py)
  - Copy & Paste y luego jugamos
- 10.3 ¿Qué es pip? -> el gestor de paquetes de Python
- 10.4 Instalación global de matplotlib
- 10.5 Instalación del entorno virtual con los paquetes necesarios
  - Aquí están los comandos para eliminar errores:

  - ***Crear entorno virtual con el nombre venv***

    python3 -m venv venv

  - ***Activar entorno virtual***

    source venv/bin/activate

  - ***pip freeze para verificar que no hay nada instalado aún***

    pip3 freeze

  - *** Instalar ***

    Antes de instalar Pillow (se instala con matplotlib), asegúrate de haber instalado las dependencias:
    $ sudo apt-get install python-dev python-setuptools
    $ sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk

  - *** pip freeze para verificar lo instalado solo en el entorno virtual***

    pip3 freeze
    desde aquí vamos a instalar un paquete:
    pip3 install matplotlib + enter
- 10.6 Creamos los archivos de main.py y charts.py
- 10.7 Configuramos el main.py y ejecutamos
- 10.8 Ahora vamos a ver algo de Docker por Francisco Rodeles

## JAVASCRIPT

***Clase 1***

- Creación de las bases del E-commerce Básico
- Creamamos archivo HTML y JS con su respectivo código
- Finalización de detalles del E-commerce

***Clase 2***

- E-commerce Básico Parte 02
- Presentación de la ejecución del e-commerce en la clase en vivo
- Código de botón de compra
- Código de carrito
- Avanzamos con el modal del carrito en el header
  - Parte 1 y 2 continúa nuestro compañero de clase

***Clase 3***

- Clase 03 E-commerce Básico Parte 03
- 3.1 Avanzamos en el Body
- 3.2 Ahora vamos al Footer
- 3.3 Configuramos las cantidades de productos
- 3.4 Botones de suma y resta de productos
- 3.5 Calcular el total de la compra
- 3.6 Eliminar productos del modal
  - Parte 1 y 2

***Clase 4***

- Clase 04 E-commerce Básico Parte 04
- 4.1 Contador de productos en el botón del carrito
- 4.2 Comenzamos con el método de pago
  - Parte 2: Creamos el archivo server.js pegar código de GitHub
  - Parte 3: Instalación = npm i express cors mercadopago
  - Parte 4: Integrar mercado pago desde el frontend
  - Parte 5: Botón de mercado pago
  - Parte 6: Ingresar token y public_key
  - Parte 7: Probamos los pagos
  - Parte 8: Cuentas de prueba

***Clase 5***

- Clase 05 Proyecto con stack PERN por Daniel Guerrero -> Parte 1
  - EL STACK ES -> PERN => PostgreSQL, Express, Node, React
- 5.1 Introducción al proyecto
  - Parte 1 y 2
- 5.2 Instalación de dependencias para producción
  - npm init -y
  - npm i express cookie-parser cors morgan pg zod md5 jsonwebtoken express-promise-router
- 5.3 Instalación de dependencias para desarrollo
  - npm i nodemon eslint -D
- 5.4 Creación de las carpetas para el backend
- 5.5 Creación de la carpeta para la base de datos
- 5.6 Creación del servidor de Express
- 5.7 Lanzamiento del servidor
  - Parte 1 y 2
- 5.8 Añadiendo cosas al servidor
  - Parte 1, 2 y 3

***Clase 6***

- Clase 06 Proyecto con stack PERN por Daniel Guerrero -> Parte 2
- FUNCIONALIDADES CRUD
- 6.1 Conexión con la base de datos
- 6.2 Comenzamos con la conexión de crearTareas
  - Parte 1: Aseguramos que lo que viene del front o el cliente funcione
  - Parte 2: Se crea la base de datos y la tabla => se configura el archivo db.js
  - Parte 3: Pruebas y manejo de errores
  - Parte 4: Utilización de Returning => para que devuelva una respuesta
- 6.3 Método para listarTareas -> en plural
- 6.4 Método para obtener tarea -> listarTarea => ahora en singular
- 6.5 Método eliminarTarea
- 6.6 Método actualizarTarea

***Clase 7***

- Clase 07 Proyecto con stack PERN por Daniel Guerrero -> Parte 3
- Registro y Autenticación de Usuarios
- 7.1 Registro -> Archivo auth.routes.js => signup
  - Parte 1: Configurando signup
  - Parte 2: Probando y testeando
  - Parte 3: Reparando errores
- 7.2 Utilización de bcrypt para proteger el password
  - Instalar -> npm i bcrypt
- 7.3 Creación del token -> conectando con el frontend
- 7.4 Cookies -> Guardar el token en una cookie
- 7.5 Creación de un middleware -> auth.middleware.js

***Clase 8***

- Clase 08 Proyecto con stack PERN por Daniel Guerrero -> Parte 4
- 8.1 Inicio de sesión -> signin
- 8.2 Cierre de sesión -> signout
- 8.3 Relacionamos las tareas con el usuario
  - Se utiliza el md5 para el avatar
- 8.4 Configuración frontend
  - Inicio y creación de rutas
- 8.5 Formulario de registro

***Clase 9***

- Clase 09 Proyecto con stack PERN por Daniel Guerrero -> Parte 5
- 9.1 Terminando con el backend
  - Parte 1: Post de Registro           
  - Parte 2: Formulario Login      
  - Parte 3: Post Login y Context      
  - Parte 4: Mejora de Login y Registro
  - Parte 5: Back end Errors         
- 9.2 Vamos ahora con el frontend
  - Parte 1: Front end Errors        
  - Parte 2: Navbar        
  - Parte 3: Protected Routes       
  - Parte 4: Formulario de Tareas       
  - Parte 5: Listar, Componente y Eliminar tarea       
- 9.3 Continuamos ya para terminar
  - Parte 1: Tareas Contexts         
  - Parte 2: Editar tareas        
  - Parte 3: Actualizar tareas     
- 9.4 Experiencia de usuario
- 9.5 Preparación para producción
- 9.6 Deploy con Railway y Fin del Proyecto

***Clase 10***

- Clase 10 Proyecto con Firebase-react por Tamara Paccini y Osman Herrera -> Parte 1
  - 10.1 Introducción by Osman
  - 10.2 Vite, configuración Router, Context, API y Ruta protegida by Tamara
  - 10.3 Auth con Email y Contraseña -> Login & Register by Tamara

***Clase 11***




## DISEÑO: Proceso creativo para el diseño de páginas web
***Clase 1***
### Preparación
- Investigar, recopilar información y comprender las necesidades del usuario.
- Explorar soluciones potenciales para el problema o desafío.

#### Incubación
- Reflexionar sobre la información recopilada.
- Generar ideas creativas y experimentar con diferentes enfoques.

#### Iluminación
- Desarrollar la idea creativa "eureka" y darle forma.
  
#### Evaluación
- Evaluar la viabilidad y factibilidad de la idea creativa.
- Obtener retroalimentación de otros y analizar pros y contras.

#### Implementación
- Construir y desarrollar la página web según la idea creativa.
- Lanzar la página web terminada.

#### Seis conceptos básicos de composición en diseño
1. **Balance:** Distribución equilibrada de elementos en el diseño.
2. **Contraste:** Crear énfasis mediante diferencias en color, tamaño, forma, etc.
3. **Alineación:** Disposición organizada de elementos para estructurar.
4. **Proximidad:** Relaciones visuales entre elementos para jerarquía y cohesión.
5. **Repetición:** Patrones visuales para coherencia y consistencia.
6. **Marca y espacio:** Elementos vacíos para crear énfasis y orden.

#### Diseño responsivo
- Adapta diseños a dispositivos: computadoras, tabletas y teléfonos.
- Pasos: Contenido básico, dispositivos móviles, separación de capas, grillas.

#### Diseño responsivo: Mejora progresiva y degradación agraciada
- Mejora progresiva: Simplificar diseño a medida que disminuye pantalla.
- Degradación agraciada: Expandir diseño a medida que aumenta pantalla.
- Mejor enfoque depende de la complejidad del proyecto.

#### Accesibilidad en el diseño
- Permite acceso a todos, independientemente de capacidades.
- Tips: encabezados, fuentes legibles, contraste, etiquetas en elementos.

#### Brief: Herramienta esencial para el desarrollo de proyectos
- Recopila información: objetivos, público, competencia, requisitos.
- Cronograma y preguntas clave para una comprensión completa.

#### Tipos de brief: Adaptados a necesidades específicas
- Brief creativo, publicitario, de comunicación, de diseño, de programación, de negocio.
- Análisis y aclaraciones son fundamentales al recibir un brief.


## Clase 2

**Palabras clave**: Diseño UX y UI – diagrama de flujo – wireframes (mapa o bosquejo) – moodboard – teoría del color – themes

### 2.1 El Proceso Creativo - Diseño UX

En esta clase, exploraremos el proceso creativo del diseño UX. Comenzamos con la creación de diagramas de flujo, un elemento fundamental en el diseño de experiencias de usuario. Estos diagramas transforman los elementos del brief en elementos tangibles. El primer diagrama que utilizamos se llama "System Up," y es un mapa completo de nuestro sitio. En este mapa, se definen las secciones principales, las secundarias y las páginas externas.

A continuación, nos adentramos en el "User Flow," que representa un diagrama de todos los pasos que el usuario debe seguir para completar una tarea. Este flujo nos permite determinar cuántas pantallas o componentes necesitamos para que el usuario realice una acción específica. Puedes consultar la última imagen para entender cómo se comporta el usuario al ingresar a una página.

### 2.2 Continuamos con los Wireframes

Los wireframes son bocetos esenciales de nuestra aplicación. En esta etapa, no se utilizan paletas de colores, solo blanco y negro o grises. El profesor recomienda el uso de [Figma](www.figma.com) como una herramienta de diseño para crear wireframes y mostrarlos al cliente.

Los wireframes nos ayudan a crear bocetos de componentes, que luego se dividen en unidades de funcionalidad. La idea principal es desarrollar todos los componentes y funcionalidades a partir de los wireframes y, posteriormente, agregarles la capa visual.

En el ejemplo anterior, se pueden observar diferentes componentes, como la portada en la parte superior, los ingredientes con sus imágenes, el menú, las promociones y el contacto. Cada componente se crea en una hoja de CSS diferente.

### 2.3 Definición de Diseño UI - Diseño de Interfaz de Usuario

El diseño UI implica agregar color a los bocetos, a diferencia del enfoque de UX que se basaba en blanco, negro o grises. En esta etapa, nos concentramos en colores y estilos.

Una metodología importante en esta etapa es la separación de la funcionalidad en componentes. Los componentes funcionan como una librería y encapsulan funcionalidades. Puedes utilizar la tecnología que prefieras, pero lo esencial es encapsular las funcionalidades en componentes. Cada componente tendrá su funcionalidad en CSS y su propia función, lo que permite importar estas características a cualquier pantalla de la aplicación, reutilizando el código y haciéndola más eficiente.

Es importante prestar atención al "MoodBoard," una herramienta que puede utilizarse tanto en UX como en UI. El MoodBoard trabaja con diferentes diseños, páginas y formatos. Las imágenes pueden ser físicas, como recortes de revistas, o digitales, como un muro de Pinterest. En un MoodBoard, se agrupan imágenes o palabras que siguen un tema común que nos gusta.

### 2.4 Comenzamos con la Teoría del Color

En esta sección, comenzamos a explorar la teoría del color. Un ejemplo ilustrativo muestra que al abordar el tema de la comida, hay cuatro colores que se pueden usar: naranja, amarillo, verde y rojo.

### 2.5 Continuamos con la Teoría del Color - RGB

El profesor recomienda utilizar la página [Adobe Color](https://color.adobe.com/es/explore/explore) para trabajar con paletas de colores. A continuación, vamos a ver lo que es una paleta de colores.

Asegúrate de visitar los enlaces mencionados para obtener información más detallada sobre cada tema.

## Clase 3

**Palabras clave**: tipografía – grillas y layout – style guide – svg/png/jpg/gif - gráficos en movimiento (css animado/svg animado/js canva, webgl) – pasos de diseño (ver último punto)

### 3.1 Tipografía

En esta sección, abordaremos la importancia de la tipografía en el diseño. La elección de fuentes y estilos tipográficos es esencial para la legibilidad y el impacto visual de un sitio web.

### 3.2 Grillas y Layout

Aquí exploraremos las grillas y el diseño de la disposición de elementos en la página web. Las grillas y el layout son fundamentales para organizar y estructurar el contenido de manera efectiva.

### 3.3 Style Guide

Un "Style Guide" es una guía que establece las pautas de diseño para mantener la consistencia en todo el proyecto. Abordaremos cómo crear y utilizar un Style Guide para mantener un diseño coherente.

### 3.4 Themes

Los "Themes" se refieren a las paletas de colores y estilos visuales que definen la apariencia general de un sitio web. Exploraremos cómo elegir y aplicar temas de manera efectiva.

### 3.5 Imágenes web

En esta sección, discutiremos el uso de distintos formatos de imágenes en la página web. Aprenderemos sobre la elección adecuada de formatos como jpg, gif y recomendaciones para la incorporación de imágenes que se relacionen con la paleta de colores y el público objetivo.

Es importante evitar exportar imágenes con texto incluido y considerar la carga de imágenes a medida que los usuarios hacen "scroll" en la página.

### 3.6 Gráficos en movimiento para la web

El contenido en movimiento, como videos y animaciones, es una parte esencial del diseño web. Aprenderemos cómo crear gráficos en movimiento de manera efectiva, manteniendo la concisión y evitando efectos parpadeantes. También se abordarán las consideraciones de sonido y subtítulos.

### 3.7 Repaso resumido del diseño

Este es un resumen de los pasos clave en el proceso de diseño:

1. Crear el brief (resumen).
2. Crear el "sign map" para el diseño de la aplicación basado en los objetivos del brief.
3. Crear un "user flow" para mapear las tareas más comunes del usuario.
4. Diagrama de flujo. Se pueden crear tantos como sean necesarios.
5. Dibujar wireframes (bosquejos) a mano, lápiz y papel.
6. Crear wireframes de alta fidelidad (para móviles, escritorio, etc.).
7. Probar el diseño con colores (style guide).
8. Crear los componentes. Se usan módulos separados que permiten la reutilización y se puede hacer a través de variables CSS.

### 3.8 Enlace a las anotaciones del profesor Ariel Betancud

Accede a las anotaciones del profesor Ariel Betancud en [Miro](https://miro.com/welcomeonboard/R2pnb1FFc0R0NDIwRDZJMlZPRHg2aVdIZTBuZDdRVTQwT0JWazRET21ZaG5vdVBRQU5iMlZ2MGZDNmVSZmF0bnwzNDU4NzY0NTU5OTg4NzM4NjI1fDI=?share_link_id=121172971053).

