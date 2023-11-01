Descripción de los contenidos de la materia METODOLOGIA DE SISTEMAS divididos por clases.

## NODE

***Clase 1***

- Instalación de Node y herramientas útiles de desarrollo
- Información sobre Node
  - ¿Qué es node?
  - ¿Qué puedo hacer con node?
  - Creación de servicios REST, creación de API
  - Rápido y fácil de configurar

***Clase 2***

- Ejecutamos en terminal
- Creamos un "hola mundo" y añadimos información sobre Node

***Clase 3***

- Función flecha con template String
- Utilizamos el setTimeOut y hacemos pruebas en ejecución

***Clase 4***

- Clase 04 Profundizamos la teoría en Node
  - 4.1 Aclarando teoría
  - 4.2 EventLoop -> bucle de elementos
    - Parte 1 y 2

***Clase 5***

- Clase 05 Ejecutamos viendo la asincronía de Node
  - 5.1 Explicación utilizando el archivo monohilo.js
  - 5.2 Creamos un setInterval iterado como un ciclo for
  - 5.3 Creamos un error
  - 5.4 Ejecutamos para aclarar conceptos

***Clase 6***

- Clase 06 Variables de Entorno
  - 6.1 Configurar variables de entorno
  - 6.2 Pruebas para aclarar conceptos
  - 6.3 Buenas prácticas en Node

***Clase 7***

- Clase 07 Herramientas de desarrollo y producción
  - 7.1 Nodemon -> herramienta para el desarrollo
    - Instalación
    - Documentación
  - 7.2 Problemas con Window -> ejecución de nodemon
  - 7.4 Ejecución de PM2
    - Parte 1
    - Parte 2
  - 7.3 PM2 -> herramienta para producción

***Clase 8***

- Clase 08 callbacks -> Cómo gestionar algo asíncrono
  - 8.1 Comencemos creando carpeta, archivo y código
  - 8.2 Creamos asincronía con el setTimeout
  - 8.3 Generamos un callback
  - 8.4 Hacemos cambios hacia un algoritmo más complejo
  - 8.5 Últimas pruebas -> aclaramos conceptos, variables compartidas y error

***Clase 9***

- Clase 09 Callback Hell -> factorizar o sufrir
  - 9.1 Introducción al callback hell -> ir al infierno
  - 9.2 Presentamos un callback hell real
  - 9.3 Ahora veremos -> Cómo solucionar un callback hell
    - Parte 1: Creamos una nueva función
    - Parte 2: Acudimos a la recursividad
    - Parte 3: Llamamos a la función y hacemos la prueba

***Clase 10***

- Clase 10 Promises -> resolve reject
  - 10.1 Introducción a las promesas -> al final estará el video del canal HolaMundo
  - 10.2 Aplicando Promise en la función hola -> debajo pongo el enlace a ES6
  - 10.3 Aplicando Promise en la función adios
  - 10.4 Aplicando Promise en la función hablar
  - 10.5 Utilizamos reject con el .catch

***Clase 11***

- Clase 11 async await
  - 11.1 Introducción con la teoría de async/await
  - 11.2 Creamos el archivo -> asyncAwait.js y comenzamos a trabajar aplicando teoría
  - 11.3 Vamos avanzando en las pruebas de asincronía
  - 11.4 Definimos los resultados con async/await

## JAVA

***Clase 1***

- Finalización del sistema de Estudiantes del cuatrimestre pasado
  - Creación del método estudiante y prueba
  - Creamamos el main -> SistemaEstudiantesApp.java
  - Creación del Método mostrarMenu()
  - Creación del Método ejecutarOpciones()
    - Parte 1 y 2
  - Pruebas

***Clase 1***

- Aplicación de Sistema Estudiantes con Spring Boot
  - Configuración archivo Spring Boot
  - Apertura del archivo con Intellij
  - Configuración de la base de datos en Spring
  - Quitamos los errores y ejecutamos

***clase 2***

- Creamos paquetes modelo
  - Creamamos la clase Estudiante
- Creamamos paquete repositorio
  - Creamos la clase EstudianteRepositorio
- Creamamos paquete servicio
  - Creamamos la clase EstudianteAplicacion

***Clase 3***

- Clase 03 Aplicación de Sistema Estudiantes con Spring Boot -> Parte 2
  - 3.1 Teoría -> Creación del paquete modelo y la clase entidad Estudiante
    - Parte 1, 2 y 3
  - 3.2 Creación del paquete repositorio y la Interface -> EstudianteRepositorio
    - Parte 1, 2 y 3
  - 3.3 Creamos el paquete de servicio y la Interface -> IEstudianteServicio

***Clase 4***

- Clase 04 Aplicación de Sistema Estudiantes con Spring Boot -> Parte 3
  - 4.1 Implementación de la Interface IEstudianteServicio
    - Parte 1: Método listarEstudiante
    - Parte 2: Método buscarEstudiantePorId
    - Parte 3: Método guardarEstudiante y eliminarEstudiante
  - 4.2 Comenzamos con la capa de presentación
    - Parte 1: Implementación de CommandLineRunner
    - Parte 2: Creamos el objeto Logger
    - Parte 3: Configuración básica del main
    - Parte 4: Ejecución y limpieza de consola

***Clase 5***

- Clase 05 Aplicación de Sistema Estudiantes con Spring Boot -> Parte 4
  - 5.1 Orientación hacía la buena configuración
  - 5.2 Aplicación en las teorías
  - 5.3 Teoría y menú
  - 5.4 Comenzamos con el Método ejecutarOpciones
    - Parte 1: listarEstudiantes
    - Parte 2: buscarEstudiantePorId y agregarEstudiante
    - Parte 3: modificarEstudiante
    - Parte 4: eliminarEstudiante y salir
  - 5.5 Ejecutamos y hacemos todas las pruebas

***Clase 6***

- Clase 06 Proyecto Tienda de Libros con SpringBoot y Swing -> Parte 01
  - 6.1 Comenzamos presentando el brief del proyecto
  - 6.2 Configuración y descarga del proyecto
  - 6.3 Abrimos el proyecto y configuramos
    - Parte 1: Abrir proyecto
    - Parte 2: log-back.xml y commit
    - Parte 3: Conexión a la base de datos
      - Parte 1 y 2

***Clase 7***

- Clase 07 Proyecto Tienda de Libros con SpringBoot y Swing -> Parte 02
  - 7.1 Clase entidad Libro
  - 7.2 Creación de la tabla libro en la base de datos
  - 7.3 Capa de Datos -> JpaRepository
  - 7.4 Capa de Servicio -> Esto es de buenas prácticas
    - Parte 1: Interface ILibroServicio
    - Parte 2: Clase LibroServicio => implementación
  - 7.5 Capa de Presentación -> Swing
  - 7.6 Constructor para la inyección de dependencias de Spring

***Clase 8***

- Clase 08 Proyecto Tienda de Libros con SpringBoot y Swing -> Parte 03
  - 8.1 Continuamos con el constructor y el método iniciarForma()
  - 8.2 Terminando con el main
    - Parte 1
    - Parte 2
  - 8.3 Avanzamos con swing y la tabla -> JTable
    - Parte 1
    - Parte 2
    - Parte 3
    - Parte 4

***Clase 9***

- Clase 09 Proyecto Tienda de Libros con SpringBoot y Swing -> Parte 04
  - 9.1 Armando la gráfica con Swing -> JLabel y JTextField
  - 9.2 Agregando los botones
    - Parte 1: Botón agregar
    - Parte 2: Botones para modificar, eliminar y damos forma visual
  - 9.3 Acción del botón Agregar -> Agregar libro con Swing
    - Parte 1
    - Parte 2
    - Parte 3

***Clase 10***

- Clase 10 Proyecto Tienda de Libros con SpringBoot y Swing -> Parte 05
  - 10.1 Comenzamos a trabajar con el botón -> Modificar
    - Parte 1: Acción al seleccionar la tabla
    - Parte 2: Creamos el campo para el idLibro
    - Parte 3: Continuamos con la carga del libro seleccionado
    - Parte 4: Acción con el botón Modificar
    - Parte 5: Terminando con el botón Modificar
  - 10.2 Eliminar Libro -> Botón eliminar
  - 10.3 Pruebas con la aplicación terminada
    - Parte 1: Pruebas y sugerencias de configuración
    - Parte 2: Desactivamos la edición desde la tabla
    - Parte 3: Desactivar la selección múltiple de registros en la tabla

***Clase 11***

- Clase 11 Proyecto Matías Carballo Parte 1
  - 11.1 Introducción y presentación del proyecto
  - 11.2 Explicación del archivo porm.xml
  - 11.3 Explicación del archivo application.yml con variables de entorno
  - 11.4 Explicación Patrones de Diseño utilizados
  - 11.5 Explicación del Repository





