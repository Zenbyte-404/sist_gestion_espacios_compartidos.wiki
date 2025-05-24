# Casos de uso

## 1º Caso de Uso: Registrarse en el Sistema
* **Actores**: Usuario No Registrado, Sistema
* **Relación entre los actores**: El Usuario No Registrado interactúa con el Sistema al acceder al formulario de registro e ingresar los datos requeridos. El Sistema recibe esta información, realiza validaciones (como verificar que las credenciales sean únicas y no existan previamente), crea la nueva cuenta de usuario y la almacena en su base de datos si los datos son válidos.
* **Requisitos funcionales**: corresponde al RF9, que describe el "Sistema de registro de nuevos usuarios con credenciales únicas y verificación de no duplicidad".

## 2º Caso de Uso: Autenticar Usuario
* **Actores**: Usuario, Sistema
* **Relación entre los actores**: El Usuario (que ya está registrado) interactúa con el Sistema al proporcionar sus credenciales (usuario y contraseña) en la interfaz de inicio de sesión. El Sistema recibe y valida estas credenciales contra la información almacenada. Si las credenciales son correctas, el Sistema autentica al Usuario, determina su rol (normal o administrador) y le otorga acceso a la interfaz de sesión correspondiente (Home o Dashboard).
* **Requisitos funcionales**: Este caso de uso cumple directamente con el RF1, que establece el "Sistema de autenticación de usuarios de forma segura con validación de credenciales". También está relacionado con el RF2, ya que la autenticación exitosa permite al Sistema distinguir y aplicar los roles y permisos de los usuarios.

## 3º Caso de Uso: Realizar Reserva de Espacio
* **Actores**: Usuario Normal, Sistema
* **Relación entre los actores**: El Usuario Normal interactúa con el Sistema a través de su interfaz de sesión (Home) para visualizar los espacios disponibles y sus horarios. Selecciona un espacio y un horario deseado. El Sistema valida la disponibilidad en tiempo real, previene duplicados, registra la reserva si es posible, actualiza la disponibilidad del espacio y confirma la reserva al Usuario Normal. Opcionalmente, el Sistema puede enviar una notificación.
* **Requisitos funcionales**: implementa el RF4 ("Interfaz de sesión para el usuario normal... que le permita la reserva de espacios compartidos"). También se relaciona con el RF3 ("Interfaz de sesión para el usuario normal... que le permita la visualización de espacios compartidos"), el RF7 ("Los cambios en las reservas... deben ser en tiempo real"), el RF8 ("El sistema debe validar las reservas y prevenir duplicados...") y el RF11 ("El sistemas debe proveer notificaciones en los cambios de reservas...")

## 4º Caso de Uso: Gestionar Espacios
* **Actores**: Administrador, Sistema
* **Relación entre los actores**: El Administrador interactúa con el Sistema a través de su interfaz de sesión (Dashboard) para acceder a las funciones de gestión. Puede enviar solicitudes al Sistema para añadir, modificar o eliminar información sobre los espacios compartidos. El Sistema procesa estas solicitudes, realiza las actualizaciones necesarias en la información de los espacios y mantiene la lista de espacios disponibles actualizada.
* **Requisitos funcionales**: corresponde a RF6 ("Interfaz se sesión para el usuario administrador que permita la gestión de usuarios y de espacios compartidos").

