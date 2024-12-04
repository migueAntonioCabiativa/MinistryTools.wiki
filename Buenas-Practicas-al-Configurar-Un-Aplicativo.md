
## 1. El lenguaje de desarrollo de aplicaciones
El idioma que se utilizará para desarrollar la aplicación debe determinarse de antemano. De esta manera, se tiene un solo idioma para módulos, entidades, microflujos, páginas, etc. El idioma preferido para el desarrollo es el inglés.
Existen algunas razones por las que ciertas partes de una aplicación pueden usar otro lenguaje. La razón principal para hacer una excepción sería dentro del modelo de dominio de un módulo de integración. Por ejemplo, cuando el modelo de datos de origen ya está en otro lenguaje.

## 2. Nombre de la aplicación
Cada aplicación recibe un nombre cuando se crea. Asegúrate de utilizar un nombre lógico que te permita identificar fácilmente la aplicación. Probablemente crearás más aplicaciones en el futuro y querrás poder reconocer esta aplicación. Mendix recomienda omitir las fechas o los números de versión de Mendix en el nombre de la aplicación, ya que esa información se puede capturar y extraer de una manera diferente.

## 3. Configuraciones
Cada aplicación tiene al menos una configuración, pero puede tener muchas. Cada aplicación comienza con una única configuración llamada default . Cuando trabajas con varias personas en una aplicación, es beneficioso crear varias configuraciones. Al hacerlo, Mendix recomienda usar nombres relevantes para esas configuraciones, como el nombre del desarrollador o el propósito de la aplicación, como Test o Acceptance . Ten en cuenta que las contraseñas de la base de datos definidas en la configuración serán visibles para otros miembros del equipo, así que ten cuidado con el uso de contraseñas personales que te gustaría mantener en secreto.

## 4. Roles de usuario
Los [roles de usuario] deben tener nombres lógicos que reflejen los diferentes tipos de usuarios que utilizarán la aplicación. Los roles de usuario son singulares y utilizan una notación UpperCamelCase, como FunctionalAdministrator . Los roles de usuario se definen principalmente en inglés, pero existe una opción para nombrarlos en un idioma diferente, ya que el rol de usuario es visible en el frontend.
Cada rol de usuario debe corresponder a un solo rol de módulo por módulo. En otras palabras, un rol de usuario no debe asignarse a múltiples roles de módulo dentro del mismo módulo. Esto ayuda a mantener al mínimo la cantidad de roles de módulo aplicables para un usuario, lo que reduce la complejidad a la hora de comprender el modelo de seguridad y reduce el impacto en el rendimiento de las reglas de seguridad complejas.

## 5. Contraseñas y otros secretos
Guarde siempre la información secreta en un lugar seguro. Un lugar seguro es la base de datos.
