# PRD-001: NutraShot — Registro dietario asistido por fotografía

## Contexto y Problema
Cuando queremos llevar un registro diario de lo que comemos y las calorías ingeridas en cada comida, el hacerlo nosotros manualmente anotando las comidas y cantidades y calculando a partir de eso las calorías se torna tedioso rápidamente, lo que hace que muchas veces abandonemos el registro y no podamos hacer un buen seguimiento dietario, indispensable para controlar nuestro peso o tratar problemas de salud. Para solucionar esta situación es necesaria una aplicación web que nos permita cargar fácil y rápidamente lo que comemos a partir de una foto del plato, y se encargue de identificar, describir y contabilizar los alimentos, permitiendo guardar un registro diario de lo que consumimos y las calorias asociadas, de manera de poder identificar si estamos cumpliendo nuestras metas dietarias.

### Sujetos involucrados
**Usuarios**: Cada usuario es una persona que quiere utilizar la aplicación para monitorear su ingesta calórica diaria. Su necesidad principal es registrar la información nutricional de sus comidas de manera fácil y rápida, utilizando la cámara de su teléfono celular para fotografiar su plato antes de empezar a comer.

## Objetivos
Que la aplicación lleve un registro claro y ordenado de los alimentos consumidos a lo largo del tiempo, permitiendo a los usuarios ingresar esta información de manera rápida y sencilla utilizando la cámara del celular para sacar una foto del plato antes de empezar a comer. A partir de la foto la aplicación se encarga de identificar los alimentos y calcular las porciones y calorías que se van a consumir, permite al usuario revisar y editar esta información y al confirmar guarda un registro con todos estos datos en una base de datos persistente, que el usuario luego puede consultar para visualizar la información. La acción de ingresar un nuevo consumo a partir de la foto debe ser algo rápido para el usuario, no debería llevar más de 10 segundos de interacción. El usuario debería poder ver de manera fácil y clara su consumo de calorías diario y un breve historial de los consumos cargados a lo largo del tiempo.

## Requerimientos Funcionales
- RF-01: El usuario debe autenticarse en la aplicación antes de poder usarla.
- RF-02: Antes de autenticarse, el usuario sólo debe poder ver la pantalla de inicio de sesión con el nombre, el logo de la aplicación y la opcion de "Obtener código de acceso" para iniciar sesión.
- RF-03: El usuario debe poder iniciar sesion únicamente con un código de acceso recibido via mail al ingresar a la opción "Obtener código de acceso".
- RF-04: Luego de autenticarse, el sistema debe mostrarle al usuario un tablero principal donde vea un saludo de bienvenida, una sección con información de las calorías consumidas en el día actual, y una sección de acciones con las siguientes opciones: [Nuevo, Historial, Cerrar Sesión].
- RF-05: La opcion "Nuevo" debe permitirle al usuario agregar un nuevo consumo a su registro dietario a partir de una foto tomada en el momento; el consumo queda registrado en su bitácora de consumos diarios.
- RF-06: La opcion "Nuevo" debe permitirle al usuario agregar un nuevo consumo a su registro dietario a partir de una imagen preexistente en la galería; el consumo queda registrado en su bitácora de consumos diarios.
- RF-07: Al momento de registrar un nuevo consumo, el sistema debe analizar la imagen provista por el usuario para obtener la descripción de los alimentos en la imágen, la porción estimada, y la información nutricional y calórica del consumo.
- RF-08: La opcion "Historial" debe permitirle al usuario visualizar una pantalla con un resumen de los consumos cargados a lo largo del tiempo mostrando fecha, hora y cantidad de calorías.
- RF-09: La opcion "Historial" debe presentar la información separada de manera jerarquica por semanas, meses y años.
- RF-10: La opcion "Cerrar Sesión" debe cerrar la sesión actual previo confirmación del usuario.
- RF-11: Al momento de analizar la imágen de un consumo, el sistema deberá consultar internamente un modelo de visión a través de la API de Google AI Studio, enviando la imágen y un prompt pidiendo los datos necesarios a obtener de la imágen, de manera transparente para el usuario, que sólo verá un indicador gráfico de que el sistema está procesando la imagen.
- RF-12: El sistema deberá indicar con un mensaje de error cuando no se pueda procesar la imagen, permitiendo al usuario hacer una carga manual de la descripción y cantidad de calorías del consumo.
- RF-13: Luego de analizar la imágen de un consumo, el sistema debe mostrar en pantalla el desglose del plato estimado, listando los ingredientes, las porciones aproximadas y las calorías individuales e información nutricional.
- RF-14: Luego de mostrar la información obtenida a partir de una imágen, el sistema debe permitirle al usuario editar estos datos antes de guardarlos en el registro de consumo.
- RF-15: El sistema debe actualizar el gráfico del tablero principal en tiempo real luego de guardar un nuevo registro de consumo.
- RF-16: Al desglosar los alimentos detectados en una imagen, el sistema debe listar los ingredientes principales individualmente sin agruparlos en un solo bloque de texto.
- RF-17: Al desglosar los alimentos detectados en una imagen, el sistema debe recordar al usuario que la información puede ser inexacta.
- RF-18: Al desglosar los alimentos detectados en una imagen, el sistema debe advertir al usuario cuando no se pueda identificar el alimento o la porción, fallando el cálculo de calorías.
- RF-19: Al desglosar los alimentos detectados en una imagen, el usuario debe ingresar obligatoriamente una descripción y cantidad de calorías cuando el sistema no pueda identificar los alimentos en la imagen.

## Requerimientos No Funcionales
- RNF-01: La operación de cargar un nuevo registro de consumo debe poder concretarse en < 10 s (p95).
- RNF-02: La precisión de clasificación debe ser > 80% sobre la imagen analizada del consumo.
- RNF-03: La interfaz gráfica debe ser 100% responsiva y optimizada para dispositivos móviles (iOS y Android) bajo resoluciones estándar de pantalla.
- RNF-04: la sesión expira tras 8 horas de inactividad.

## Criterios de Aceptación
- AC-01 (RF-01): Dado un usuario sin una sesión vigente en el sistema, cuando el usuario intenta usar la aplicación, entonces el sistema lo redirige a la pantalla de inicio de sesión.
- AC-02 (RF-02): Dado un usuario que ingresa a la pantalla de inicio de sesión, cuando el usuario no se encuentra autenticado, entonces el sistema sólamente muestra el nombre y el logo de la aplicación, y la opción "Obtener código de acceso".
- AC-03 (RF-03): Dado un usuario sin una sesión vigente en el sistema, cuando el usuario ingresa a la opción "Obtener código de acceso" de la pantalla de inicio de sesión, entonces el sistema le pide ingresar su dirección de email y luego le envía un email con un código de acceso de un único uso y un link para poder ingresar directamente a la aplicación utilizando ese código de acceso, que sólo es valido para un inicio de sesión y luego expira.
- AC-04 (RF-04): Dado un usuario que está intentando iniciar sesión en la aplicación, cuando el usuario inicia sesión exitosamente, entonces el sistema lo redirige a la pantalla del tablero principal donde ve un saludo de bienvenida, una sección con información de las calorías consumidas en el día actual, y una sección de acciones con las siguientes opciones: [Nuevo, Historial, Cerrar Sesión].
- AC-05 (RF-05): Dado un usuario que está registrando un nuevo consumo, cuando el usuario elige la opcion "Nuevo" entonces el sistema le permite al usuario agregar un nuevo consumo a su registro dietario a partir de una foto tomada en el momento con el dispositivo actual, y el consumo queda registrado en su bitácora de consumos diarios.
- AC-06 (RF-06): Dado un usuario que está registrando un nuevo consumo, cuando el usuario elige la opcion "Nuevo" entonces el sistema le permite al usuario agregar un nuevo consumo a su registro dietario a partir de una imagen preexistente en la galería del dispositivo actual, y el consumo queda registrado en su bitácora de consumos diarios.
- AC-07 (RF-07): Dado un usuario que está registrando un nuevo consumo, cuando el usuario provee al sistema una imágen, entonces el sistema analiza la imagen provista, obtiene la descripción de los alimentos en la imágen, la porción estimada, y la información nutricional y calórica del consumo y la muestra por pantalla.
- AC-08 (RF-08): Dado un usuario que quiere ver su registro de consumos, cuando el usuario ingresa a la opción "Historial", entonces el sistema muestra una pantalla con todos los consumos cargados a lo largo del tiempo mostrando fecha, hora y cantidad de calorías.
- AC-09 (RF-09): Dado un usuario que ha ingresado en la opcion "Historial", cuando el usuario scrollea en el listado de consumos puede ver el registro de consumos ordenados por fecha y hora descendientemente, y separados de manera jerárquica por semanas, meses y años.
- AC-10 (RF-10): Dado un usuario que está visualizando la pantalla principal, cuando el usuario selecciona la opción de "Cerrar sesión", entonces el sistema le pide confirmación y si el usuario confirma entonces se finaliza la sesión activa del usuario y lo redirige a la pantalla de inicio de sesión.
- AC-11 (RF-11): Dado un usuario que está creando un nuevo registro de consumo a partir de una imágen, cuando el usuario selecciona la imágen y acepta, entonces el sistema le muestra un indicador gráfico de que se está procesando la imagen y cuando finaliza el procesamiento interno muestra la información analizada a partir de la imagen.
- AC-12 (RF-12): Dado un usuario que está creando un nuevo registro de consumo a partir de una imágen, cuando el sistema tarda demasiado o falla al procesar la imagen, entonces el sistema muestra un mensaje de error amigable al usuario y le permite hacer una carga manual de la descripción y cantidad de calorías del consumo.
- AC-13 (RF-13): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema termina de procesar la imagen, entonces el sistema muestra en pantalla el desglose del plato estimado, listando los ingredientes, las porciones aproximadas y las calorías individuales e información nutricional.
- AC-14 (RF-14): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema ha procesado la imagen y está mostrando la información de ingredientes, porciones, calorias y nutrientes, entonces el sistema permite al usuario editar estos datos antes de guardarlos en el registro de consumo e impactar los datos.
- AC-15 (RF-15): Dado un usuario que está creando un nuevo registro de consumo, cuando el usuario confirma y guarda el nuevo registro de consumo, entonces el sistema lo redirige a la pantalla del tablero principal y actualiza el gráfico inmediatamente mostrando la información actualizada del consumo diario de calorías.
- AC-16 (RF-16): Dado un plato con una pechuga de pollo y arroz, cuando el usuario toma la fotografía y presiona enviar, entonces el sistema muestra el desglose en formato de lista identificando individualmente los ingredientes principales detectados sin agruparlos en un solo bloque de texto.
- AC-17 (RF-17): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema ha procesado la imagen y está mostrando la información de ingredientes, porciones, calorias y nutrientes, entonces el sistema agrega una línea de texto debajo recordando al usuario que la información obtenida puede ser inexacta.
- AC-18 (RF-18): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema no ha podido identificar de manera confiable los alimentos o porciones en la imagen, entonces el sistema advierte al usuario que no hay podido identificar correctamente los alimentos y no hace el cálculo de calorías.
- AC-19 (RF-19): Dado un usuario que está creando un nuevo registro de consumo a partir de una imagen, cuando el sistema no ha podido identificar de manera confiable los alimentos o porciones en la imagen, entonces el sistema obliga al usuario a ingresar manualmente la descripción y la cantidad de calorías del consumo.

## Fuera de Alcance
- Metas de consumo diario / semanal de calorías.
- Registro y Login de usuario por contraseña.
- Historiales de métricas semanales o mensuales en formato de gráficas avanzadas.
- Planes de suscripción, pasarelas de pago o perfiles multiusuario.
- RBAC configurable / más de un rol de usuario
- Multi-tenant

## Riesgos y Dependencias
- **Riesgo:** El sistema puede fallar al identificar un ingrediente poco común o mal iluminado → *Mitigación:* Se agregará un aviso estético e informativo al pie del desglose indicando que los valores son estimaciones aproximadas.
- **Riesgo:** El analisis de la imagen puede demorar más tiempo del esperado por problemas de red o imposibilidad de consultar internamente la API del modelo de visión → *Mitigación:* Se mostrará un mensaje de error temporal indicando que no se puede contactar con el servidor y se le permitirá al usuario realizar una carga manual del consumo especificando la descripción de los alimentos y la cantidad de calorías.
- **Dependencia:** Conexión obligatoria a internet y particularmente a la API del modelo de visión (a través de Google AI Studio).
- **Dependencia:** Node.js para el backend.
- **Dependencia:** React para el frontend.
- **Dependencia:** PostgreSQL para la base de datos que persistirá la información (usuarios, consumos).


