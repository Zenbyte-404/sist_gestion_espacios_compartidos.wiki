## Diagrama de clases completo en drive


[ver diagrama de clases](https://drive.google.com/file/d/1_cUcTJXCgM4IIvoanAHLrvaWTIEE6GQs/view?usp=sharing)

# Diseño del Sistema de Reservas de Espacios


## Clases Principales y Relaciones

### 1. **Usuario**
Representa a cualquier persona que utiliza el sistema, ya sea para reservar o administrar.

| Atributo       | Tipo     | Descripción                                  |
|----------------|----------|----------------------------------------------|
| id             | int      | Identificador único del usuario              |
| nombre         | string   | Nombre completo del usuario                  |
| email          | string   | Correo electrónico del usuario               |
| contraseña     | string   | Contraseña de acceso (idealmente cifrada)   |
| tipo           | string   | Rol del usuario: estudiante, docente, admin |

**Métodos**:
- `__init__()`
- `iniciarSesion()`
- `cerrarSesion()`
- `getters()`
- `setters()`
---

### 2. **Reservante (hereda de Usuario)**
Usuario que puede realizar y cancelar reservas.

**Métodos**:
- `__init__()`
- `reservarEspacio()`
- `cancelarReserva()`
- `getters()`
- `setters()`
---

### 3. **Administrador**  
(Sugerido como subclase de Usuario)  
Encargado de la gestión general del sistema.

| Atributo | Tipo   |
|----------|--------|
| id       | int    |
| nombre   | string |

**Métodos**:
- `__init__()`
- `gestionarUsuarios()`
- `gestionarEspacios()`
- `verReportes()`
- `getters()`
- `setters()`
---

### 4. **Espacio**
Representa un lugar físico disponible para ser reservado.

| Atributo    | Tipo     | Descripción                                |
|-------------|----------|--------------------------------------------|
| id          | int      | Identificador del espacio                  |
| nombre      | string   | Nombre del espacio                         |
| tipo        | string   | Tipo de espacio (sala estudio, laboratorio)|
| capacidad   | int      | Capacidad máxima                           |
| ubicacion   | string   | Ubicación física del espacio               |

**Métodos**:
- `__init__()`
- `verDisponibilidad()`
- `actualizarInfo()`
- `getters()`
- `setters()`
---

### 5. **Reserva**
Vincula a un usuario con un espacio en una fecha y horario determinados.

| Atributo      | Tipo    | Descripción                            |
|---------------|---------|----------------------------------------|
| id            | int     | Identificador único de la reserva      |
| fecha         | date    | Fecha de la reserva                    |
| horaInicio    | time    | Hora de inicio                         |
| horaFin       | time    | Hora de fin                            |
| estado        | string  | Estado: pendiente, confirmada, cancelada |
| idUsuario (FK)| int     | Usuario que realizó la reserva         |
| idEspacio (FK)| int     | Espacio reservado                      |

**Métodos**:
- `__init__()`
- `confirmar()`
- `cancelar()`
- `getters()`
- `setters()`
---

## Relaciones Entre Clases

- `Reservante` **hereda** de `Usuario`.
- `Administrador` (opcionalmente) también puede heredar de `Usuario`.
- Un `Usuario` puede tener muchas `Reservas` (1:N).
- Un `Espacio` puede tener muchas `Reservas` (1:N).
- Cada `Reserva` está asociada a **un solo** `Usuario` y **un solo** `Espacio`.

---


