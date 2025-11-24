# 8. Flujos Principales

A continuación se describen, a alto nivel, los flujos operativos centrales del sistema desde la perspectiva de los actores principales: **Estudiante** y **Administrador**. Cada flujo contiene: actor, precondición, pasos del flujo principal, flujos alternativos / excepciones y postcondición.

---

## Flujo 1 — Inicio de sesión (Estudiante / Administrador)

**Actor:** Estudiante / Administrador  
**Precondición:** El usuario tiene credenciales válidas (email y contraseña).  
**Flujo principal:**
1. El usuario abre la página de inicio de sesión.  
2. El usuario ingresa email y contraseña.  
3. El usuario presiona el botón **Iniciar sesión**.  
4. El sistema valida las credenciales contra la base de datos.  
5. Si las credenciales son válidas, el sistema crea una sesión y redirige al panel correspondiente (estudiante o administrador).  
**Flujos alternativos / excepciones:**
- A1: Si alguno de los campos está vacío → el sistema muestra validación en cliente: *"El campo no puede estar vacío"*.  
- A2: Si las credenciales son inválidas → el sistema muestra: *"Credenciales inválidas"*.  
- A3: Si hay error en la base de datos o timeout → mostrar mensaje: *"Error de conexión. Intente más tarde."*.  
**Postcondición:** Usuario autenticado y con sesión activa; acceso al panel correspondiente.

---

## Flujo 2 — Consulta de salas disponibles (Estudiante)

**Actor:** Estudiante  
**Precondición:** Usuario autenticado; la vista de salas está accesible.  
**Flujo principal:**
1. El estudiante accede a la sección **Salas**.  
2. El cliente solicita al servidor la lista de salas (`GET /api/salas`).  
3. El servidor devuelve la lista con atributos (nombre, capacidad, estado, ubicaciones, recursos).  
4. El cliente muestra las salas filtrables/ordenables por disponibilidad, capacidad, etc.  
**Flujos alternativos / excepciones:**
- A1: Si no hay salas disponibles → mostrar mensaje informativo: *"No se encontraron salas disponibles"*.  
- A2: Si la llamada a la API falla → mostrar alerta: *"No se pudo cargar la lista de salas"*.  
**Postcondición:** El estudiante visualiza el inventario de salas y puede iniciar acciones (reservar, ver detalles).

---

## Flujo 3 — Crear reserva (Estudiante)

**Actor:** Estudiante  
**Precondición:** Usuario autenticado; sala seleccionada; fecha/hora propuesta dentro de horas válidas.  
**Flujo principal:**
1. El estudiante selecciona una sala y abre el formulario de **Nueva reserva**.  
2. El estudiante ingresa fecha, hora de inicio y fin, y (opcional) descripción o asistentes.  
3. El cliente valida reglas básicas (campos obligatorios, formatos, rango horario).  
4. El cliente envía la petición al servidor (`POST /api/reservas`) con datos y el `userId`.  
5. El servidor verifica disponibilidad contra reservas existentes para la misma sala y horario.  
6. Si la sala está libre, el servidor crea la reserva, devuelve éxito y la UI muestra confirmación.  
**Flujos alternativos / excepciones:**
- A1: Si la sala ya tiene conflicto de horario → el servidor responde error con mensaje: *"La sala no está disponible en el horario seleccionado."*. El cliente muestra alternativas (horarios próximos).  
- A2: Validación local falla (fechas fuera de rango, hora inicio >= hora fin) → impedir envío y mostrar errores.  
- A3: Error en servidor / base de datos → mostrar: *"No se pudo crear la reserva. Intente más tarde."*.  
**Postcondición:** Reserva creada y asociada al usuario (si éxito); disponibilidad de la sala actualizada.

---

## Flujo 4 — Cancelar reserva (Estudiante)

**Actor:** Estudiante  
**Precondición:** Usuario autenticado; el usuario tiene al menos una reserva propia.  
**Flujo principal:**
1. El estudiante accede a **Mis reservas**.  
2. Selecciona la reserva que desea cancelar.  
3. Presiona **Cancelar reserva** y confirma la acción.  
4. El cliente envía la petición `DELETE /api/reservas/{id}`.  
5. El servidor valida que la reserva pertenezca al usuario y la elimina.  
6. El sistema devuelve respuesta de éxito (204) y la UI actualiza la lista de reservas.  
**Flujos alternativos / excepciones:**
- A1: Si la reserva no pertenece al usuario → servidor devuelve 403 Forbidden. Mostrar: *"No autorizado para cancelar esta reserva."*  
- A2: Si la reserva ya comenzó o no permite cancelación (regla de negocio) → mostrar mensaje: *"No es posible cancelar esta reserva."*  
- A3: Error en servidor → mostrar: *"No se pudo cancelar la reserva. Intente más tarde."*.  
**Postcondición:** Reserva eliminada y sala liberada (si éxito).

---

## Flujo 5 — Gestión de salas (Administrador)

**Actor:** Administrador  
**Precondición:** Administrador autenticado; permisos de gestión de salas.  
**Flujo principal (crear/editar/eliminar):**
1. El administrador accede al panel de **Gestión de salas**.  
2. Para crear: presiona **Nueva sala**, completa atributos (nombre, capacidad, recursos) y guarda (`POST /api/salas`).  
3. Para editar: selecciona sala, modifica campos y guarda (`PUT /api/salas/{id}`).  
4. Para eliminar: selecciona sala y confirma eliminación (`DELETE /api/salas/{id}`).  
5. El servidor aplica cambios y devuelve confirmación; la UI actualiza la lista.  
**Flujos alternativos / excepciones:**
- A1: Intento de eliminar sala con reservas activas → advertencia y restricción (o permitir con cancelación forzada según política).  
- A2: Campos inválidos → mostrar errores de validación.  
- A3: Error en servidor → mostrar mensaje de fallo.  
**Postcondición:** Inventario de salas actualizado.

---

## Flujo 6 — Gestión de reservas y supervisión (Administrador)

**Actor:** Administrador  
**Precondición:** Administrador autenticado; permisos para ver/modificar reservas.  
**Flujo principal:**
1. El administrador accede a la vista **Reservas** (filtros por sala, fecha, usuario).  
2. Puede ver, cancelar o reasignar reservas (`GET/DELETE/PUT /api/reservas`).  
3. Si cancela una reserva (por incumplimiento o necesidad administrativa), el sistema registra la acción y notifica al usuario afectado.  
4. El administrador puede generar reportes de ocupación y uso.  
**Flujos alternativos / excepciones:**
- A1: Falta de permisos para una acción → 403 Forbidden.  
- A2: Error al modificar una reserva con conflicto → mostrar mensaje y registro de auditoría.  
**Postcondición:** Reservas administradas; notificaciones y registros actualizados.

---

## Flujo 7 — Reportes y métricas (Administrador)

**Actor:** Administrador  
**Precondición:** Admin autenticado; permisos de consulta de métricas.  
**Flujo principal:**
1. El administrador solicita un reporte (por rango de fechas, sala, usuario).  
2. El servidor consulta datos (reservas, uso por hora, cancelaciones) y genera un conjunto de métricas.  
3. El sistema devuelve el reporte (JSON / CSV / vista web).  
4. El administrador puede exportar o descargar el reporte.  
**Flujos alternativos / excepciones:**
- A1: Rango sin datos → mostrar: *"No se encontraron registros para el rango seleccionado."*  
- A2: Proceso de generación largo → notificar progreso o enviar por correo cuando esté listo.  
**Postcondición:** Reporte generado y disponible para descarga o consulta.

---

## Consideraciones transversales (comunes a los flujos)

- **Autorización y roles:** Todas las APIs críticas deben validar JWT/sesión y roles (estudiante/admin).  
- **Notificaciones:** Acciones clave (creación, cancelación, cambios) deben generar notificaciones (correo/in-app) cuando aplica.  
- **Validaciones horarios/zonas:** Validar zonas horarias y rangos horarios válidos en cliente y servidor.  
- **Reglas de negocio:** Ej. ventana mínima de cancelación, máxima duración de reserva, límites por usuario.  
- **Registro / auditoría:** Registrar eventos críticos (login, creación/cancelación/edición) para trazabilidad.  

---
