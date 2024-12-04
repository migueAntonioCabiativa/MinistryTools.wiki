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
El atributo de entidad debe reflejar una propiedad de un objeto del mundo real con el que las personas puedan identificarse y que se ajuste al propósito de esa propiedad. Recomendamos evitar abreviaturas, guiones bajos (excepto en el caso descrito en el párrafo siguiente), caracteres matemáticos o cualquier otro carácter especial en los nombres. Los atributos de entidad deben utilizar UpperCamelCase, por ejemplo, FirstName o TelephoneNumber.

Los atributos que no reflejan datos relacionados con el negocio, sino que solo son necesarios por razones técnicas, deben comenzar con un guión bajo ( _).

`Un indicador sólido para determinar si un atributo está relacionado con el negocio o no es si lo capturaría de todos modos si utilizara un proceso exclusivamente en papel. Si lo hiciera, es probable que el atributo aporte valor comercial.`
## 2.3. Asociaciones
### 2.3.1. Nombrar asociaciones múltiples entre entidades
Los nombres de asociaciónn en el modelo de dominio son generados automáticamente por Mendix. Los nombres generados automáticamente siguen las mejores prácticas y deben usarse de manera predeterminada.
Si tiene varias asociaciones entre las mismas entidades, Mendix recomienda ampliar el nombre de la asociación. Extender este nombre con un propósito reconocible aclara dónde debe usar la asociación. Por ejemplo, puede tener una relación entre Person y Address. Una persona puede tener varias direcciones, pero desea especificar cuál es su dirección postal y cuál es su dirección de entrega. Una opción de implementación podría ser que cree dos asociaciones para ese propósito y ajuste los nombres de las asociaciones en consecuencia. Por ejemplo, Person_Address_Delivery.
# 3. Carpetas
## 3.1. Nombres de carpetas
Utilizar nombres de carpeta únicos que identifiquen claramente su contenido. Puede utilizar cualquier combinación de letras y símbolos para identificar una carpeta. Por ejemplo, al agregar un servicio OData publicado a su aplicación, puede nombrar la carpeta que contiene el servicio ODataAPIs u OData_APIs para reflejar su función.

Tenga en cuenta que las carpetas no afectan la ruta completa del recurso. Por ejemplo, al hacer referencia a la carpeta **ODataAPIs** en MyFirstModule, el nombre de la ruta sería MyFirstModule.ODataAPIs.
## 3.2. Estructura de carpetas
La estructura de sus documentos comienza con una clara separación de carpetas. Si utiliza una buena estructura de carpetas, mejorará la capacidad de mantenimiento de su aplicación; podrá encontrar los documentos necesarios más rápidamente y, por lo tanto, podrá desarrollar y corregir más rápidamente.

La agrupación óptima de sus documentos en carpetas depende de las circunstancias y de la funcionalidad de su aplicación.
### 3.2.1. Fuentes relacionadas con el proceso
Cada aplicación consta de procesos. Estructura tus documentos para estos procesos en carpetas que reflejen los procesos individuales y sus pasos.
### 3.2.2. Fuentes relacionadas con la entidad
Cada aplicación tiene documentos necesarios para entidades específicas. Piense en páginas de descripción general para mantenimiento, microflujos de validación que evitan confirmaciones u otros desencadenadores de eventos. Estos tipos de documentos deben estructurarse en una carpeta que lleve el nombre de la entidad. Opcionalmente, se pueden usar subcarpetas para organizar, por ejemplo, **events** y **pages**.
# 4. Microflujos
En general, los nombres de los microflujos deben incluir el tipo de evento que los activa, el nombre de la entidad principal que se está procesando y la operación que se está realizando: **{PREFIX}_{Entity}_{Operation}**. Por ejemplo, **ACT_Vendor_StartWorkflow**.

Existen excepciones, como cuando no existe una entidad principal o existe otra razón para utilizar un nombre diferente para mejorar la comprensión. Lo importante es asegurarse de que el nombre del microflujo indique claramente su propósito.

Para encontrar y reconocer fácilmente el propósito de un microflujo, puede utilizar prefijos estándar. A continuación, se enumeran los propósitos o eventos comunes y sus prefijos estándar. Si varios eventos activan un microflujo, considere utilizar más de un prefijo. Si un microflujo no cumple con ninguno de los patrones que se enumeran a continuación, no debería tener un prefijo.
## 4.1. Microflujos de eventos de entidades
Para algunas entidades se utilizan eventos de entidad que siempre se activan cuando se ejecuta una operación específica en la entidad.

Por ejemplo, un atributo **TotalOrderAmount** se completa automáticamente en función de los valores de importe de las líneas de pedido relacionadas con el pedido. Puede definir un evento posterior a la confirmación que garantice que **TotalOrderAmount** se actualice cuando se guarde una línea de pedido relacionada: ACO_Order_CalculateTotalOrderAmount .

Los microflujos relacionados con dicho controlador de eventos deben tener los siguientes prefijos:


#### Tipo de evento | Prefijo

Antes de comprometerse | BCO_{Nombre de la entidad}

Después de confirmar | ACO_{Nombre de la entidad}

Antes de crear | BCR_{Nombre de la entidad}

Después de crear | ACR_{Nombre de la entidad}

Antes de borrar | BDE_{Nombre de entidad}

Después de eliminar | ADE_{Nombre de entidad}

Antes de la reversión | BRO_{Nombre de la entidad}

Después de la reversión | ARO_{Nombre de entidad}


## 4.2. Microflujos de atributos calculados
En el caso de los atributos, puede optar por almacenar el valor en la base de datos o calcularlo en función de un microflujo. En el caso del microflujo que realiza el cálculo, debe utilizar **CAL_** como prefijo y hacer referencia a la entidad y al atributo que se está calculando. El cálculo se activa cuando muestra la entidad en una página o la utiliza en un microflujo. En una página, el atributo de cálculo del objeto se actualiza si sale del objeto y vuelve a él de cualquier forma (a través de botones o pestañas de paginación o volviendo a ingresar a la página).

#### Tipo de evento | Prefijo
Cálculo | CAL_{Nombre de entidad}_{Nombre de atributo}

## 4.3. Microflujos basados ​​en páginas
Las páginas tienen una serie de eventos que pueden desencadenar un microflujo. Consulte la siguiente lista para ver ejemplos y prefijos:

#### Tipo de evento | Prefijo | Usado en
Al ingresar al evento | OEN_{Propósito} | Elementos de entrada

En caso de cambio de evento | OCH_{Propósito} | Elementos de entrada

Evento de permiso | OLE_{Propósito} | Elementos de entrada

Fuente de datos | DS_{Propósito} | Vista de datos, vista de lista, cuadrícula de datos, cuadrícula de plantillas

Botón de acción | ACT_{Propósito} | Elemento de menú, elemento de navegación, microflujo y botón de acción, botón desplegable(históricamente se utilizaba “IVK_”)

## 4.4. Microflujos de flujo de trabajo
Puede llamar a un microflujo desde un flujo de trabajo. Consulte la lista de ejemplos y prefijos en la siguiente tabla:
#### Tipo de evento | Prefijo | Descripción
Asignación de usuarios | mujer_ | Devuelve una lista de usuarios que pueden realizar la tarea del flujo de trabajo.

Acción del sistema | WFS_ | Acepta un objeto de flujo de trabajo y devuelve un resultado de tarea de flujo de trabajo.

En el evento creado | CFM_ | Se inicia cuando se crea una tarea de usuario y acepta un objeto de flujo de trabajo.

## 4.5. Microflujos de validación


# 5. Flujos de trabajo
Las pautas a continuación pueden ayudarlo a elegir un nombre breve pero significativo para su flujo de trabajo:

El nombre coincide con el nombre de la entidad de contexto

El nombre se compone de un sustantivo + verbo (por ejemplo, EmployeeOnboarding )

El nombre refleja de qué se trata el proceso, cuál es el objetivo del proceso.

# 6. Otros tipos de documentos
## 6.1. Diseños y fragmentos
Los diseños y fragmentos deben identificarse con prefijos.
#### Document Type | Prefix
Diseño para web responsive | Responsive_

Diseño para tableta (web) | Tablet_

Diseño para teléfono (web) | Phone_

Diseño para teléfono nativo | NativePhone_

Diseño para ventana emergente | Popup_

Diseño específico del Atlas | Atlas_

Retazo| SNIP_

## 6.2. Enumeraciones
[Las enumeraciones](https://docs.mendix.com/refguide/enumerations/) deben identificarse con un prefijo. El nombre de la enumeración debe reflejar su contexto comercial, por ejemplo, ENUM_ShippingStatus.

#### Document Type | Prefix
Enumeration | ENUM_

##6.3. Pages
Las páginas utilizan un sufijo para indicar su uso.

Las páginas que muestran una descripción general de una sola entidad deben tener el **sufijo** _Overview .

Las páginas que sirven para crear, editar o ver datos de entidades, y que no son parte de un proceso, deben tener el sufijo **_New**, **_Edit**, **_NewEdit** o **_View**.

Las páginas que se utilizan para realizar una selección de un objeto tienen un sufijo _Select, mientras que las páginas de selección de múltiples objetos deben tener el sufijo **_MultiSelect**.

Las páginas que se utilizan como páginas de información sobre herramientas deben tener el sufijo **_Tooltip**.

Las páginas que se llaman cuando se ejecuta una tarea de usuario en un flujo de trabajo tienen el sufijo _Workflow . Hay una página de tarea por tarea de usuario. Estas páginas siempre tienen una vista de datos WorkflowUserTask y son específicas para ejecutar tareas de flujo de trabajo.


#### Propósito de la página | Sufijo
Listar objetos de un único tipo de entidad | _Overview
Crear un objeto | _New

Actualizar un objeto | _Edit

Crear o actualizar un objeto | _NewEdit

Ver un objeto (solo lectura) | _View

Seleccione un solo objeto | _Select

Seleccionar varios objetos | _MultiSelect

Información sobre herramientas | _Tooltip

Interactuar con una tarea de usuario | _Workflow


## 6.4. Documentos de integración
Los documentos utilizados para respaldar la integración deben tener los prefijos que se enumeran a continuación.

####Tipo de documento | Prefijo
Mapeo de importación | Inm_

Mapeo de exportación | EXM_

Definición de esquema XML | XSD_

Estructura JSON | JSON_

Enlace profundo | DL_


## 6.5. Páginas de inicio
Puede definir las páginas de inicio por dispositivo y función en su navegación. Los nombres de página recomendados se enumeran a continuación:

#### Tipo de evento | Dispositivo | Nombre de la página
Página de inicio predeterminada | Desktop | Home_Desktop_Default

Página de inicio predeterminada | Tablet | Home_Tablet_Default

Página de inicio predeterminada | Mobile | Home_Phone_Default

Página de inicio basada en roles | Desktop | Home_Desktop_{User role}

Página de inicio basada en roles | Tablet | Home_Tablet_{User role}

Página de inicio basada en roles | Mobile | Home_Phone_{User role}

