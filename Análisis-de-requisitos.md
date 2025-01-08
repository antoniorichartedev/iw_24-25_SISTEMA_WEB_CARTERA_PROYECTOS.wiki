# 1. Requisitos de tecnología
Utilizamos:
- Java 23
- Vaadin 24.5.3
- Spring framework 6
- MySQL 8.2.0

# 2. Requisitos de información
Tenemos:

## Usuario
Contiene la información relevante a un Usuario del sistema. Tenemos el nombre propio del usuario, el correo, el nombre de usuario, la contraseña, etc. También, tienen los datos relativos a cada uno de los roles que el Usuario tendrá en el sistema:
- CIO -> tendrá las relaciones correspondientes a los **formularios** que rellena para hacer las valoraciones al proyecto.
- OT (Oficina Técnica) -> igual que el CIO.
- Solicitante -> unidadSolicitante, se rellenará en el formulario de solicitud de proyecto.
- Promotor -> cargo, el cargo que tiene y aparte los proyectos que tiene que avalar.

## Formulario
Contiene la información necesaria para saber qué proyecto se ha valorado y quién lo ha valorado. Estos formularios los rellena el CIO y la OT, de manera que, si en un registro aparece la id del CIO que ha hecho un formulario, pero no la del OT, quiere decir que es el formulario específico del CIO. Análogamente, ocurre igual con la OT. Almacenamos la puntuación y las id´s del CIO y de la OT.

## Proyecto
Contiene la información necesaria del proyecto, con sus documentos y tal. Cuando se solicita un proyecto a través de la app, se crea una nueva instancia de proyecto en el estado de `Sin Avalar`, de manera que, cualquier usuario que entre a la app, no puede ver aquellos proyectos que todavia no han sido avalados. Cuando un proyecto ya ha sido avalado, valorado por el CIO y la OT y el CIO decida llevar a cabo el proyecto, su estado pasa a ser en desarrollo, de manera que, ahora sí, todos los usuarios pueden ver ese proyecto.

## Convocatoria
Tenemos toda la información referida a las convocatorias en las que se pueden mandar solicitudes de proyectos. Aquí tenemos la `fecha de inicio`, la `fecha de fin`, `nombre` y `actividad`, que se refiere a que si la convocatoria actual está activa o no.

**Si desea saber más información, véase los diagramas.**   

# 3. Requisitos funcionales
Tenemos:

## Administrar Usuarios
El usuario con el rol de `ADMIN`, puede gestionar todos los usuarios registrados en el sistema.

## Editar Usuario
El usuario, con cualquier rol, puede editar sus datos personales.

## Ver proyectos
El usuario, con `cualquier rol`, puede ver los proyectos (que no solicitudes) que están en curso.

## Ver proyectos Usuario
El usuario que haya solicitado proyectos, puede ver el listado de sus proyectos, ya sean solicitados o en curso.

## Valorar Proyecto (tanto para el CIO como para la OT)
El usuario con el rol de `CIO` y `OT`, realizan un formulario para valorar estratégica y técnicamente, respectivamente, un proyecto en concreto.

## Solicitar Proyecto
El usuario, con el rol de `USER` y `PROMOTOR`, puede solicitar una propuesta de proyecto, rellenando el formulario que se le facilita.

## Avalar Proyecto
El usuario, con el rol de `PROMOTOR`, avala el proyecto para que el CIO y la OT puedan valorarlo estratégica y técnicamente, respectivamente.

## Confirmar Proyecto
El usuario, con el rol de `CIO` (siendo el máximo responsable), confirmará o rechazará el proyecto.

## Gestionar convocatorias
El usuario, con el rol de `CIO`, puede gestionar las convocatorias.

## Confirmar Cuenta
Cualquier usuario que se registre en la app, el servicio de mensajería le facilitará un correo con un código de registro y un enlace al que debe de acceder para introducir dicho código, de manera que, su cuenta se activará.

## Enviar notificación
Se notificará al usuario de cualquier cambio en su solicitud de proyecto o proyecto en curso.

## Consultar preguntas frecuentes
Cualquier usuario puede ver las preguntas frecuentes para poder solucionar las dudas que tenga acerca de la app y sus funcionalidades.

# 4. Reglas de negocio
* Un proyecto no se evaluará por el ´CIO´ y ´OT´ hasta que el ´Promotor` lo haya avalado.
* Solo los administradores del sistema podrán gestionar los usuarios registrados.
* Un usuario NO LOGGEADO en el sistema solo podrá ver los proyectos que están en curso o completados. Los que estén sin avalar, no.
* Tanto la importancia como la priorización van del 1 al 5, siendo 1 mayor prioridad o importancia y 5 menor.
* Para hacer cualquier caso de uso con la aplicación, el usuario debe estar loggeado.
* Todo Usuario debe tener la cuenta activada, de lo contrario, se eliminará.
* Todos los usuarios solo pueden modificar, de su perfil, el nombre, el nombre de usuario y la contraseña.

# 5. Requisitos no funcionales
## Seguridad
* El sistema ofrece un sistema de verificación en dos pasos para el registro de usuarios.
* El sistema ofrece un sistema de autenticación mediante usuario y contraseña.
* El sistema almacena las contraseñas cifradas, incrementando así la seguridad en el sistema.

## Operabilidad
* La app es fácil de usar y manejar.
* La app tiene la estética cuidada y muy vistosa, de manera que ofrece una buena experiencia al usuario.
* La app tiene una pantalla de bienvenida para iniciar sesión o registrarse en el sistema.
* La app te marca donde estás en cada momento.

## Portabilidad
* La app funciona en cualquier sistema operativo (Windows, MacOS, Linux) y en cualquier navegador web (Chrome, Firefox, Opera GX) ya sea del lado del servidor o del cliente.

## Eficiencia
* Las peticiones del sistema tienen un tiempo de respuesta medio inferior a 2 segundos.
* El sistema es capaz de atender satisfactoriamente a un buen número de usuarios concurrentes.

## Fiabilidad
* El sistema maneja correctamente los errores que el usuario pueda cometer durante la utilización del mismo.

## Mantenibilidad
* Poco código duplicado.
* El sistema es modular y está bien estructurado.
* El código fuente tiene comentarios para entenderlo mejor.

# 6. Captura de requisitos
Los requisitos se han capturado en las propias diapositivas de los objetivos del proyecto y preguntando al profe.

# 7. Herramientas de modelado.
Hemos utilizado la herramienta `draw.io` para hacer el modelado UML y `structurizr` para el modelado de los diagramas C4

