3. Historias de Usuario

## 3.1 Historias de Usuario Detalladas

# HU001 – Inicio de sesión del estudiante




# HU002 – Consulta de salas disponibles

| **Campo**          | **Detalle** |
|--------------------|-------------|
| **Identificador**  | HU002 |
| **Nombre**         | Consulta de salas disponibles |
| **Descripción**    | Como **estudiante**, quiero visualizar todas las salas disponibles para saber cuáles puedo reservar. |
| **Criterios de aceptación** | - El sistema obtiene la lista desde `/api/salas`.<br>- Cada sala muestra: nombre, capacidad y estado.<br>- Si no hay salas disponibles, se muestra un mensaje informativo.<br>- La lista se carga automáticamente al abrir la vista. |
| **Mockup**         | *Pendiente* |


# HU003 – Crear reserva de sala

| **Campo**          | **Detalle** |
|--------------------|-------------|
| **Identificador**  | HU003 |
| **Nombre**         | Creación de reserva |
| **Descripción**    | Como **estudiante**, quiero reservar una sala para asegurar un espacio disponible en una fecha y hora específica. |
| **Criterios de aceptación** | - El usuario debe seleccionar sala, fecha y hora.<br>- El sistema valida que la sala exista y que no esté reservada en ese horario.<br>- Si está disponible, el sistema registra la reserva.<br>- Si está ocupada, se muestra el mensaje: *“La sala no está disponible en el horario seleccionado.”*.<br>- La reserva queda asociada al ID del estudiante. |
| **Mockup**         | *Pendiente* |


# HU004 – Cancelación de reserva

| **Campo**          | **Detalle** |
|--------------------|-------------|
| **Identificador**  | HU004 |
| **Nombre**         | Cancelación de reserva |
| **Descripción**    | Como **estudiante**, quiero cancelar una de mis reservas para liberar la sala si ya no la necesito. |
| **Criterios de aceptación** | - El estudiante selecciona una reserva propia.<br>- La cancelación se realiza mediante DELETE `/api/reservas/{id}`.<br>- El sistema elimina correctamente la reserva.<br>- Respuesta exitosa: **204 – No Content**.<br>- La lista de reservas se actualiza después de la cancelación. |
| **Mockup**         | *Pendiente* |

