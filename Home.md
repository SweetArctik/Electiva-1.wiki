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
