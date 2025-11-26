# Sistema de Reserva y Control de Salas de Estudio

## Descripción del Proyecto

Este proyecto consiste en el desarrollo de una plataforma web para la **reserva y control de salas de estudio** en una biblioteca universitaria, orientada a optimizar la organización, el uso de los espacios y la comunicación entre **administradores, bibliotecarios y estudiantes**.

El sistema permite:

- Crear, editar, desactivar y administrar salas de estudio con información detallada (nombre, capacidad, recursos, estado).
- Registrar usuarios con distintos roles (Administrador, Bibliotecario, Estudiante), mediante autenticación segura.
- Consultar la disponibilidad de salas en tiempo real filtrando por fecha, hora, capacidad y recursos.
- Realizar, modificar y cancelar reservas en franjas horarias definidas por la institución.
- Controlar la asistencia mediante check-in y marcar automáticamente los no-show.
- Aplicar sanciones y bloquear temporalmente a estudiantes que incumplan las políticas de uso.
- Enviar notificaciones automáticas por correo electrónico sobre reservas, recordatorios, cambios o cancelaciones.
- Visualizar reportes y estadísticas de uso de salas, ocupación y comportamiento de los usuarios desde un panel centralizado.
- Garantizar seguridad, auditoría de acciones y trazabilidad de cambios realizados en el sistema.

## 1. Descripción General

El **Sistema de Reserva de Salas de Estudio (SRSE)** es una plataforma web desarrollada para apoyar la gestión de espacios académicos en la biblioteca universitaria.  
Su objetivo principal es **planificar, administrar y controlar el uso de las salas de estudio** de manera centralizada, segura y eficiente.

A través del SRSE, los **estudiantes** pueden:

- Reservar salas de estudio por franjas horarias definidas por la institución.  
- Consultar la disponibilidad de salas en tiempo real, filtrando por fecha, hora, capacidad y recursos.  
- Recibir recordatorios automáticos previos a sus reservas.  
- Cancelar o modificar sus reservas dentro de las políticas establecidas.  
- Visualizar el historial de sus reservas y el estado de cada una (confirmada, cancelada, no-show).

Por su parte, los **administradores y el personal de biblioteca** pueden:

- Crear, editar y desactivar salas, definiendo capacidad, recursos y estado operativo.  
- Configurar políticas de uso (duración máxima de reserva, límites diarios, reglas de cancelación y sanción).  
- Registrar y gestionar sanciones asociadas a inasistencias (*no-show*) u otros incumplimientos.  
- Consultar reportes de uso y ocupación de salas por período, usuario o tipo de espacio.  
- Supervisar la trazabilidad de acciones mediante registros de auditoría.

El sistema está diseñado bajo una **arquitectura web moderna**, orientada a garantizar:

- **Disponibilidad y accesibilidad** desde distintos dispositivos y navegadores.  
- **Seguridad** en el acceso y manejo de la información.  
- **Escalabilidad** para soportar el crecimiento en número de usuarios y reservas.  
- **Usabilidad** mediante una interfaz intuitiva y responsiva.

En conjunto, el SRSE contribuye a **optimizar el uso de las salas de estudio**, reducir conflictos de asignación y ofrecer una experiencia más organizada y transparente tanto para estudiantes como para el personal administrativo.


La aplicación busca ofrecer una experiencia ágil, transparente y segura, reduciendo la gestión manual de reservas, evitando conflictos de uso de salas y mejorando la coordinación entre los distintos actores involucrados.

---

## Objetivo General

Centralizar y digitalizar el proceso de **reserva, gestión y control de salas de estudio**, mejorando la planificación, el uso eficiente de los espacios y la satisfacción de los estudiantes mediante una interfaz web moderna, accesible y responsiva.

---

## Funcionalidades Principales

- **Gestión de salas**: crear, editar, desactivar y administrar salas con capacidad, recursos y estado.
- **Gestión de usuarios**: registro y administración de cuentas con roles y permisos diferenciados (Administrador, Bibliotecario, Estudiante).
- **Consulta de disponibilidad**: visualización de horarios disponibles y ocupados por sala, fecha y franja horaria.
- **Reservas de salas**: creación de reservas por franjas horarias con validación de disponibilidad y reglas de negocio.
- **Cancelación y modificación de reservas**: permitir al estudiante gestionar sus reservas dentro de las políticas definidas.
- **Check-in y control de no-show**: registro de asistencia del estudiante y marcado automático de inasistencias.
- **Gestión de sanciones**: bloqueo temporal de usuarios que acumulen no-shows o incumplimientos.
- **Notificaciones y recordatorios**: envío de correos automáticos ante creación, modificación, cancelación o proximidad de una reserva.
- **Reportes y estadísticas**: panel con indicadores de uso de salas, ocupación por rango de fechas y comportamiento de usuarios.
- **Seguridad y auditoría**: autenticación con JWT, control de acceso por roles y registro de acciones administrativas.
- **Compatibilidad y accesibilidad**: diseño responsive adaptable a distintos dispositivos y navegadores.

---

## Información del Curso

- **Materia:** Diseño de Software.
- **Proyecto:** Sistema de reserva y control de salas de estudio.
- **Institución:** Universidad Cooperativa de Colombia - Campus Pasto.

## 1. Descripción General

El **Sistema de Reserva de Salas de Estudio (SRSE)** es una plataforma web desarrollada para apoyar la gestión de espacios académicos en la biblioteca universitaria.  
Su objetivo principal es **planificar, administrar y controlar el uso de las salas de estudio** de manera centralizada, segura y eficiente.

A través del SRSE, los **estudiantes** pueden:

- Reservar salas de estudio por franjas horarias definidas por la institución.  
- Consultar la disponibilidad de salas en tiempo real, filtrando por fecha, hora, capacidad y recursos.  
- Recibir recordatorios automáticos previos a sus reservas.  
- Cancelar o modificar sus reservas dentro de las políticas establecidas.  
- Visualizar el historial de sus reservas y el estado de cada una (confirmada, cancelada, no-show).

Por su parte, los **administradores y el personal de biblioteca** pueden:

- Crear, editar y desactivar salas, definiendo capacidad, recursos y estado operativo.  
- Configurar políticas de uso (duración máxima de reserva, límites diarios, reglas de cancelación y sanción).  
- Registrar y gestionar sanciones asociadas a inasistencias (*no-show*) u otros incumplimientos.  
- Consultar reportes de uso y ocupación de salas por período, usuario o tipo de espacio.  
- Supervisar la trazabilidad de acciones mediante registros de auditoría.

El sistema está diseñado bajo una **arquitectura web moderna**, orientada a garantizar:

- **Disponibilidad y accesibilidad** desde distintos dispositivos y navegadores.  
- **Seguridad** en el acceso y manejo de la información.  
- **Escalabilidad** para soportar el crecimiento en número de usuarios y reservas.  
- **Usabilidad** mediante una interfaz intuitiva y responsiva.

En conjunto, el SRSE contribuye a **optimizar el uso de las salas de estudio**, reducir conflictos de asignación y ofrecer una experiencia más organizada y transparente tanto para estudiantes como para el personal administrativo.

# 9.1 Seguridad 

- **JWT:** El sistema usa tokens JWT para autenticar al usuario. Cada solicitud debe incluir `Authorization: Bearer <token>`.
- **Roles:**  
  - ESTUDIANTE: consulta salas, crea y cancela sus reservas.  
  - ADMINISTRADOR: gestiona salas, reservas, usuarios y reportes.  
  - BIBLIOTECARIO: apoya en gestión de reservas.  
- **Spring Security:** Controla el acceso a endpoints según roles y valida el token en cada petición.
- **Validación:** Se usa Bean Validation (@Valid, @NotNull, @Email) para validar todos los datos recibidos.
- **HTTPS:** En producción toda comunicación va cifrada.

---

# 9.2 Backend 

- **Excepciones globales:** `@ControllerAdvice` estandariza los mensajes de error.
- **DTOs:** Se usan para comunicar datos con el frontend sin exponer entidades internas.
- **Paginación:** Consultas de reservas y salas usan `Pageable` para mejorar rendimiento.
- **Índices en MongoDB:** Campos como correo y fechas tienen índices para acelerar búsquedas.
- **Auditoría:** Acciones importantes (reservas, cambios, cancelaciones) quedan registradas en logs.

---

# 9.3 Frontend 

- **Componentes modulares:** Formularios, tablas y contenedores reutilizables facilitan mantenimiento.
- **Zustand:** Maneja el estado global (usuario, token, reservas) de forma simple y eficiente.
- **Manejo de errores:** El frontend muestra mensajes claros cuando hay fallos en validación o comunicación.
- **Responsive:** Tailwind CSS asegura una interfaz usable en móvil, tablet y escritorio.

---


## Autor

**Nombre:** Khaled Santiago Benavides Obando  
**Email:** *[khaled.benavides@campusucc.edu.co]* 
**ID:** *885768*  