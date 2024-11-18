## Escenarios Seleccionados para Pruebas

### Escenarios para "Programar una publicación"

- **E1**: *Como usuario, creo una publicación y la programo con una fecha válida.*
  - **Identificador Único**: `E1`
  - **Funcionalidad Asociada**: [Funcionalidad 6](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-6-programar-una-publicaci%C3%B3n)
  - **Descripción**: El usuario accede a la plataforma, crea una nueva publicación con un título y contenido, la programa con una fecha y hora válidas, y verifica que la publicación esté programada correctamente.

- **E2**: *Como usuario, intento crear una publicación y programarla con una fecha inválida.*
  - **Identificador Único**: `E2`
  - **Funcionalidad Asociada**: [Funcionalidad 6](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-6-programar-una-publicaci%C3%B3n)
  - **Descripción**: El usuario intenta programar una publicación con una fecha inválida. La plataforma muestra un mensaje de error indicando que la fecha no es válida.

### Escenarios para "Agregar un miembro a la página"

- **E3**: *Como usuario, agrego la información de un nuevo miembro válido y se crea correctamente.*
  - **Identificador Único**: `E3`
  - **Funcionalidad Asociada**: [Funcionalidad 7](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-7-agregar-un-miembro-a-la-p%C3%A1gina)
  - **Descripción**: El usuario ingresa a la sección de miembros, agrega un miembro con nombre y correo válidos, y verifica que el miembro esté en la lista sin errores de validación.

- **E4**: *Como usuario, agrego un nuevo miembro con un correo inválido, lo corrijo y se crea correctamente.*
  - **Identificador Único**: `E4`
  - **Funcionalidad Asociada**: [Funcionalidad 7](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-7-agregar-un-miembro-a-la-p%C3%A1gina)
  - **Descripción**: El usuario ingresa a la sección de miembros, intenta agregar un miembro con un correo inválido, recibe una advertencia, corrige el correo, y verifica que el miembro se haya agregado correctamente.

### Escenarios para "Configurar el idioma de las publicaciones"

- **E5**: *Como usuario, cambio el idioma del sitio con un código de idioma válido.*
  - **Identificador Único**: `E5`
  - **Funcionalidad Asociada**: [Funcionalidad 8](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-8-configurar-el-idioma-de-las-publicaciones)
  - **Descripción**: El usuario accede a la configuración del sitio, navega a las opciones de idioma, ingresa un código de idioma válido y verifica que el cambio se aplique sin errores.

- **E6**: *Como usuario, intento cambiar el idioma del sitio con un código de idioma inválido.*
  - **Identificador Único**: `E6`
  - **Funcionalidad Asociada**: [Funcionalidad 8](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-8-configurar-el-idioma-de-las-publicaciones)
  - **Descripción**: El usuario intenta cambiar el idioma del sitio con un código no válido y recibe un mensaje de error indicando que el cambio no fue exitoso debido al código inválido.

### Escenarios para "Eliminar un miembro de la página"

- **E7**: *Borrado exitoso*
  - **Identificador Único**: `E007-delete-member`
  - **Funcionalidad Asociada**: [Funcionalidad 3](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-3-eliminar-un-miembro-de-la-p%C3%A1gina)
  - **Descripción**: Como usuario administrador, cuando elimino un usuario suscriptor existente de mi servicio Ghost, este se elimina correctamente del listado de miembros.

### Escenarios para "Modificar el correo electrónico de un suscriptor"

- **E8**: *Cambiar el correo de un miembro por un correo válido*
  - **Identificador Único**: `E008-correo-valido`
  - **Funcionalidad Asociada**: [Funcionalidad 5](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-5-modificar-el-correo-electr%C3%B3nico-de-un-usuario-suscriptor)
  - **Descripción**: Como usuario administrador, cuando edito el correo electrónico de un suscriptor por un correo válido, este se guarda y actualiza exitosamente.

- **E9**: *Cambiar el correo de un miembro por un correo inválido*
  - **Identificador Único**: `E009-correo-invalido`
  - **Funcionalidad Asociada**: [Funcionalidad 5](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-5-modificar-el-correo-electr%C3%B3nico-de-un-usuario-suscriptor)
  - **Descripción**: Como usuario administrador, cuando edito el correo electrónico de un suscriptor por un correo inválido, este arroja un mensaje de error "Invalid Email." y no se guarda ni actualiza.

- **E10**: *Cambiar el correo de un miembro por un correo repetido*
  - **Identificador Único**: `E010-correo-repetido`
  - **Funcionalidad Asociada**: [Funcionalidad 5](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Listado-de-Funcionalidades#funcionalidad-5-modificar-el-correo-electr%C3%B3nico-de-un-usuario-suscriptor)
  - **Descripción**: Como usuario administrador, cuando edito el correo electrónico de un suscriptor por un correo ya existente en el listado de suscriptores, este arroja un mensaje de error "Member already exists." y no se guarda ni actualiza.