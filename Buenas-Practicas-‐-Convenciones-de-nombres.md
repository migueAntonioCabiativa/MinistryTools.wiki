# 1. Módulos
## 1.1. Nombres de módulos
Los módulos deben tratarse como servicios independientes reemplazables; por ejemplo, el módulo de cliente debe funcionar como un sistema de gestión de clientes independiente en la medida de lo posible, reemplazable por un sistema de gestión de clientes diferente. Los nombres de los módulos deben tener mayúsculas y minúsculas que identifiquen la responsabilidad del módulo, por ejemplo, **CustomerManagement** o **SharePointIntegration**.
## 1.2. Roles del módulo
Los **roles del módulo** deben tener nombres lógicos que reflejen el acceso que deben tener dentro de un módulo. A diferencia del rol de usuario, el rol del módulo siempre debe estar en inglés, por ejemplo, Administrator o Employee.
# 2. Modelo de dominio
## 2.1. Nombres de entidades
La mayoría de las veces, una **entidad** refleja un objeto del mundo real con el que las personas pueden identificarse. Por lo tanto, el nombre de la entidad también debe reflejar ese objeto e identificar su propósito. A veces, existen excepciones específicas de la aplicación que llevan a la creación de otros tipos de entidad, pero eso depende de usted. El nombre de una entidad es singular, ya que un objeto es una única instancia de la entidad. Un buen ejemplo es usar **Customer** y no **Customers**. Además, recomendamos evitar abreviaturas, guiones bajos, caracteres matemáticos o cualquier otro carácter especial en los nombres de las entidades. Los nombres de entidad también usan UpperCamelCase, por ejemplo, **HousekeepingRecord** o **LogEntry**.
`Si se siguen estas convenciones de nombres de entidades, se evitarán problemas con conflictos de nombres entre módulos y entidades. Por ejemplo, si un módulo llamado Customer contiene una entidad llamada customer (observe la “c” minúscula), se producirá un error de compilación de Java y la aplicación no se ejecutará. Cambiar el nombre de la entidad a Customer resolverá el problema.`
## 2.2. Atributos de entidad
El atributo de entidad debe reflejar una propiedad de un objeto del mundo real con el que las personas puedan identificarse y que se ajuste al propósito de esa propiedad. Recomendamos evitar abreviaturas, guiones bajos (excepto en el caso descrito en el párrafo siguiente), caracteres matemáticos o cualquier otro carácter especial en los nombres. Los atributos de entidad deben utilizar UpperCamelCase, por ejemplo, FirstName o TelephoneNumber .
Los atributos que no reflejan datos relacionados con el negocio, sino que solo son necesarios por razones técnicas, deben comenzar con un guión bajo ( _).
`Un indicador sólido para determinar si un atributo está relacionado con el negocio o no es si lo capturaría de todos modos si utilizara un proceso exclusivamente en papel. Si lo hiciera, es probable que el atributo aporte valor comercial.`
## 2.3. Asociaciones
### 2.3.1. Nombrar asociaciones múltiples entre entidades
Los nombres de asociaciónn en el modelo de dominio son generados automáticamente por Mendix. Los nombres generados automáticamente siguen las mejores prácticas y deben usarse de manera predeterminada.
Si tiene varias asociaciones entre las mismas entidades, Mendix recomienda ampliar el nombre de la asociación. Extender este nombre con un propósito reconocible aclara dónde debe usar la asociación. Por ejemplo, puede tener una relación entre Person y Address . Una persona puede tener varias direcciones, pero desea especificar cuál es su dirección postal y cuál es su dirección de entrega. Una opción de implementación podría ser que cree dos asociaciones para ese propósito y ajuste los nombres de las asociaciones en consecuencia. Por ejemplo, Person_Address_Delivery .
# 3. Carpetas
## 3.1. Nombres de carpetas
Utilizar nombres de carpeta únicos que identifiquen claramente su contenido. Puede utilizar cualquier combinación de letras y símbolos para identificar una carpeta. Por ejemplo, al agregar un servicio OData publicado a su aplicación, puede nombrar la carpeta que contiene el servicio ODataAPIs u OData_APIs para reflejar su función.
Tenga en cuenta que las carpetas no afectan la ruta completa del recurso. Por ejemplo, al hacer referencia a la carpeta ODataAPIs en MyFirstModule, el nombre de la ruta sería MyFirstModule.ODataAPIs.

