SportLogic2 - Proyecto SENA (entrega)
-------------------------------------

Instrucciones rapidas:
1. Crear base de datos MySQL 'sportlogic2' o cambiar application.properties.
2. mvn spring-boot:run
3. Usuarios iniciales:
   - admin@sportlogic.com / admin123 (rol ADMIN)
   - deportista@sportlogic.com / deportista123 (rol DEPORTISTA)
   - medico@sportlogic.com / medico123 (rol MEDICO)

Funcionalidades implementadas:
- Autenticación y manejo dinámico de roles (ADMIN, DEPORTISTA, MEDICO).
- CRUD de Jugadores con validaciones.
- Consultas multicriterio sobre jugadores (nombre, posición, edad mínima/máxima).
- Vistas con Bootstrap y Thymeleaf; navegación y usabilidad básica.
- Inicializador de datos.

Repo: puedes inicializar un repo Git y subirlo al trabajo en equipo.
