# Playwright

# Kraken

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
