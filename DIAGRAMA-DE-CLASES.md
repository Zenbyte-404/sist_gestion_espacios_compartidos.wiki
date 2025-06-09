En esta seccion se presenta el digrama de clases de nuestro sitio
[Diagrama de clases en drive](https://drive.google.com/file/d/16sO67OZ1hcUR8njCtrPXFGbDtlGS5-r6/view?usp=sharing)
# 📘 Diseño del Sistema de Reservas de Espacios

## 🧩 Descripción General

Este sistema tiene como objetivo permitir que usuarios (principalmente estudiantes y docentes) puedan reservar espacios físicos como salas de estudio o laboratorios dentro de una institución. El sistema también contempla la administración de estos espacios y la gestión de usuarios por parte de un administrador.

---

## 📚 Clases Principales y Relaciones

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
- `iniciarSesion()`
- `cerrarSesion()`

---

### 2. **Reservante (hereda de Usuario)**
Usuario que puede realizar y cancelar reservas.

**Métodos**:
- `reservarEspacio()`
- `cancelarReserva()`

---

### 3. **Administrador**  
(Sugerido como subclase de Usuario)  
Encargado de la gestión general del sistema.

| Atributo | Tipo   |
|----------|--------|
| id       | int    |
| nombre   | string |

**Métodos**:
- `gestionarUsuarios()`
- `gestionarEspacios()`
- `verReportes()`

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
- `verDisponibilidad()`
- `actualizarInfo()`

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
- `confirmar()`
- `cancelar()`

---

## 🔗 Relaciones Entre Clases

- `Reservante` **hereda** de `Usuario`.
- `Administrador` (opcionalmente) también puede heredar de `Usuario`.
- Un `Usuario` puede tener muchas `Reservas` (1:N).
- Un `Espacio` puede tener muchas `Reservas` (1:N).
- Cada `Reserva` está asociada a **un solo** `Usuario` y **un solo** `Espacio`.

---

## 📝 Consideraciones de Seguridad

- Las contraseñas deben ser almacenadas como hashes seguros.
- Solo los usuarios autenticados pueden reservar espacios.
- El administrador tiene acceso restringido para tareas de gestión.

---

## 📌 Próximos Pasos

- Implementación del modelo en base de datos relacional.
- Desarrollo de interfaz web o móvil.
- Integración de sistema de notificaciones (email o push).
- Validación de solapamientos de horarios en las reservas.

---

## ✍️ Autores

- Nicolás Menón  
*(Completa con tus compañeros si es grupal)*

---

