# Sistema de Control de Acceso para un Edificio

## Introducción

### Este documento contiene las historias de usuario y los criterios de aceptación para el desarrollo del sistema de control de acceso para un edificio.

# Historias de Usuario:

## HU1: Registro de Usuarios.

### Como administrador del sistema,
### Quiero poder registrar nuevos usuarios,
### Para que puedan acceder a las áreas autorizadas.

## Criterios de aceptación:

### El administrador tendrá el poder de registrar nuevos usuarios en el sistema, ingresando su nombre, correo electrónico, rol y credenciales de acceso.

### Para asegurar la integridad de los datos, el sistema verificará que el correo electrónico proporcionado no haya sido registrado antes.

### Una vez completado el proceso de registro, se enviará un correo de confirmación al usuario para verificar su cuenta y legitimar su acceso.

## HU2: Asignación de Credenciales

### Como administrador,
### Quiero asignar credenciales (tarjetas, códigos PIN o móviles) a los usuarios,
### Para que puedan acceder a las puertas autorizadas.

## Criterios de aceptación:

### El administrador podrá vincular una credencial a un usuario dentro del sistema, garantizando que cada usuario tenga un acceso único.

### Antes de completar la vinculación, el sistema verificará que la credencial no haya sido asignada antes a otro usuario, evitando copias y/o suplantaciones.

### Una vez realizada la vinculación, el usuario recibirá una notificación con el entrenamiento necesario para el uso adecuado de su credencial.

## HU3: Gestión de Puertas

### Como administrador,
### Quiero poder agregar y configurar puertas en el sistema,
### Para controlar el acceso a diferentes áreas.

## Criterios de aceptación:

### El administrador tendrá la facultad registrar nuevas puertas en el sistema, designándoles un nombre y una ubicación para facilitar su identificación.

### El sistema permitirá configurar distintos tipos de lectores de acceso para cada puerta, incluyendo tarjetas, códigos PIN o dispositivos móviles.

### Para mejorar la visualización y gestión, se mostrará un mapa con la ubicación de todas las puertas registradas.

## HU4: Asignación de Permisos

### Como administrador,
### Quiero asignar permisos de acceso a los usuarios,
### Para que solo puedan entrar a las áreas autorizadas.

## Criterios de aceptación:

### El administrador podrá seleccionar un usuario y asignarle acceso a puertas puntuales, garantizando un control exacto sobre quién puede ingresar a cada puerta.

### El sistema permitirá configurar horarios de acceso, como restricciones de ingreso en determinados días y horarios, por ejemplo, desde las 9 a.m. hasta las 6:00 p.m.

### Cualquier cambio en los permisos o configuraciones se aplicará en tiempo real, asegurando una gestión eficaz del control de acceso.

## HU5: Registro de Accesos

### Como administrador,
### Quiero ver un registro de todos los accesos,
### Para monitorear la actividad en el edificio.

## Criterios de aceptación:

### El sistema registrará cada acceso realizado, guardando información sobre el usuario, la puerta utilizada, la fecha y la hora del acceso.

### Para facilitar la gestión y el análisis de los accesos, el administrador podrá filtrar los registros por criterios, como usuario, puerta o por fechas.

### El sistema debe ofrecer la opción de descargar estos registros en formatos PDF, permitiendo su almacenamiento, revisión y uso en reportes externos.

## HU6: Acceso con Tarjeta RFID

### Como usuario,
### Quiero acceder a las puertas con mi tarjeta RFID,
### Para entrar de manera rápida y segura.

## Criterios de aceptación:

### El sistema validará cada tarjeta RFID presentada, permitiendo el acceso si la tarjeta está autorizada.

### En caso de que la tarjeta no esté registrada o se encuentre bloqueada, se generará una alerta para notificar la situación.

### Cada intento de acceso, ya sea exitoso o denegado, será registrado en el sistema, almacenando información importante para su consulta.

## HU7: Acceso con Código PIN

### Como usuario,
### Quiero acceder a las puertas con un código PIN,
### Para no depender de una tarjeta física.

## Criterios de aceptación:

### El sistema verificará cada código PIN digitado, garantizando el acceso solo si es correcto.

### Para garantizar la seguridad del edificio, después de tres intentos fallidos, el acceso será bloqueado.

### Cada intento de acceso, exitoso o fallido, será registrado en el sistema, asegurando un registro de toda actividad.

## HU8: Acceso con Credencial Móvil

### Como usuario,
### Quiero acceder a las puertas con mi teléfono móvil,
### Para no necesitar una tarjeta o código PIN.

## Criterios de aceptación:

### El sistema debe permitir vincular una credencial móvil a cada usuario, facilitando el acceso mediante dispositivos móviles.

### Para ingresar, el usuario podrá desbloquear la puerta acercando su teléfono al lector habilitado.

### Cada intento de acceso será registrado en el sistema, para tener un control detallado de las entradas y salidas.

## HU9: Bloqueo de Puertas

### Como administrador,
### Quiero poder bloquear una puerta de manera remota,
### Para restringir el acceso en caso de emergencia.

## Criterios de aceptación:

### El administrador tendrá el poder de bloquear una puerta de forma remota desde la plataforma, restringiendo el acceso de manera inmediata.

### Cuando una puerta esté bloqueada, el sistema mostrará una notificación para informar su estado.

### Si un usuario intenta acceder a una puerta bloqueada, recibirá una alerta indicando que el acceso no está permitido.

## HU10: Desbloqueo de Puertas

### Como administrador,
### Quiero poder desbloquear una puerta de manera remota,
### Para permitir el acceso cuando sea necesario.

## Criterios de aceptación:

### El administrador podrá desbloquear una puerta de forma remota desde la plataforma, permitiendo restablecer el acceso en cualquier momento.

### Una vez desbloqueada, el sistema mostrará una notificación indicando el cambio de estado.

### A partir de ese momento, los usuarios podrán ingresar normalmente.

## HU11: Configuración de Horarios de Acceso

### Como administrador,
### Quiero configurar horarios de acceso para cada puerta,
### Para restringir el acceso fuera del horario laboral.

## Criterios de aceptación:

### El administrador tendrá la capacidad de asignar horarios específicos para cada puerta, determinando en qué franja se permite el acceso.

### Fuera del horario configurado, el sistema bloqueará el ingreso, garantizando un control efectivo.

### Si un usuario intenta acceder fuera del horario configurado, recibirá una alerta notificándole la restricción.

## HU12: Integración con Cámaras de Seguridad

### Como administrador,
### Quiero integrar el control de acceso con las cámaras de seguridad,
### Para verificar visualmente los accesos.

## Criterios de aceptación:

### El sistema asociará cada intento de acceso con una grabación de la cámara correspondiente, permitiendo un monitoreo de las entradas y salidas.

### El administrador podrá visualizar estos videos desde la plataforma para verificar situaciones en tiempo real o revisar accesos anteriores.

### Todas las grabaciones se almacenarán durante un mínimo de 90 días, asegurando disponibilidad para auditorías.

## HU13: Alertas de Acceso No Autorizado

### Como administrador,
### Quiero recibir alertas en tiempo real por acceso no autorizado,
### Para tomar acciones inmediatas.

## Criterios de aceptación:

### El sistema enviará una alerta de manera inmediata, por correo electrónico y notificación, cuando se detecte un acceso no autorizado o evento inusual.

### Esta alerta incluirá información detallada, como el usuario, la puerta, y la hora del intento de acceso.

### Cada intento de acceso no autorizado quedará registrado en el sistema, permitiendo su análisis y seguimiento para reforzar la seguridad.

## HU14: Gestión de Roles

### Como administrador,
### Quiero asignar roles a los usuarios (administrador, empleado, invitado),
### Para gestionar los permisos de manera eficiente.

## Criterios de aceptación:

### El administrador podrá crear y asignar roles a los usuarios, estableciendo distintos niveles de acceso según sus funciones.

### Cada rol tendrá permisos predeterminados, como la autorización para ingresar a determinadas puertas o áreas específicas.

### Cualquier cambio en la asignación de roles o permisos se aplicará en tiempo real, garantizando un control dinámico y eficiente del acceso.

## HU15: Registro de Eventos de Puertas Abiertas

### Como administrador,
### Quiero recibir alertas cuando una puerta queda abierta por mucho tiempo,
### Para garantizar la seguridad del edificio.

## Criterios de aceptación:

### El sistema rastreará el estado de las puertas y detectará si alguna permanece abierta por más de un minuto después de su cierre.

### En caso de que esto ocurra, se enviará una alerta al administrador mediante correo electrónico y notificación para informar el evento.

### También la situación quedará registrada en el sistema, permitiendo su seguimiento y análisis para mejorar la seguridad.

## HU16: Integración con Alarmas

### Como administrador,
### Quiero integrar el control de acceso con el sistema de alarmas,
### Para activar una alarma en caso de acceso no autorizado.

## Criterios de aceptación:

### El sistema activará una alarma inmediatamente cuando se detecte un acceso no autorizado, reforzando la seguridad en el área afectada.

### Esta alarma será tanto audible como visible, alertando a las personas cercanas sobre la situación.

### El evento quedará registrado en el sistema, permitiendo su análisis y seguimiento.

## HU17: Gestión de Invitados

### Como administrador,
### Quiero poder gestionar el acceso de invitados,
### Para otorgar permisos temporales.

## Criterios de aceptación:

### El administrador podrá generar credenciales temporales para invitados, dando acceso al edificio por un período de tiempo establecido.

### Estas credenciales expirarán automáticamente según la configuración predeterminada, garantizando un control adecuado.

## HU18: Panel de Administración

### Como administrador,
### Quiero tener un panel de control centralizado,
### Para gestionar usuarios, puertas y permisos.

## Criterios de aceptación:

### El panel de administración proporcionará una vista detallada con la lista de usuarios, puertas y sus respectivos permisos, facilitando la gestión del sistema.

### El administrador tendrá la capacidad de editar o eliminar usuarios y puertas según sea necesario.

### El panel incluirá estadísticas de accesos, permitiendo un análisis en tiempo real del uso del sistema.

## HU19: Integración con Sensores Ambientales

### Como administrador,
### Quiero integrar el control de acceso con sensores ambientales,
### Para monitorear condiciones como temperatura y humedad.

## Criterios de aceptación:

### El sistema mostrará en el panel de control los datos recopilados por los sensores, permitiendo un monitoreo en tiempo real.

### En caso de detectar condiciones anormales, el administrador recibirá alertas inmediatas para tomar las medidas necesarias.

### Toda la información capturada por los sensores se almacenará durante al menos 30 días, asegurando su disponibilidad para análisis y auditorías.

## HU20: Exportación de Registros

### Como administrador,
### Quiero poder exportar los registros de acceso,
### Para realizar auditorías o análisis.

## Criterios de aceptación:

### El sistema permitirá la exportación de registros en formatos CSV o PDF, facilitando la gestión y análisis de los accesos.

### Los archivos generados incluirán información detallada, como el usuario, la puerta, la fecha y la hora del acceso.

## HU21: Integración con Sistemas de Emergencia (Incendios, Terremotos)

### Como administrador del sistema,
### Quiero integrar el control de acceso con sistemas de emergencia,
### Para garantizar la seguridad de los usuarios en caso de incendios, terremotos u otras emergencias.

## Criterios de aceptación:

### 1. El sistema debe detectar automáticamente una alerta de emergencia (por ejemplo, activación de una alarma de incendio).

### 2. Todas las puertas deben desbloquearse automáticamente para permitir la evacuación.

### 3. El sistema debe registrar el evento de emergencia y las acciones tomadas (por ejemplo, "Puertas desbloqueadas por alerta de incendio").

### 4. El administrador debe recibir una notificación en tiempo real sobre la emergencia y las acciones realizadas.

### 5. El sistema debe permitir la integración con sistemas de emergencia estándar (por ejemplo, alarmas contra incendios o sistemas de detección de terremotos).

## HU22: Soporte para Múltiples Idiomas

### Como usuario del sistema,
### Quiero que la interfaz esté disponible en varios idiomas,
### Para poder usarla en mi idioma preferido.

## Criterios de aceptación:

### El sistema contará con una opción en la configuración para cambiar el idioma de la interfaz, permitiendo a los usuarios seleccionar entre al menos dos idiomas, como español e inglés.

### Todos los textos, incluyendo menús, botones y mensajes de error, estarán correctamente traducidos para garantizar una experiencia fluida.

### Los correos electrónicos y notificaciones se enviarán en el idioma elegido por cada usuario.

### La preferencia de idioma será guardada en el perfil del usuario, asegurando que su configuración se mantenga en futuras sesiones.

## HU23: Configuración de Políticas de Contraseñas

### Como administrador del sistema,
### Quiero poder configurar políticas de contraseñas,
### Para garantizar que los usuarios utilicen contraseñas seguras.

## Criterios de aceptación:

### El administrador podrá definir una longitud mínima para las contraseñas, asegurando que cumplan con estándares de seguridad, como un mínimo de 8 caracteres.

### También, el sistema exigirá que las contraseñas contengan al menos una letra mayúscula, una minúscula, un número y un carácter especial, evitando combinaciones débiles.

### Para reforzar la seguridad, se bloqueará el uso de contraseñas comunes o repetidas, como "123456" o "password".

### También se implementará una política de renovación obligatoria, forzando a los usuarios a cambiar su contraseña después de un período definido, por ejemplo, cada 60 días.

### Cuando una contraseña no cumpla con los requisitos, el sistema mostrará mensajes claros indicando los ajustes necesarios.

## HU24: Personalización de Mensajes de Alerta

### Como administrador del sistema,
### Quiero poder personalizar los mensajes de alerta,
### Para adaptarlos a las necesidades específicas de mi organización.

## Criterios de aceptación:

### El administrador tendrá la capacidad de personalizar el texto de los mensajes de alerta, permitiendo adaptar su contenido según las necesidades del edificio, como "Acceso no autorizado detectado".

### Además, el sistema ofrecerá opciones para modificar el formato de las alertas, incluyendo información relevante como el nombre del edificio o la puerta afectada.

### Los mensajes se enviarán en el idioma seleccionado por cada usuario, asegurando una comunicación clara y efectiva.

### Asimismo, el sistema permitirá configurar el canal de envío de alertas, ya sea a través de correo electrónico, notificaciones push o SMS.

### Cualquier cambio realizado en los mensajes de alerta se aplicará en tiempo real, garantizando una actualización inmediata.

## HU25: Navegación por Cartelera

### Como usuario,
### Quiero poder ver la cartelera de películas disponibles,
### Para conocer qué opciones tengo antes de comprar un boleto.

## Criterios de aceptación:

### El sistema mostrará una lista de películas disponibles con su imagen, sinopsis, clasificación y duración.

### Se permitirá filtrar por género, horarios y formatos (2D, 3D, IMAX, etc.).

### La información se actualizará en tiempo real para reflejar cambios en la programación.

## HU26: Selección de Función y Horario

### Como usuario,
### Quiero elegir la fecha y horario de la función,
### Para asistir a la película en el momento que más me convenga.

## Criterios de aceptación:

### El sistema permitirá seleccionar entre varias funciones disponibles para cada película.

### Se mostrará la disponibilidad de asientos en tiempo real.

### Se bloquearán funciones pasadas o sin disponibilidad.

## HU25: Acceso de Visitantes

### Como recepcionista del edificio,
### Quiero poder registrar a los visitantes y generarles pases de acceso temporales,
### Para controlar y gestionar su ingreso al edificio.

## Criterios de aceptación:

### La recepcionista podrá registrar a los visitantes en el sistema, ingresando sus datos personales (nombre, empresa, motivo de la visita) y la persona a la que visitarán.
### El sistema generará un pase de acceso temporal (impreso o digital) con un código QR o un número de identificación único.
### El pase de acceso será válido solo por el tiempo especificado y para las áreas autorizadas.
### El sistema registrará la hora de ingreso y salida de cada visitante.

## HU27: Reportes Personalizados

### Como administrador del sistema,
### Quiero poder generar reportes personalizados de acceso,
### Para obtener información específica sobre la actividad en el edificio.

## Criterios de aceptación:

### El sistema permitirá al administrador seleccionar diferentes criterios para generar reportes, como rango de fechas, usuarios, puertas, áreas, etc.
### Los reportes se podrán exportar en diferentes formatos (CSV, PDF, Excel) para su análisis y uso.
### El sistema ofrecerá plantillas de reportes predefinidos para consultas comunes (accesos por usuario, accesos por puerta, accesos no autorizados, etc.).

## HU28: Notificaciones Personalizadas

### Como usuario del sistema,
### Quiero poder configurar notificaciones personalizadas,
### Para recibir alertas sobre eventos específicos que me interesen.

## Criterios de aceptación:

### El sistema permitirá a los usuarios seleccionar qué tipo de notificaciones desean recibir (accesos denegados, puertas abiertas, alertas de emergencia, etc.).
### Los usuarios podrán elegir el medio por el cual desean recibir las notificaciones (correo electrónico, SMS, notificaciones push).
### El sistema permitirá configurar horarios y frecuencias para las notificaciones.

## HU29: Integración con el Sistema de Recursos Humanos

### Como administrador del sistema,
### Quiero integrar el sistema de control de acceso con el sistema de recursos humanos,
### Para automatizar la gestión de usuarios y permisos.

## Criterios de aceptación:

### El sistema se integrará con el sistema de recursos humanos para obtener información actualizada sobre los empleados (altas, bajas, cambios de departamento, etc.).
### Los usuarios se crearán y actualizarán automáticamente en el sistema de control de acceso según la información del sistema de recursos humanos.
### Los permisos de acceso se asignarán automáticamente según el rol y el departamento de cada empleado.

## HU30: Acceso Peatonal y Vehicular

### Como usuario del sistema,
### Quiero poder acceder al edificio tanto a pie como en vehículo,
### Para mayor comodidad.

## Criterios de aceptación:

### El sistema permitirá configurar diferentes tipos de acceso (peatonal y vehicular) para usuarios y visitantes.
### El acceso vehicular se podrá realizar mediante tarjetas RFID, lectores de placas o sistemas de reconocimiento biométrico.
### El sistema registrará los accesos peatonales y vehiculares de forma independiente.

## HU31: Autenticación de Dos Factores

### Como usuario del sistema,
### Quiero tener la opción de habilitar la autenticación de dos factores,
### Para mayor seguridad al acceder al sistema.

## Criterios de aceptación:

### El sistema permitirá habilitar la autenticación de dos factores para el acceso a la plataforma de administración.
### Al iniciar sesión, se requerirá un segundo factor de autenticación (código enviado por SMS, aplicación de autenticación, etc.).
### El sistema ofrecerá diferentes opciones para el segundo factor de autenticación.

## HU32: Acceso a Áreas Restringidas

### Como usuario autorizado,
### Quiero poder acceder a áreas restringidas (laboratorios, salas de servidores, etc.) utilizando mi credencial,
### Para realizar mis tareas laborales.

## Criterios de aceptación:

### El sistema permitirá asignar permisos de acceso a áreas restringidas a usuarios específicos según su rol y responsabilidades.
### Al intentar acceder a un área restringida, el sistema verificará la validez de la credencial y los permisos del usuario.
### Si el usuario tiene los permisos necesarios, se le permitirá el acceso. De lo contrario, se le denegará el acceso y se registrará el intento.

## HU33: Monitoreo de Alarmas

### Como administrador del sistema,
### Quiero poder monitorear el estado de las alarmas (incendio, robo, etc.) en tiempo real,
### Para garantizar la seguridad del edificio y tomar acciones inmediatas en caso de emergencia.

## Criterios de aceptación:

### El sistema mostrará un panel de control con el estado de todas las alarmas (activadas, desactivadas, en alerta).
### El administrador podrá ver la ubicación de cada alarma en un mapa del edificio.
### El sistema registrará todos los eventos relacionados con las alarmas (activación, desactivación, alertas).
### El administrador recibirá notificaciones en tiempo real sobre cualquier cambio en el estado de las alarmas.

## HU34: Gestión de Usuarios con Múltiples Credenciales

### Como administrador del sistema,
### Quiero poder asignar múltiples credenciales (tarjetas, códigos PIN, credenciales móviles) a un mismo usuario,
### Para que los usuarios tengan diferentes opciones de acceso y puedan usar la credencial que les sea más conveniente en cada momento.

## Criterios de aceptación:

### El sistema permitirá vincular múltiples credenciales a un mismo usuario.
### El usuario podrá elegir qué credencial utilizar al intentar acceder a una puerta.
### El sistema registrará qué credencial se utilizó en cada acceso.
### El administrador podrá ver todas las credenciales asignadas a un usuario en el panel de control.

## HU35: Acceso Diferenciado por Horario

### Como administrador del sistema,
### Quiero poder configurar diferentes horarios de acceso para cada usuario o grupo de usuarios,
### Para restringir el acceso a ciertas áreas fuera del horario laboral o en días específicos.

## Criterios de aceptación:

### El sistema permitirá definir horarios de acceso diferentes para cada usuario o grupo de usuarios.
### Se podrán configurar restricciones de acceso por día de la semana y hora del día.
### El sistema denegará el acceso a los usuarios que intenten ingresar fuera de su horario permitido.
### El administrador podrá ver los horarios de acceso configurados para cada usuario o grupo en el panel de control.

## HU36: Acceso con Reconocimiento Biométrico

### Como usuario del sistema,
### Quiero poder acceder a las puertas utilizando reconocimiento biométrico (huella digital, reconocimiento facial),
### Para mayor comodidad y seguridad.

## Criterios de aceptación:

### El sistema permitirá registrar datos biométricos de los usuarios (huellas digitales, rostros).
### Se podrán utilizar lectores biométricos para verificar la identidad de los usuarios al intentar acceder a las puertas.
### El sistema verificará la identidad del usuario mediante reconocimiento biométrico antes de permitir el acceso.
### El sistema registrará los accesos realizados mediante reconocimiento biométrico.

## HU37: Integración con Sistemas de Control de Ascensores

### Como administrador del sistema,
### Quiero poder integrar el sistema de control de acceso con el sistema de control de ascensores,
### Para restringir el acceso a ciertos pisos a usuarios específicos y mejorar la seguridad del edificio.

## Criterios de aceptación:

### El sistema se integrará con el sistema de control de ascensores para verificar la identidad de los usuarios al intentar acceder a los pisos.
### Se podrán asignar permisos de acceso a pisos específicos a usuarios o grupos de usuarios.
### El ascensor solo se detendrá en los pisos a los que el usuario tiene permiso de acceso.
### El sistema registrará los accesos a los pisos realizados por cada usuario.

## HU38: Gestión de Visitantes con Citas Programadas

### Como recepcionista del edificio,
### Quiero poder registrar a los visitantes con citas programadas con anticipación,
### Para agilizar su ingreso al edificio y mejorar la experiencia de visita.

## Criterios de aceptación:

### El sistema permitirá registrar citas de visitantes con anticipación, ingresando sus datos personales, la persona a la que visitarán, la fecha y hora de la cita.
### Se podrá enviar una invitación al visitante con un código QR o un número de identificación único para agilizar su ingreso.
### La recepcionista podrá ver la lista de visitantes con citas programadas en el panel de control.
### El sistema generará un pase de acceso temporal para el visitante al momento de su llegada, utilizando la información de la cita programada.

## HU39: Alertas de Puertas Forzadas

### Como administrador del sistema,
### Quiero recibir alertas en tiempo real cuando se detecte que una puerta ha sido forzada,
### Para tomar acciones inmediatas y prevenir robos o intrusiones.

## Criterios de aceptación:

### El sistema detectará cuando una puerta ha sido forzada (abierta sin autorización, golpeada, etc.).
### Se enviará una alerta al administrador de manera inmediata por correo electrónico, SMS o notificación push.
### La alerta incluirá información detallada sobre la puerta forzada, como su ubicación y hora del incidente.
### El evento quedará registrado en el sistema, permitiendo su análisis y seguimiento.

## HU40: Bloqueo de Acceso por Intento Fallido

### Como usuario del sistema,
### Quiero que mi acceso sea bloqueado temporalmente si ingreso incorrectamente mi contraseña o código PIN varias veces,
### Para proteger mi cuenta de accesos no autorizados.

## Criterios de aceptación:

### El sistema bloqueará temporalmente el acceso de un usuario si ingresa incorrectamente su contraseña o código PIN un número determinado de veces.
### El usuario recibirá un mensaje indicando que su acceso ha sido bloqueado y el tiempo que deberá esperar para volver a intentarlo.
### El sistema registrará todos los intentos de acceso fallidos.
### El administrador podrá desbloquear el acceso de un usuario manualmente en caso de ser necesario.

## HU41: Acceso con Credencial Virtual en Dispositivo Móvil

### Como usuario del sistema,
### Quiero poder acceder a las puertas utilizando una credencial virtual almacenada en mi dispositivo móvil (smartphone, smartwatch),
### Para mayor comodidad y evitar tener que cargar con tarjetas físicas.

## Criterios de aceptación:

### El sistema permitirá generar credenciales virtuales para los usuarios.
### Los usuarios podrán descargar y almacenar sus credenciales virtuales en sus dispositivos móviles.
### Se podrán utilizar lectores de acceso compatibles con credenciales virtuales para abrir las puertas.
### El sistema verificará la validez de la credencial virtual antes de permitir el acceso.

## HU42: Gestión de Grupos de Acceso

### Como administrador del sistema,
### Quiero poder crear grupos de acceso para usuarios con permisos similares,
### Para simplificar la gestión de permisos y facilitar la asignación de acceso a áreas específicas.

## Criterios de aceptación:

### El sistema permitirá crear grupos de acceso y asignarles permisos específicos.
### Se podrán agregar usuarios a los grupos de acceso.
### Los usuarios heredarán los permisos del grupo al que pertenecen.
### El administrador podrá modificar los permisos de un grupo y los cambios se aplicarán a todos los usuarios que pertenecen a él.

## HU43: Integración con Sistemas de Video Citofonía

### Como recepcionista del edificio,
### Quiero poder integrar el sistema de control de acceso con el sistema de video citofonía,
### Para poder identificar a los visitantes que solicitan acceso y autorizar su ingreso de forma remota.

## Criterios de aceptación:

### El sistema se integrará con el sistema de video citofonía para mostrar la imagen del visitante en la pantalla de la recepcionista.
### La recepcionista podrá comunicarse con el visitante a través del sistema de video citofonía.
### La recepcionista podrá autorizar el acceso del visitante de forma remota a través del sistema de control de acceso.
### El sistema registrará todas las llamadas y accesos realizados a través del sistema de video citofonía.

## HU44: Acceso con Tarjeta de Visitante Impresa

### Como recepcionista del edificio,
### Quiero poder imprimir tarjetas de visitante con un código QR o un número de identificación único,
### Para facilitar el acceso y la identificación de los visitantes dentro del edificio.

## Criterios de aceptación:

### El sistema permitirá generar tarjetas de visitante con un código QR o un número de identificación único.
### La recepcionista podrá imprimir las tarjetas de visitante en una impresora designada.
### Los visitantes podrán utilizar las tarjetas para acceder a las áreas autorizadas.
### El sistema registrará los accesos realizados con las tarjetas de visitante.

## HU45: Acceso con Código QR en Dispositivo Móvil

### Como usuario del sistema,
### Quiero poder acceder a las puertas utilizando un código QR que se muestra en la pantalla de mi dispositivo móvil,
### Para mayor comodidad y evitar tener que cargar con tarjetas físicas.

## Criterios de aceptación:

### El sistema permitirá generar códigos QR para los usuarios.
### Los usuarios podrán mostrar los códigos QR en la pantalla de sus dispositivos móviles para acceder a las puertas.
### Se podrán utilizar lectores de acceso compatibles con códigos QR para abrir las puertas.
### El sistema verificará la validez del código QR antes de permitir el acceso.

## HU46: Comprar entradas para otras personas

### Como usuario,
### Quiero poder comprar entradas para otras personas,
### Para regalar o invitar a mis amigos y familiares.

## Criterios de aceptación:

### 1. Se podrá seleccionar la cantidad de entradas a comprar.
### 2. Se podrá especificar el nombre y correo electrónico de cada persona que recibirá una entrada.