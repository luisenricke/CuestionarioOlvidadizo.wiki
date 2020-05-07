# Custionario Olvidadizo

## Tabla de contenidos

## Introducción

Una encueta es una herramienta de la investigación muy poderosa para la investigación para demostrar/refutar información. La habilidad de generar encuestas de manera inmediata es muy importante porque no sabes la disponibilidad de los encuestadores.

### Porposito

El proyecto tiene como por objetivo generar una alternativa a las plataformas ya existentes para crear y aplicar una encuesta. Se ofrecera el servicio de forma anonima, recabando la menor información posible de los usuarios. Se tratará de ofrecer la mayor facilidad y experiencia al usar la aplicación, generando una aplicación web y mobil en donde los usuarios podrán interactuar con cualquiera de las dos opciones.

Adicionalmente, el proyecto es Open-Source, por ello, cualquiera esta invitado para colaborar con el proyecto, ya sea para mejorar el código, diseño y/o infrestructura.

### Meta/Objetivo

El objetivo de este proyecto es tener una aplicación web y una mobile, en donde trabajan de manera conjunta. Con el objetivo de hacer una solución facil de implementar y de manera gratuita.

En la aplicación web será capaz de visualizar los cuestionarios activos y consultar las estadisticas de ellos. Se priorizara las estadisticas sobre quien lo respondiendo, asegurandodnos de que sea lo más anonimo posible. Se restringira la página con el objetivo de mantener la cantidad de registros limitada. Además, también podrá contestar los cuestionarios.

En la aplicación mobile su unica funcion será la de contestar los cuestionarios.

Se evaluará la posibilidad de integrar la estadistica desde donde se hizo la encuesta.

Al final del proceso de la escuesta, se dispone a realizar un reporte general y enviarlo a una fuente, para que despues, se limpia la información registrada automáticamente.

### Interesados

- Propietario: [Luis Villalobos](https://twitter.com/luisenricke)
- Usuario: Todo aquel que quiera implementar sus propias encuestas de una manera alternativa.
- Comunidad del Open-Source: Todo aquel que quiera colaborar en el proyecto para mejorarlo y/o aprender.

## Analisis de riesgo

Porque la aplicación por el momento es autogestionada se utilizará herramientas/servicios gratuitas y se tratará de orientar las caracteristicas respecto a las limitaciones que se presentan.

### Supuestos

- Por las facilidades que presenta almacenar y desplegar la aplicación web se utilizara Heroku. Al usar este servicio, se utilizará Postgres.

- Por las limitaciones de espacio se tendrá que hacer un mecanismo de migración de la información de forma manual y limpiar la base de datos.

- Se tendrá que restringir quien podrá crear los cuestionarios y el numero de ellos.

- Generar estadisticas e informe conforme a la información recolectada del cuestionario.

- Se tendrá que tener un mecanismo para responder los cuestionarios hechos.

- Se creara una API especial para contestar los cuestionarios. En el cuerpo de la petición se tendrá que checar si esta autorizado para hacer la solicitud.

- En caso de estar al limite de los registros se tendrá que crear un mecanismo de contingencia.

- Se habilitara los diferentes tipos de preguntas como: cerrada, abierta, opcional.

### Limitaciones

- Heroku:
	1. El uso de Postgres de gestor de base de datos.

- Heroku/Postgres:
	1. Limite de 10,000 registros | [documentación](https://devcenter.heroku.com/articles/heroku-postgres-plans#row-limit-enforcement)
	2. Limite de 20 de conecciones
	3. No hay soporte para los registros en la base de datos
	4. No hay encriptacion de la información
	5. La relación de las tablar no tendrá que ser tan complejo para poder soportar cualquier operacion en la base de datos

### Riesgos

- Heroku:
	1. Se tendra que verificar si esta activo al mes, ya se puede caer si no se usa por la tolerancia al tiempo de inactividad de 4hrs.

- Heroku/Postgres:
	1. El soporte de queries pesados pueden ser no satisfactorios
	2. Para hacer migraciones posiblemente se tendra que resetear la base de datos

### Fuera de alcance

- Generar repaldo de todos los cuestionarios y sus respuestas.

- Notifiación personalizada cuando se haya creado un cuestionario nuevo.

- Manejo de contenido multimedia en los cuestionarios.

- Almacenamiento de información personal.

- Busquedas de cuestionarios.

## Casos de uso

- Creación de cuestionario, se necesita un chequeo si tendrá la capacidad de soportar un número minimo de respuestas respecto a los registros hechos.

- El dueño del cuestionario tendrá unicamente acceso a las estadísticas de las respuestas.

- Habilitar el registro registrido. Se tendrá que tener una validdación especial para usuarios externos.

- El usuario una vez teniendo una cuenta podra entrar a su cuenta.

- El cuestionario podrá tener diferentes tipos de pregunta, como por ejemplo, opción abierta, multiple, binaria.

- El cuestionario será capaz de ser registrada a través de una peticion POST.

- Al enviar el cuestionario debe de tener un método de autentificacion/validación.


## Diseño

### Base de datos

El modelado de la base de datos esta a sujeta a cambios.

![Base de datos][database]

### APIs

GET 	/api/encuestas 		-> Encuestas disponibles

```Headers
Authentification: "MasterKey"
```

GET		/api/encuesta/{id} 	-> Mostrar las preguntas del cuestionario {id}

```Headers
Authentification: "MasterKey"
```

POST	/api/encuesta/{id}	-> Contestar las preguntas del cuestionario {id}

```Headers
Authentification: "GeneretedHashKey"
```

```JSON
/* --- Body --- */
{
	"quiz_id": 1,
	"key": "GeneretedHashKey",
	"questions":[
		{
			"question_id": 1,
			"option_id": null,
			"answer": "Test"
		},
		{
			"question_id": 2,
			"option_id": 100,
			"answer": null
		},
	]
}
```


### Arquitectura


## Escenarios en funcionamiento

## Propuesta

### Documentación

Hay varias limitantes y riesgos que se deben de considerar al usar un servicio como lo es Heroku en su version gratuita. Posiblemente si se convierte en un proyecto escalable se valorará la opción de adquirir la versión pagada o cambiar de servicio.

Se investigará como verificar la autentificación a través de Spring y como hacer recibir unicamente peticiones autorizadas.

### Programación web

### Programación mobile

## Registro de cambios (0.3)

- [0.1](https://github.com/luisenricke/CuestionarioOlvidadizo/wiki/High-Level-System-Design/ee4cb8c83df052e2ee9d5f82494e35201ceaf87c):
	- Generar documento del proyecto
	- Limitaciones del serivcio de Heroku
	- Descripción del proyecto
- [0.2](https://github.com/luisenricke/CuestionarioOlvidadizo/wiki/High-Level-System-Design/5e4f296a20b86ae0a0ab83159c22edf0961d6647):
	- Casos de uso
	- Diseño de la base de datos
	- Diseño y respuestas de las APIs
- 0.3:
	- Crear limitantes para los cuestionarios, preguntas y opciones a generar
	- Identificar cuantos cuestionarios pueden existir sin agotar los registros
	- Mejorar las APIs
	- Agregar los diagramas de arquitectura
	- Agregar los diagramas de secuencia


<!-- Recursos -->
[database]: https://raw.githubusercontent.com/luisenricke/CuestionarioOlvidadizo/master/assets/Database.png "Base de datos"