| Framework | Tests | 
| --------- | ----- |
| Kraken    | 15    |
| Playwright| 45    |
| **Total** | **60**|

**Nota**: los 60 escenarios creados corresponden a los 60 escenarios esperados para un equipo de _2 miembros_ de acuerdo al ajuste de carga de trabajo.

# Playwright

## Estrategias de Generación de Datos
![data-generation-arch](https://github.com/user-attachments/assets/298fbdf0-5a19-4cdd-ae87-9745dfbf94cb)
Se creo un nuevo "módulo" para unificar las distintas estrategias de generación de datos utilizando el patrón de diseño de software de [_strategy_](https://en.wikipedia.org/wiki/Strategy_pattern). Dependiendo de la estrategia que se desee utilizar, esta se puede configurar en el archivo `./tests/config/config.ts` (indicaciones específicas disponibles en el `README.md`). De este modo, se redujo el trabajo que se necesitaba para incorporar todas las estrategias en todos los tests y se redujo la futura carga de trabajo si se requiere incorporar nuevas estrategias o modificar las estrategias de generación de datos. Por ejemplo, se pudieron deducir nuevos escenarios rápidamente cambiando los valores frontera y la estrategia de generación.

Adicionalmente, se identificaron tres dominios de datos que se necesitaban cargar para la prueba: datos de miembros, datos de un _post_ y datos de configuración de un admin ("_settings_"). Por lo tanto, se dividieron en distintos proveedores de datos y se encapsularon todos en un "gran proveedor", `DataProvider.ts`.

Para incluir estos casos en todos los tests de la _suite_, se exportó un _fixture_ de _test_ que incluye el _data provider_ en los argumentos de cada test. Este se puede hallar en `./tests/fixtures/dataGenerator.ts`. De este modo, solo se remplazan los datos usados en cada escenario y se utiliza el proveedor.

Por último, se soportan las tres estrategias de generación de datos de prueba: completamente aleatorio (_random_), pseudo-aleatorio y _a priori_. Estas se implementaron para cada uno de los dominios identificados.

### **Aleatorio (RANDOM):**

**Descripción:** Los datos generados son completamente aleatorios, lo que significa que no siguen ningún patrón o relación predefinida.

**Aplicación en los escenarios de prueba:** Si se utilizara esta estrategia, los datos de los títulos, contenidos y fechas de publicación serían generados aleatoriamente para cada prueba, lo que podría ayudar a verificar cómo el sistema maneja una variedad infinita de entradas sin patrones específicos.

**En el Data Provider:** La clase DataProvider seleccionaría un PostRandomProvider para generar el título, contenido, fecha y hora de las publicaciones.

### **Pseudo-Aleatorio Dinámico (PSEUDO_RANDOM):**

**Descripción:** Los datos son generados aleatoriamente, pero guardan alguna relación lógica o coherencia dentro de un mismo conjunto de datos. Esto permite que los datos se relacionen entre sí de forma controlada, pero aún así tengan un componente de aleatoriedad.

**Aplicación en los escenarios de prueba:** Este enfoque podría ser útil en los casos donde se desea probar diferentes combinaciones de fecha y hora, asegurando que los datos generados sigan un patrón coherente con el contexto de la prueba.

**En el Data Provider:** Se utilizaría un PostRelatedProvider para generar datos relacionados, asegurando que las publicaciones tengan una fecha y hora que respalden la coherencia del conjunto de pruebas.

### **Pool A Priori (A_PRIORI):**

**Descripción:** Los datos son pre-generados y almacenados. Esto implica que no se genera ningún dato de forma dinámica durante la prueba, sino que se reutilizan datos que se han preparado previamente. Esta estrategia es útil cuando se desea controlar estrictamente los datos utilizados en las pruebas.

**Aplicación en los escenarios de prueba:** Al emplear esta estrategia, los datos de las publicaciones, como el título, el contenido y la fecha de publicación, se generan de antemano, lo que permite verificar el comportamiento del sistema con un conjunto fijo y conocido de datos. Esto asegura que las pruebas se ejecuten bajo condiciones muy controladas, lo que es especialmente útil para verificar si el sistema maneja correctamente las fechas válidas o inválidas.

**En el Data Provider:** La estrategia PostAPrioriProvider se utilizaría para recuperar datos predefinidos para los posts, asegurando que las publicaciones de prueba tengan valores específicos ya almacenados, tanto para títulos, contenidos, fechas y horas.

## Conteo de escenarios
Ya que se tienen 15 escenarios base (5 son nuevos y evalúan _distintos_ casos frontera) y 3 estrategias de generación de datos para cada escenario, se tiene un total de 45 escenarios en esta suite de pruebas. 

## Escenarios Aplicados
## [**Funcionalidad 3: Eliminar un miembro**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)
### E7: Delete member
Se borra un miembro existente del servicio web exitosamente.

## [**Funcionalidad 5: Actualizar el correo de un miembro**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)
### E8: Correo válido
El correo actualizado es válido, entonces se actualiza exitosamente.
### E9: Correo inválido (sin dominio)
El correo actualizado es inválido ya que no tiene dominio, entonces no se actualiza.
### E10: Correo inválido (repetido)
El correo actualizado es inválido ya que está repetido, entonces no se actualiza.
### E11: Correo inválido (sin arroba)
El correo actualizado es inválido ya que no tiene arroba (@), entonces no se actualiza.
### E12: Correo inválido (muy largo)
El correo actualizado es inválido ya que es demasiado largo (191 caracteres), entonces no se actualiza.
### E13: Correo inválido (vacío)
El correo actualizado es inválido ya que es demasiado corto (está vacío), entonces no se actualiza.

## [**Funcionalidad 6: Programar una publicación**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E1: Programar una publicación con fecha válida**
En este escenario, se prueba que un administrador puede programar correctamente una publicación con una fecha y hora válidas. La prueba verifica que, al ingresar la información correcta, la publicación se programe y aparezca en la lista de publicaciones programadas. La estrategia de Pool a Priori utilizaría fechas y horas predefinidas, asegurando que el sistema reciba siempre datos válidos. El pseudo-aleatorio dinámico generaría fechas dentro de un rango válido, mientras que el aleatorio podría generar datos de fecha y hora completamente aleatorios, lo que pondría a prueba la robustez del sistema ante posibles errores.

### **E2: Programar una publicación con fecha inválida**
Este escenario valida cómo el sistema maneja una fecha inválida al intentar programar una publicación. El administrador intenta programar una publicación con una fecha no válida (por ejemplo, en el pasado o con una hora fuera de rango). Con Pool a Priori, se usarían fechas predefinidas incorrectas para asegurar que el sistema identifique y maneje estos errores. El pseudo-aleatorio dinámico podría generar fechas incorrectas dentro de los límites establecidos, mientras que el aleatorio podría probar cómo el sistema responde ante fechas completamente inesperadas y erróneas, verificando la robustez del manejo de errores.

## [**Funcionalidad 7: Agregar un miembro a la página**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E3: Crear un nuevo miembro con un correo válido**
En este escenario, se prueba que un administrador puede agregar un miembro con un correo válido. El administrador ingresa un nombre y correo válidos y guarda la información, lo que debería agregar el nuevo miembro correctamente en la lista. La estrategia de Pool a Priori usaría correos válidos predefinidos, asegurando que el sistema reciba siempre datos correctos. El pseudo-aleatorio dinámico generaría correos válidos dentro de patrones conocidos, mientras que el aleatorio podría generar correos válidos completamente nuevos, verificando la flexibilidad del sistema para aceptar distintos formatos.

### **E4: Crear un nuevo miembro con un correo inválido (sin arroba)**
Este escenario verifica cómo el sistema maneja un correo inválido antes de permitir la creación del miembro. El administrador intenta ingresar un correo inválido (sin el símbolo "@"), lo que debería generar un borde rojo alrededor del campo de correo. Posteriormente, el administrador corrige el correo a uno válido, y el sistema debería aceptar el cambio sin errores. La estrategia de Pool a Priori utilizaría correos inválidos predefinidos para asegurar que el sistema maneje adecuadamente estos casos. El pseudo-aleatorio dinámico generaría correos con errores dentro de patrones conocidos, mientras que el aleatorio probaría cómo el sistema responde a entradas completamente incorrectas, evaluando su capacidad para manejar errores y correcciones.

### E14: Crear un nuevo miembro con un correo inválido (sin dominio)
Se intenta crear un nuevo miembro con un correo inválido ya que no tiene dominio. Por lo tanto, no se puede crear el nuevo miembro a menos de que se cambie el correo por uno válido.

### E15: Crear un nuevo miembro con un correo inválido (demasiado largo)
Se intenta crear un nuevo miembro con un correo inválido ya que excede los 191 caracteres. Por lo tanto, no se puede crear el nuevo miembro a menos de que se cambie el correo por uno válido.

## [**Funcionalidad 8: Configurar el idioma de las publicaciones**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E5: Cambiar configuración de idioma válido**
Este escenario verifica que un administrador pueda cambiar el idioma de las publicaciones a uno válido. El administrador selecciona un idioma válido desde las opciones de configuración, lo edita y guarda el cambio. El sistema debería actualizar el idioma correctamente y reflejar la modificación en la interfaz. La estrategia de Pool a Priori utilizaría idiomas predefinidos válidos, asegurando que el sistema siempre reciba un idioma aceptable. El pseudo-aleatorio dinámico generaría códigos de idioma válidos basados en patrones conocidos, mientras que el aleatorio podría incluir nuevos idiomas válidos dentro de los estándares, evaluando la flexibilidad del sistema para aceptar distintos códigos.

### **E6: Cambiar configuración de idioma inválido**
En este escenario se prueba cómo el sistema maneja la entrada de un idioma inválido. El administrador intenta cambiar el idioma a un código inválido, lo que debería resultar en un error o en que el sistema no guarde el cambio. Tras ingresar un código inválido, el sistema debería no permitir que el idioma se guarde y debería mantener el idioma original. La estrategia de Pool a Priori utilizaría códigos de idioma predefinidos que son inválidos, asegurando que el sistema detecte estos errores de entrada. El pseudo-aleatorio dinámico generaría códigos de idioma incorrectos dentro de patrones comunes, mientras que el aleatorio generaría códigos completamente inválidos, evaluando la capacidad del sistema para manejar estos casos de error.

# Kraken

## Estrategias de Generación de Datos

Para el caso de Kraken, se han empleado tres enfoques principales en la estrategia de generación de datos para las pruebas: Pool a Priori, Pseudo-Aleatorio Dinámico y Aleatorio. Cada una de estas estrategias tiene un propósito específico y se utiliza según el tipo de prueba que se esté ejecutando, permitiendo una flexibilidad en la generación de datos y asegurando que el sistema se pueda evaluar bajo diversas condiciones.

### **1. Pool a Priori**

**Descripción:** En esta estrategia, los datos se toman de un conjunto predefinido y almacenado, que es proporcionado por el archivo properties.json. Esta estrategia se utiliza para asegurar que los datos utilizados en las pruebas sean coherentes y controlados, permitiendo una verificación precisa del comportamiento del sistema con entradas conocidas.

**Aplicación en Kraken:** Los datos predefinidos en properties.json se emplean para alimentar las pruebas, asegurando que las entradas de datos como nombres, emails, fechas y otros valores críticos sean consistentes a lo largo de las ejecuciones. Esta estrategia es ideal para las pruebas donde se requiere un conjunto fijo de datos para verificar la integridad del sistema.

**Ventajas:** Garantiza que los datos sean siempre los mismos, lo que facilita la reproducibilidad de las pruebas y la depuración de fallos.

### 2. Pseudo-Aleatorio Dinámico

**Descripción:** En este enfoque, los datos se generan de manera pseudo-aleatoria, pero respetando ciertas restricciones necesarias para garantizar que los datos sean válidos y relevantes para la prueba. Para esto, se utilizan pasos específicos definidos en el flujo de prueba que controlan cómo se generan los datos.

**Aplicación en Kraken:** Se utiliza la librería Faker para generar datos como nombres, emails, fechas y otros campos, pero con restricciones que aseguran que los datos generados sean apropiados para cada tipo de prueba. Por ejemplo, la fecha generada podría ser válida dentro de un rango específico o el email generado podría seguir un formato correcto.

**Ventajas:** Permite generar datos variados sin perder control sobre su validez, lo que es útil para pruebas que requieren un grado de aleatoriedad, pero que necesitan mantener la coherencia y la relevancia de los datos generados.

### **3. Aleatorio**

**Descripción:** En esta estrategia, los datos son generados de manera completamente aleatoria, sin restricciones predefinidas, lo que implica una mayor variabilidad en los resultados. Esta estrategia es útil cuando se necesita probar el sistema con datos completamente impredecibles.

**Aplicación en Kraken:** Para la generación de datos aleatorios, Kraken utiliza su propia herramienta que genera cadenas de texto, correos electrónicos, fechas y nombres de manera completamente aleatoria. Esto permite simular entradas de datos que no siguen ningún patrón específico, lo que es útil para evaluar cómo el sistema maneja entradas totalmente imprevisibles.

**Ventajas:** Ofrece una cobertura amplia y diversa de casos posibles, ideal para probar la capacidad del sistema para manejar datos impredecibles y situaciones no contempladas.

## Escenarios Aplicados

## [**Funcionalidad 6: Programar una publicación**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E1: Programar publicación con fecha valida**

_**E1.1 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha válida - Estrategia Pool a Priori**_
En este escenario, el usuario inicia sesión en la plataforma Ghost y crea una publicación, programándola para una fecha válida previamente definida. Se utiliza la estrategia de pool a priori, donde los datos, como el título de la publicación, el contenido, la fecha y la hora, son estáticos y configurados antes de ejecutar la prueba. Esto garantiza un control estricto sobre las variables, permitiendo centrarse exclusivamente en validar el flujo de programación, desde la creación hasta la confirmación del post programado. Este enfoque asegura resultados consistentes, eliminando incertidumbres asociadas a datos dinámicos o aleatorios.

_**E1.2 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha válida - Estrategia Pseudo-Aleatoria Dinámica**_
Este escenario simula la creación y programación de una publicación en Ghost, pero, a diferencia del anterior, utiliza datos generados dinámicamente con herramientas como faker.js. Tanto el título como el contenido de la publicación, así como la fecha y la hora de programación, son generados de manera pseudo-aleatoria pero válida, asegurando que cumplan con las restricciones del sistema. Esto no solo verifica que el sistema funcione correctamente con entradas legítimas variadas, sino que también explora cómo maneja combinaciones únicas que pueden no estar presentes en datos predefinidos. El escenario refleja una interacción más realista, con datos que cambian en cada ejecución, replicando situaciones de uso cotidiano.

_**E1.3 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha válida - Estrategia Datos Aleatorios**_
En este escenario, el usuario accede a Ghost, crea una publicación y programa su publicación utilizando datos completamente aleatorios, como cadenas alfanuméricas generadas en tiempo de ejecución y fechas estructuradas válidas pero inesperadas. Los datos no respetan el formato requerido, su aleatoriedad introduce casos menos comunes o inusuales. Esta estrategia permite probar la robustez del sistema frente a entradas imprevistas mientras se mantiene dentro de los límites de lo que se considera válido. Es útil para identificar posibles errores en situaciones límite o escenarios no considerados explícitamente durante el diseño del sistema.

### **E2: Programar publicación con fecha invalida**

_**E2.1 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha inválida - Estrategia Pool a Priori**_
Este escenario evalúa el comportamiento del sistema al intentar programar una publicación en Ghost con datos estáticos predefinidos pero deliberadamente inválidos, como fechas y horas que no existen o que no son aceptables. El usuario accede a la plataforma, crea una publicación con un título y contenido configurados previamente, y utiliza una fecha y hora no válida para programar. La estrategia de pool a priori asegura un control completo sobre las entradas, permitiendo analizar la respuesta exacta del sistema ante errores predecibles. Esto es fundamental para validar que el sistema muestra mensajes de error claros y maneja correctamente escenarios de fallas conocidas.

_**E2.2 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha inválida - Estrategia Pseudo-Aleatoria Dinámica**_
En este escenario, el usuario crea una publicación utilizando datos generados dinámicamente con herramientas como faker.js, incluyendo un título, contenido, y una fecha no válida generada pseudo-aleatoriamente. Este enfoque introduce una mayor variabilidad, probando el sistema con combinaciones de datos inesperadas pero estructuralmente inválidas, como fechas fuera de rango o tiempos mal formateados. La estrategia de pseudo-aleatoriedad dinámica refleja casos de uso más cercanos al comportamiento humano, probando no solo la validación de datos del sistema, sino también su robustez frente a entradas variadas y menos predecibles.

_**E2.3 - Como usuario accedo a la plataforma Ghost, creo una publicación y la programo con una fecha inválida - Estrategia Datos Aleatorios**_
Este escenario utiliza datos completamente aleatorios generados en tiempo de ejecución para simular la creación de una publicación en Ghost. Los títulos, contenidos y fechas de publicación son generados sin un patrón predefinido, asegurando que las fechas resulten inválidas pero con características impredecibles. La estrategia de datos aleatorios permite evaluar cómo el sistema maneja errores en situaciones límite o no previstas. Este enfoque es crucial para identificar vulnerabilidades que podrían no detectarse utilizando datos estáticos o pseudo-aleatorios.

## [**Funcionalidad 7: Agregar un miembro a la página**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E3: Crear miembro con correo valido**

_**E3.1 - Como usuario accedo a la plataforma Ghost, agregó la información de un nuevo miembro válido y se crea correctamente - Estrategia Pool a Priori**_
En este escenario, el usuario inicia sesión correctamente en Ghost y navega a la página de miembros para agregar un nuevo miembro. Utilizando datos estáticos previamente configurados, como el nombre y email del usuario, el sistema valida la información y confirma la creación exitosa del miembro, que luego aparece listado en la página de miembros. La estrategia de pool a priori garantiza que los datos sean válidos y predecibles, lo que permite verificar si el sistema cumple con los requisitos funcionales básicos para este proceso con entradas controladas.

_**E3.2 - Como usuario accedo a la plataforma Ghost, agregó la información de un nuevo miembro válido y se crea correctamente - Estrategia Pseudo-Aleatoria Dinámica**_
Este escenario utiliza datos generados dinámicamente, como nombres y correos electrónicos creados con herramientas de generación pseudo-aleatoria. El usuario accede a la página de miembros, proporciona esta información generada en tiempo de ejecución, y verifica que el miembro sea agregado correctamente y listado en la página. La estrategia de pseudo-aleatoriedad dinámica introduce variabilidad controlada en las pruebas, evaluando cómo el sistema maneja entradas diferentes pero válidas, imitando escenarios más realistas de uso por parte de diversos usuarios.

_**E3.3 - Como usuario accedo a la plataforma Ghost, agregó la información de un nuevo miembro válido y se crea correctamente - Estrategia Datos Aleatorios**_
En este caso, el escenario utiliza datos completamente aleatorios, como nombres generados sin patrones y correos electrónicos que no cumplen con el formato estándar. El usuario accede a la página de miembros, agrega un nuevo miembro con estos datos impredecibles, y verifica su creación exitosa. La estrategia de datos aleatorios prueba la robustez del sistema en situaciones menos predecibles, asegurando que el flujo funcione correctamente incluso con datos inesperados dentro de los límites válidos, y detectando posibles vulnerabilidades en la validación de entradas.

### **E4: Crear miembro con correo invalido**

_**E4.1 - Como usuario accedo a la plataforma Ghost, agrego la información de un nuevo miembro inválido, la corrijo y se crea correctamente - Estrategia Pool A Priori**_
En este escenario, el usuario inicia sesión en la plataforma Ghost y accede a la página de miembros. Primero, intenta agregar un miembro con una dirección de correo electrónico inválida, lo cual genera un error de validación. Luego, corrige la información, ingresando un correo electrónico válido y guarda los cambios. La estrategia de pool a priori se aplica aquí, ya que se utilizan datos predefinidos y válidos para la corrección, asegurando que el sistema pueda manejar entradas erróneas seguidas de una corrección con éxito. La validación se comprueba al no mostrar el borde rojo indicativo del error, y el miembro se crea correctamente.

_**E4.2 - Como usuario accedo a la plataforma Ghost, agrego la información de un nuevo miembro inválido, la corrijo y se crea correctamente - Estrategia Pseudo-Aleatoria Dinámica**_
Este escenario sigue una dinámica similar, pero en lugar de usar datos predefinidos, se generan valores de manera pseudo-aleatoria en tiempo de ejecución. El usuario introduce un nombre y un correo electrónico inválidos, lo que genera un error de validación. Luego, corrige la información, ingresando nuevos datos aleatorios válidos, y guarda nuevamente. La estrategia de pseudo-aleatoriedad dinámica permite simular una amplia variedad de combinaciones de entradas, asegurando que el sistema sea capaz de manejar y validar datos cambiantes y aleatorios, y que la corrección también se maneje adecuadamente.

_**E4.3 - Como usuario accedo a la plataforma Ghost, agrego la información de un nuevo miembro inválido, la corrijo y se crea correctamente - Estrategia Datos Aleatorios**_
En este escenario, el proceso sigue la misma lógica de corrección de datos inválidos, pero aquí los datos de entrada (nombre y correo electrónico) son generados de manera completamente aleatoria. El usuario introduce primero datos aleatorios inválidos y recibe el error de validación correspondiente. Posteriormente, corrige los datos y vuelve a intentar guardar la información. La estrategia de datos aleatorios asegura que se testeen muchas combinaciones posibles de entradas, proporcionando una cobertura de prueba más amplia y asegurando que el sistema maneje correctamente todas las posibles entradas, tanto válidas como inválidas.

## [**Funcionalidad 8: Configurar el idioma de las publicaciones**](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades)

### **E5: Cambiar lenguaje de publicación con código valido**

_**E5.1 - Cambiar el idioma por un código válido - Estrategia Pool A Priori**_
En este escenario, el usuario inicia sesión en la plataforma Ghost y accede a la página de configuración. Luego, navega a las opciones de configuración de idioma y selecciona un idioma válido predefinido. Posteriormente, guarda la configuración y espera un momento para confirmar que el idioma se actualizó correctamente. La estrategia pool a priori garantiza el uso de datos previamente definidos, validando que el sistema maneje correctamente una selección controlada de idiomas válidos.

_**E5.2 - Cambiar el idioma por un código válido - Estrategia Pseudo-Aleatoria Dinámica**_
Aquí, el proceso es similar al del escenario anterior, pero el código de idioma es generado pseudo-aleatoriamente en tiempo de ejecución. Esto permite probar diferentes combinaciones de idiomas válidos sin depender de un conjunto fijo, asegurando que el sistema sea capaz de manejar variaciones dentro de los valores permitidos. El usuario guarda la configuración y confirma que el idioma se actualizó con éxito.

_**E5.3 - Cambiar el idioma por un código válido - Estrategia Datos Aleatorios**_
En este caso, el código del idioma es completamente aleatorio ($string_1), probando una amplia gama de entradas potenciales. Este enfoque valida si el sistema puede aceptar y aplicar configuraciones basadas en datos generados aleatoriamente y que posiblemente no deberían ser aceptados, por lo que se quiere ver la manera en la que responde el sistema a estas situaciones aleatorias e identificar más escenarios de prueba.

### **E6: Cambiar lenguaje de publicación con código invalido**

_**E6.1 - Cambiar el idioma por un código inválido - Estrategia Pool A Priori**_
En este escenario, el usuario inicia sesión en la plataforma Ghost y navega a la configuración de idiomas. Intenta cambiar el idioma del sitio utilizando un código inválido predefinido. El sistema debe rechazar la actualización, mostrando un mensaje de error o impidiendo guardar los cambios.
La estrategia Pool A Priori se utiliza aquí, ya que los datos inválidos son seleccionados previamente y representan valores que se espera que el sistema maneje correctamente. Esto asegura que las reglas de validación implementadas funcionan como se espera al enfrentar casos límite conocidos.

_**E6.2 - Cambiar el idioma por un código inválido - Estrategia Pseudo-Aleatoria Dinámica**_
En este escenario, el usuario accede a la configuración de idiomas y cambia el idioma del sitio utilizando un código generado dinámicamente, siguiendo patrones semi-aleatorios. El sistema debe rechazar la entrada debido a su formato inválido. Aquí se aplica la estrategia Pseudo-Aleatoria Dinámica, ya que los datos son generados dinámicamente con características específicas que simulan entradas erróneas reales pero no predefinidas. Esto permite probar cómo el sistema responde a casos menos predecibles pero factibles en un entorno real.

_**E6.3 - Cambiar el idioma por un código inválido - Estrategia Datos Aleatorios**_
En este escenario, el usuario intenta cambiar el idioma del sitio ingresando un valor completamente aleatorio. El sistema debe detectar que la entrada es inválida y rechazar el cambio. Se aplica la estrategia Datos Aleatorios, ya que los valores generados no tienen restricciones ni patrones específicos, evaluando cómo el sistema maneja entradas inesperadas o incluso maliciosas. Esto permite validar la robustez y seguridad de las validaciones frente a datos impredecibles.

# Incidencias
Se hallaron 7 incidencias relacionadas al manejo de datos inválidos. Estas están [etiquetadas con "invalid"](https://github.com/c4ts0up/MISW4103-202420-G26/labels/invalid) y van desde **INC21 **hasta **INC27**