# PRD-001: NutraShot — Registro dietario asistido por fotografía

## Contexto y Problema
Cuando queremos llevar un registro diario de lo que comemos y las calorías ingeridas en cada comida, el hacerlo nosotros manualmente anotando las comidas y cantidades y calculando a partir de eso las calorías se torna tedioso rápidamente, lo que hace que muchas veces abandonemos el registro y no podamos hacer un buen seguimiento dietario, indispensable para controlar nuestro peso o tratar problemas de salud. Para solucionar esta situación es necesaria una aplicación web que nos permita cargar fácil y rápidamente lo que comemos a partir de una foto del plato, y se encargue de identificar, describir y contabilizar los alimentos, permitiendo guardar un registro diario de lo que consumimos y las calorias asociadas, de manera de poder identificar si estamos cumpliendo nuestras metas dietarias.

### Sujetos involucrados
**Usuarios**: Cada usuario es una persona que quiere utilizar la aplicación para monitorear su ingesta calórica diaria. Su necesidad principal es registrar la información nutricional de sus comidas de manera fácil y rápida, utilizando la cámara de su teléfono celular para fotografiar su plato antes de empezar a comer.

## Objetivos
Que la aplicación lleve un registro claro y ordenado de los alimentos consumidos a lo largo del dia y la semana, permitiendo a los usuarios ingresar esta información de manera rápida y sencilla utilizando la cámara del celular para sacar una foto del plato antes de empezar a comer. A partir de la foto la aplicación se encarga de identificar los alimentos y calcular las porciones y calorías que se van a consumir, y guarda un registro con todos estos datos en una base de datos persistente, que el usuario luego puede consultar para visualizar la información y generar reportes. La acción de ingresar un nuevo consumo a partir de la foto debe ser algo rápido para el usuario, no debería llevar más de 5 segundos de interacción. El usuario debería poder ver de manera fácil y clara su consumo de calorías diario y semanal, y poder fijar metas de calorías consumidas en estos periodos para que la aplicación valide si las ha cumplido o no.

## Requerimientos Funcionales
- RF-01: El usuario debe autenticarse en la aplicación antes de poder usarla.
- RF-02: Antes de autenticarse, el usuario sólo debe poder ver la pantalla de inicio de sesión con el nombre, el logo de la aplicación y las opciones [Iniciar Sesión, Obtener código de acceso, Recuperar Contraseña, Registrarse].
- RF-03: El usuario debe poder registrar una nueva cuenta a partir de una dirección de email y un nombre de usuario.
- RF-04: El sistema debe validar que al momento de registrar una nueva cuenta, el nombre de usuario provisto por el usuario no esté ya asociado a otra cuenta.
- RF-05: El sistema debe validar que al momento de registrar una nueva cuenta, el nombre de usuario provisto por el usuario sólo contenga letras, números, o el caracter "_".
- RF-06: El sistema debe validar que al momento de registrar una nueva cuenta, el email provisto por el usuario no esté ya asociado a otra cuenta.
- RF-07: El sistema debe validar el email provisto por el usuario al momento de registrar una nueva cuenta enviando un link de validación al email.
- RF-08: El sistema no debe permitir iniciar sesión con un email que todavía no fue validado.
- RF-09: El sistema debe permitir iniciar sesión con un email que ya fue validado con el link correspondiente.
- RF-10: El usuario debe poder cerrar la sesion (hacer "logout" del sistema)
- RF-11: El usuario debe poder recuperar el acceso a su cuenta si ha olvidado la contraseña de ingreso.
- RF-12: El usuario debe poder iniciar sesion con un codigo de acceso recibido via mail, sin necesidad de utilizar su contraseña.
- RF-13: Luego de autenticarse, el sistema debe mostrarle al usuario un tablero principal donde vea una sección con información de las calorías consumidas en el día y en la semana actual, una barra de menú con la foto e información del usuario, y una sección de acciones con las siguientes opciones: [Nuevo, Consultar, Opciones].
- RF-14: La opcion "Nuevo" debe permitirle al usuario agregar un nuevo consumo a su registro dietario a partir de una foto tomada en el momento; el consumo queda registrado en su bitácora de consumos diarios.
- RF-15: La opcion "Nuevo" debe permitirle al usuario agregar un nuevo consumo a su registro dietario a partir de una imagen preexistente en la galería; el consumo queda registrado en su bitácora de consumos diarios.
- RF-16: Al momento de registrar un nuevo consumo, el sistema debe analizar la imagen provista por el usuario para obtener la descripción de los alimentos en la imágen, la porción estimada, y la información nutricional y calórica del consumo.
- RF-17: La opcion "Consultar" debe permitirle al usuario visualizar una pantalla con todos los consumos cargados para una semana dada, iniciando en la semana actual.
- RF-18: La opcion "Consultar" debe permitirle moverse entre la semana actual y semanas anteriores donde se haya cargado al menos un registro de consumo.
- RF-19: La opcion "Consultar" debe presentar la información de la semana separada día por día, mostrando la fecha y hora del registro de consumo, la imágen ingresada por el usuario, la descripción de los alimentos en la imágen y la información nutricional y calórica del consumo.
- RF-20: El sistema debe permitirle al usuario editar todos los datos de cada registro de consumo listado en la opcion "Consultar".
- RF-21: Al editar la imagen de un registro de consumo existente, el sistema debe volver a analizar la imagen y generar la descripción y los datos calóricos y nutricionales asociados.
- RF-22: La opcion "Opciones" debe permitirle al usuario cambiar su contraseña.
- RF-23: La opcion "Opciones" debe permitirle al usuario establecer una foto de perfil.
- RF-24: La opcion "Opciones" debe permitirle al usuario establecer y/o modificar su meta de consumo diario y semanal de calorías.
- RF-25: La opcion "Opciones" debe permitirle al usuario cerrar su sesión.
- RF-26: Al momento de analizar la imágen de un consumo, el sistema deberá consultar internamente la página web de Google, enviando la imágen y un prompt pidiendo los datos necesarios a obtener de la imágen, de manera transparente para el usuario, que sólo verá un indicador gráfico de que el sistema está procesando la imagen.
- RF-27: Las consultas internas que realiza el sistema a Google para analizar la imagen deberán ser realizadas de manera tal de simular el uso del buscador por un ser humano, para evitar que Google bloquee las consultas por considerarlas un uso automatizado de su web.
- RF-28: Luego de analizar la imágen de un consumo, el sistema debe mostrar en pantalla el desglose del plato estimado, listando los ingredientes, las porciones aproximadas y las calorías individuales e información nutricional.
- RF-29: Luego de mostrar la información obtenida a partir de una imágen, el sistema debe permitirle al usuario editar estos datos antes de guardarlos en el registro de consumo.
- RF-30: El sistema debe actualizar el gráfico del tablero principal en tiempo real luego de guardar un nuevo registro de consumo.
- RF-31: El sistema debe marcar visiblemente en el tablero principal cuando los consumos del día superan la meta calórica diaria establecida.
- RF-32: El sistema debe marcar visiblemente en el tablero principal cuando los consumos de la semana superan la meta calórica semanal establecida.
- RF-33: Al desglosar los alimentos detectados en una imagen, el sistema debe listar los ingredientes principales individualmente sin agruparlos en un solo bloque de texto.

## Requerimientos No Funcionales
- RNF-01: La operación de cargar un nuevo registro de consumo debe poder concretarse en < 5 s (p95).
- RNF-02: La precisión de clasificación debe ser > 80% sobre la imagen analizada del consumo.
- RNF-03: En la descripción del consumo y su información nutricional, no se debe "alucinar" o "inventar" ingredientes que no sean claramente visibles en la imágen, ante la duda no mencionarlos, 0 ingredientes inventados.
- RNF-06: La interfaz gráfica debe ser 100% responsiva y optimizada para dispositivos móviles (iOS y Android) bajo resoluciones estándar de pantalla.
- RNF-07: Las contraseñas deben almacenarse con hash seguro (bcrypt/argon2), nunca en texto plano; la sesión expira tras 8 horas de inactividad.

## Criterios de Aceptación
- AC-01 (RF-01): Dado un usuario sin una sesión vigente en el sistema, cuando el usuario intenta usar la aplicación, entonces el sistema lo redirige a la pantalla de inicio de sesión.
- AC-02 (RF-02): Dado un usuario que ingresa a la pantalla de inicio de sesión, cuando el usuario no se encuentra autenticado, entonces el sistema sólamente muestra el nombre y el logo de la aplicación, y las opciones [Iniciar Sesión, Recuperar Contraseña, Registrarse].
- AC-03 (RF-03): Dado un usuario que ingresa a la opción de "Registrarse", cuando el usuario intenta crear una nueva cuenta en la aplicación, entonces el sistema sólo le pide ingresar una dirección de email y un nombre de usuario.
- AC-04 (RF-04): Dado un usuario que está intentando crear una nueva cuenta, cuando el usuario ingresa un nombre de usuario que ya está asociado a otra cuenta de la aplicación, entonces el sistema presenta el mensaje de error "El nombre de usuario ingresado ya se encuentra en uso", y no permite la creación de la cuenta.
- AC-05 (RF-05): Dado un usuario que está intentando crear una nueva cuenta, cuando el usuario ingresa un nombre de usuario que contiene algún caracter que no es ni letra, ni número, ni el caracter "_", entonces el sistema presenta el mensaje de error "El nombre de usuario ingresado sólo puede contener letras, números o _", y no permite la creación de la cuenta.
- AC-06 (RF-06): Dado un usuario que está intentando crear una nueva cuenta, cuando el usuario ingresa una dirección de email que ya está asociada a otra cuenta de la aplicación, entonces el sistema presenta el mensaje de error "La dirección de email ingresada ya se encuentra asociada a otra cuenta", y no permite la creación de la cuenta.
- AC-07 (RF-07): Dado un usuario que está intentando crear una nueva cuenta, cuando el usuario ingresa un nombre de usuario y una dirección de email validos, entonces el sistema envía a la dirección de email provista por el usuario un correo electrónico con asunto "Bienvenido! Debe validar su email" y cuyo contenido es un mensaje de bienvenida pidiendo al usuario ingresar a un link de validación de su email generado por el sistema para poder iniciar sesión.
- AC-08 (RF-08): Dado un usuario que recibió el email de validar su dirección pero aún no ingresó al link recibido, cuando el usuario quiere iniciar sesión con esa dirección de email, entonces el sistema presenta el mensaje de error "Debe validar su email antes de poder iniciar sesión", y no permite iniciar la sesión.
- AC-09 (RF-09): Dado un usuario que recibió el email de validar su dirección y ya ingresó al link recibido, cuando el usuario quiere iniciar sesión con esa dirección de email, entonces el sistema permite iniciar la sesión. 
- AC-10 (RF-10): Dado un usuario con una sesión vigente en la aplicación, cuando elige la opción "Cerrar sesión", entonces el sistema finaliza la sesión activa del usuario y lo redirige a la pantalla de inicio de sesión.
- AC-11 (RF-11): Dado un usuario sin una sesión vigente en el sistema, cuando el usuario ingresa a la opción "Recuperar Contraseña" de la pantalla de inicio de sesión, entonces el sistema le pide ingresar su dirección de email y luego le envía un email con un link para resetear su contraseña.
- AC-12 (RF-12): Dado un usuario sin una sesión vigente en el sistema, cuando el usuario ingresa a la opción "Obtener código de acceso" de la pantalla de inicio de sesión, entonces el sistema le pide ingresar su dirección de email y luego le envía un email con un código de acceso de un único uso y un link para poder ingresar directamente a la aplicación utilizando ese código de acceso, que sólo es valido para un inicio de sesión y luego expira.
- AC-13 (RF-13): Dado un usuario que está intentando iniciar sesión en la aplicación, cuando el usuario inicia sesión exitosamente, entonces el sistema lo redirige a la pantalla del tablero principal donde ve una sección con información de las calorías consumidas en el día y en la semana actual, una barra de menú con la foto e información del usuario, y una sección de acciones con las siguientes opciones: [Nuevo, Consultar, Opciones].
- AC-14 (RF-14): Dado un usuario que está registrando un nuevo consumo, cuando el usuario elige la opcion "Nuevo" entonces el sistema le permite al usuario agregar un nuevo consumo a su registro dietario a partir de una foto tomada en el momento con el dispositivo actual, y el consumo queda registrado en su bitácora de consumos diarios.
- AC-15 (RF-15): Dado un usuario que está registrando un nuevo consumo, cuando el usuario elige la opcion "Nuevo" entonces el sistema le permite al usuario agregar un nuevo consumo a su registro dietario a partir de una imagen preexistente en la galería del dispositivo actual, y el consumo queda registrado en su bitácora de consumos diarios.
- AC-16 (RF-16): Dado un usuario que está registrando un nuevo consumo, cuando el usuario provee al sistema una imágen, entonces el sistema analiza la imagen provista, obtiene la descripción de los alimentos en la imágen, la porción estimada, y la información nutricional y calórica del consumo y la muestra por pantalla.
- AC-17 (RF-17): Dado un usuario que quiere ver su registro de consumos, cuando el usuario ingresa a la opción "Consultar", entonces el sistema muestra una pantalla con todos los consumos cargados para la semana actual.
- AC-18 (RF-18): Dado un usuario que ha ingresado en la opcion "Consultar", cuando el usuario intenta cambiar la semana que se está mostrando actualmente, entonces el sistema le permite moverse entre la semana actual y semanas anteriores donde se haya cargado al menos un registro de consumo, y al cambiar la semana seleccionada muestra los datos de consumos de esa semana.
- AC-19 (RF-19): Dado un usuario que ha ingresado en la opción "Consultar", cuando se está visualizando los datos de una semana, entonces el sistema presenta la información de esa semana separada día por día, mostrando la fecha y hora de cada registro de consumo, la imágen ingresada por el usuario, la descripción de los alimentos en la imágen y la información nutricional y calórica del consumo.
- AC-20 (RF-20): Dado un usuario que ha ingresado en la opción "Consultar" y está visualizando los consumos, cuando el usuario elige la opción "Editar" de un consumo, entonces el sistema le permite al usuario editar todos los datos de ese registro de consumo, con una confirmación antes de guardar los cambios.
- AC-21 (RF-21): Dado un usuario que ha ingresado en la opción "Consultar" y está editando un consumo, cuando el usuario cambia la imagen de un registro de consumo existente, entonces el sistema vuelve a analizar la imagen y generar la descripción y los datos calóricos y nutricionales asociados, y pide al usuario una confirmación antes de guardar los cambios.
- AC-22 (RF-22): Dado un usuario que ha desplegado el menú de "Opciones", cuando el usuario selecciona la opción de "Cambio de contraseña", entonces el sistema valida la contraseña actual y le pide al usuario ingresar una nueva contraseña 2 veces, valida que ambos ingresos coincidan e impacta esta modificación.
- AC-23 (RF-23): Dado un usuario que ha desplegado el menú de "Opciones", cuando el usuario selecciona la opción de "Nueva foto de perfil", entonces el sistema le permite al usuario ingresar una nueva foto de perfil e impacta los cambios.
- AC-24 (RF-24): Dado un usuario que ha desplegado el menú de "Opciones", cuando el usuario selecciona la opción de "Metas de consumo", entonces el sistema le permite al usuario establecer y/o modificar su meta de consumo diario y semanal de calorías, e impacta los cambios.
- AC-25 (RF-25): Dado un usuario que ha desplegado el menú de "Opciones", cuando el usuario selecciona la opción de "Cerrar sesión", entonces el sistema finaliza la sesión activa del usuario y lo redirige a la pantalla de inicio de sesión.
- AC-26 (RF-26): Dado un usuario que está creando un nuevo registro de consumo a partir de una imágen, cuando el usuario selecciona la imágen y acepta, entonces el sistema le muestra un indicador gráfico de que se está procesando la imagen y cuando finaliza el procesamiento interno muestra la información analizada a partir de la imagen.
- AC-27 (RF-27): Dado un usuario que ha creado varios registros de consumo sucesivamente a partir de imágenes, cuando el usuario vuelve a crear un nuevo consumo a partir de una imagen, entonces el sistema no falla porque Google bloquee la consulta, y resuelve exitosamente la carga del nuevo consumo.
- AC-28 (RF-28): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema termina de procesar la imagen, entonces el sistema muestra en pantalla el desglose del plato estimado, listando los ingredientes, las porciones aproximadas y las calorías individuales e información nutricional.
- AC-29 (RF-29): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema ha procesado la imagen y está mostrando la información de ingredientes, porciones, calorias y nutrientes, entonces el sistema permite al usuario editar estos datos antes de guardarlos en el registro de consumo e impactar los datos.
- AC-30 (RF-30): Dado un usuario que está creando un nuevo registro de consumo, cuando el usuario confirma y guarda el nuevo registro de consumo, entonces el sistema lo redirige a la pantalla del tablero principal y actualiza el gráfico inmediatamente mostrando la información actualizada del consumo diario y semanal de calorías.
- AC-31 (RF-31): Dado un usuario que está viendo la pantalla del tablero principal, cuando los consumos del día superan en 300 calorías la meta calórica diaria establecida de 2000 calorías, entonces el sistema muestra en rojo el texto "2300 / 2000 cal".
- AC-32 (RF-32): Dado un usuario que está viendo la pantalla del tablero principal, cuando los consumos de la semana superan en 700 calorías la meta calórica semanal establecida de 15000 calorías, entonces el sistema muestra en rojo el texto "15700 / 15000 cal".
- AC-33 (RF-33): Dado un plato con una pechuga de pollo y arroz, cuando el usuario toma la fotografía y presiona enviar, entonces el sistema muestra el desglose en formato de lista identificando individualmente los ingredientes principales detectados sin agruparlos en un solo bloque de texto.

## Fuera de Alcance
- Registro manual de ingredientes / calorías sin ingresar una imagen.
- Historiales de métricas semanales o mensuales en formato de gráficas avanzadas.
- Planes de suscripción, pasarelas de pago o perfiles multiusuario.
- RBAC configurable / más de un rol de usuario
- Multi-tenant
## Riesgos y Dependencias
- **Riesgo:** El sistema puede fallar al identificar un ingrediente poco común o mal iluminado → *Mitigación:* Se agregará un aviso estético e informativo al pie del desglose indicando que los valores son estimaciones aproximadas.
- **Riesgo:** El analisis de la imagen puede demorar más tiempo del esperado por problemas de red o imposibilidad de consultar internamente a Google → *Mitigación:* Se mostrará un mensaje de error temporal indicando que no se puede contactar con el servidor y se debe volver a intentar la carga de la imagen.
- **Dependencia:** Conexión obligatoria a internet y particularmente al sitio web de Google.com.



