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

## HU27: Reserva de Asientos

### Como usuario,
### Quiero poder seleccionar mis asientos,
### Para elegir la mejor ubicación dentro de la sala.

## Criterios de aceptación:

### Se mostrará un mapa interactivo de la sala con la disponibilidad de asientos.

### Los asientos seleccionados permanecerán bloqueados temporalmente hasta completar la compra.

### Se permitirá elegir entre diferentes categorías de asientos (VIP, estándar, accesibles).

## HU28: Pago en Línea

### Como usuario,
### Quiero pagar mis boletos en línea,
### Para evitar hacer fila en el cine.

## Criterios de aceptación:

### Se admitirán pagos con tarjeta de crédito, débito y billeteras digitales.

### Se mostrará un resumen de la compra antes de confirmar el pago.

### El sistema validará la transacción y enviará un boleto electrónico una vez aprobado el pago.

## HU29: Generación de Boleto Electrónico

### Como usuario,
### Quiero recibir un boleto electrónico con un código QR,
### Para ingresar al cine sin necesidad de imprimirlo.

## Criterios de aceptación:

### Una vez realizada la compra, se generará un boleto con un código QR único.

### El boleto será enviado por correo electrónico y estará disponible en la cuenta del usuario.

### El sistema permitirá descargar el boleto en formato PDF.

## HU30: Historial de Compras

### Como usuario registrado,
### Quiero acceder a mi historial de compras,
### Para consultar mis boletos adquiridos y ver funciones pasadas.

## Criterios de aceptación:

### Se mostrará un historial con detalles de cada compra (fecha, película, asientos, monto).

### Se permitirá descargar o reenviar boletos electrónicos.

## HU31: Cancelación y Reembolso

### Como usuario,
### Quiero cancelar mi compra y recibir un reembolso,
### Para corregir errores o si no puedo asistir a la función.

## Criterios de aceptación:

### Se permitirán cancelaciones dentro de un período determinado antes de la función.

### Dependiendo de la política del cine, se podrá recibir un reembolso total o parcial.

Por supuesto, aquí está el texto con los numerales (#) añadidos para indicar los niveles de encabezado, en un formato de "editor de código" para que los encabezados se vean reflejados correctamente:

## HU32: Canje de Cupones de Descuento

### Como usuario,
### Quiero aplicar cupones de descuento en mi compra,
### Para ahorrar dinero en mis boletos.

## Criterios de aceptación:

### Se permitirá ingresar un código de cupón antes del pago.

### El sistema validará la vigencia y aplicabilidad del cupón.

## HU33: Programa de Lealtad

### Como usuario frecuente,
### Quiero acumular puntos por mis compras,
### Para canjearlos por boletos gratis o descuentos.

## Criterios de aceptación:

### Los usuarios registrados acumularán puntos por cada compra.

### Se permitirá canjear puntos por beneficios dentro de la plataforma.

## HU34: Recordatorio de Función

### Como usuario,
### Quiero recibir un recordatorio antes de mi función,
### Para no olvidar la hora de mi película.

## Criterios de aceptación:

### Se enviará un correo electrónico y/o notificación antes de la función.

### El usuario podrá configurar el tiempo de anticipación del recordatorio.

## HU35: Modo Invitado para Compra Rápida

### Como usuario ocasional,
### Quiero comprar boletos sin registrarme,
### Para no tener que crear una cuenta.

## Criterios de aceptación:

### Se permitirá la compra sin cuenta con solo ingresar un correo electrónico.

### Se enviará el boleto al correo proporcionado.

## HU36: Calificación y Reseñas de Películas

### Como usuario,
### Quiero calificar y escribir reseñas sobre las películas,
### Para compartir mi opinión con otros.

## Criterios de aceptación:

### Se permitirá a los usuarios registrados calificar con estrellas y dejar comentarios.

### Las reseñas estarán disponibles para otros usuarios antes de comprar boletos.

## HU37: Notificaciones de Estrenos

### Como usuario,
### Quiero recibir notificaciones sobre próximos estrenos,
### Para estar informado de las nuevas películas.

## Criterios de aceptación:

### Se permitirá a los usuarios suscribirse a alertas de estrenos por género o director.

## HU38: Integración con Redes Sociales

### Como usuario,
### Quiero compartir mis compras y reseñas en redes sociales,
### Para recomendar películas a mis amigos.

## Criterios de aceptación:

### Se incluirán botones para compartir en redes como Facebook y Twitter.

## HU39: Compra de Snacks en Línea

### Como usuario,
### Quiero comprar snacks junto con mis boletos,
### Para evitar filas en la dulcería.

## Criterios de aceptación:

### Se permitirá añadir combos de palomitas y refrescos al carrito de compra.

## HU40: Múltiples Métodos de Pago

### Como usuario,
### Quiero pagar con diferentes métodos (tarjetas, PayPal, criptomonedas),
### Para elegir el que más me convenga.

## Criterios de aceptación:

### El sistema soportará pagos con tarjetas, billeteras digitales y PayPal.

## HU41: Función en Modo Nocturno

### Como usuario,
### Quiero activar un modo nocturno en la plataforma,
### Para reducir la fatiga visual en entornos oscuros.

## Criterios de aceptación:

### Se incluirá una opción para alternar entre modo claro y oscuro.

## HU42: Compra de Boletos para Amigos

### Como usuario,
### Quiero comprar boletos para mis amigos y compartirlos,
### Para que cada uno tenga su propio acceso.

## Criterios de aceptación:

### Se podrá enviar cada boleto a un correo diferente.

## HU43: Chat de Soporte en Vivo

### Como usuario,
### Quiero contactar soporte en vivo,
### Para resolver dudas o problemas con mi compra.

## Criterios de aceptación:

### Se ofrecerá un chat en tiempo real con agentes disponibles.

## HU44: Comprar entradas para otras personas

### Como usuario,
### Quiero poder comprar entradas para otras personas,
### Para regalar o invitar a mis amigos y familiares.

## Criterios de aceptación:

### Se podrá seleccionar la cantidad de entradas a comprar.
### Se podrá especificar el nombre y correo electrónico de cada persona que recibirá una entrada.
### Opcionalmente, se podrá agregar un mensaje personalizado para cada destinatario.
### El sistema enviará un correo electrónico a cada destinatario con su entrada y las instrucciones para acceder a la función.
### El comprador recibirá un correo electrónico con la confirmación de la compra y la lista de destinatarios.
### Se podrá reenviar las entradas a los destinatarios en caso de que no las hayan recibido o las hayan extraviado.

### Se podrá seleccionar si los destinatarios recibirán las entradas de inmediato o en una fecha y hora específica.
### Se podrá previsualizar el correo electrónico que recibirán los destinatarios antes de enviarlo.
