# Sistema de Control de Acceso para un Edificio

## Introducción

## Este documento contiene las historias de usuario y los criterios de aceptación para el desarrollo del sistema de control de acceso para un edificio.

# Historias de Usuario

## HU1: Registro de Usuarios

### Como administrador del sistema,Quiero poder registrar nuevos usuarios,Para que puedan acceder a las áreas autorizadas.

## Criterios de aceptación:

### El administrador tendrá el poder de registrar nuevos usuarios en el sistema, ingresando su nombre, correo electrónico, rol y credenciales de acceso.

Para asegurar la integridad de los datos, el sistema verificará que el correo electrónico proporcionado no haya sido registrado antes.

Una vez completado el proceso de registro, se enviará un correo de confirmación al usuario para verificar su cuenta y legitimar su acceso.

HU2: Asignación de Credenciales

Como administrador,Quiero asignar credenciales (tarjetas, códigos PIN o móviles) a los usuarios,Para que puedan acceder a las puertas autorizadas.

Criterios de aceptación:

El administrador podrá vincular una credencial a un usuario dentro del sistema, garantizando que cada usuario tenga un acceso único.

Antes de completar la vinculación, el sistema verificará que la credencial no haya sido asignada antes a otro usuario, evitando copias y/o suplantaciones.

Una vez realizada la vinculación, el usuario recibirá una notificación con el entrenamiento necesario para el uso adecuado de su credencial.

HU3: Gestión de Puertas

Como administrador,Quiero poder agregar y configurar puertas en el sistema,Para controlar el acceso a diferentes áreas.

Criterios de aceptación:

El administrador tendrá la facultad registrar nuevas puertas en el sistema, designándoles un nombre y una ubicación para facilitar su identificación.

El sistema permitirá configurar distintos tipos de lectores de acceso para cada puerta, incluyendo tarjetas, códigos PIN o dispositivos móviles.

Para mejorar la visualización y gestión, se mostrará un mapa con la ubicación de todas las puertas registradas.

HU4: Asignación de Permisos

Como administrador,Quiero asignar permisos de acceso a los usuarios,Para que solo puedan entrar a las áreas autorizadas.

Criterios de aceptación:

El administrador podrá seleccionar un usuario y asignarle acceso a puertas puntuales, garantizando un control exacto sobre quién puede ingresar a cada puerta.

El sistema permitirá configurar horarios de acceso, como restricciones de ingreso en determinados días y horarios, por ejemplo, desde las 9 a.m. hasta las 6:00 p.m.

Cualquier cambio en los permisos o configuraciones se aplicará en tiempo real, asegurando una gestión eficaz del control de acceso.

HU5: Registro de Accesos

Como administrador,Quiero ver un registro de todos los accesos,Para monitorear la actividad en el edificio.

Criterios de aceptación:

El sistema registrará cada acceso realizado, guardando información sobre el usuario, la puerta utilizada, la fecha y la hora del acceso.

Para facilitar la gestión y el análisis de los accesos, el administrador podrá filtrar los registros por criterios, como usuario, puerta o por fechas.

El sistema debe ofrecer la opción de descargar estos registros en formatos PDF, permitiendo su almacenamiento, revisión y uso en reportes externos.

HU6: Acceso con Tarjeta RFID

Como usuario,Quiero acceder a las puertas con mi tarjeta RFID,Para entrar de manera rápida y segura.

Criterios de aceptación:

El sistema validará cada tarjeta RFID presentada, permitiendo el acceso si la tarjeta está autorizada.

En caso de que la tarjeta no esté registrada o se encuentre bloqueada, se generará una alerta para notificar la situación.

Cada intento de acceso, ya sea exitoso o denegado, será registrado en el sistema, almacenando información importante para su consulta.

HU7: Acceso con Código PIN

Como usuario,Quiero acceder a las puertas con un código PIN,Para no depender de una tarjeta física.

Criterios de aceptación:

El sistema verificará cada código PIN digitado, garantizando el acceso solo si es correcto.

Para garantizar la seguridad del edificio, después de tres intentos fallidos, el acceso será bloqueado.

Cada intento de acceso, exitoso o fallido, será registrado en el sistema, asegurando un registro de toda actividad.

HU8: Acceso con Credencial Móvil

Como usuario,Quiero acceder a las puertas con mi teléfono móvil,Para no necesitar una tarjeta o código PIN.

Criterios de aceptación:

El sistema debe permitir vincular una credencial móvil a cada usuario, facilitando el acceso mediante dispositivos móviles.

Para ingresar, el usuario podrá desbloquear la puerta acercando su teléfono al lector habilitado.

Cada intento de acceso será registrado en el sistema, para tener un control detallado de las entradas y salidas.