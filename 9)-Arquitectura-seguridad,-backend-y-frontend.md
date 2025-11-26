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
