# biblioSGB unificado

Prototipo web integrado del Sistema de Gestión Bibliotecaria. Reúne catálogo, perfiles, préstamos, devoluciones, reservas, inventario, historial y configuración en una sola aplicación con navegación por roles.

## Ejecutar

1. Descomprimir el archivo ZIP.
2. Abrir `index.html` en un navegador moderno (Chrome, Edge o Firefox).
3. Ingresar con uno de los perfiles de demostración:

| Perfil | Usuario | Contraseña |
|---|---|---|
| Administrador | admin@bibliosgb.edu.co | Admin123* |
| Bibliotecario | biblio@bibliosgb.edu.co | Biblio123* |
| Usuario | usuario@bibliosgb.edu.co | Usuario123* |

También se puede crear una cuenta de lector desde la pantalla de ingreso. La cuenta creada siempre recibe el rol Usuario.

## Matriz de permisos

### Usuario
- Consultar y filtrar el catálogo por título, autor, ISBN y categoría.
- Consultar disponibilidad de ejemplares.
- Solicitar préstamos y crear reservas cuando el libro no esté disponible.
- Consultar únicamente sus préstamos, reservas y estado.
- Actualizar sus datos personales.
- No puede aprobar préstamos, registrar devoluciones, modificar inventario, consultar otros perfiles ni ver auditoría.

### Bibliotecario
- Consultar catálogo e inventario disponible.
- Revisar, aprobar o rechazar solicitudes de préstamo.
- Registrar préstamos presenciales en nombre de un lector.
- Registrar devoluciones y actualizar disponibilidad.
- Crear perfiles de lectores y bibliotecarios, y activar/suspender perfiles de lectores.
- Atender reservas y consultar el historial de movimientos.
- No puede administrar parámetros globales, consultar auditoría completa ni crear administradores.

### Administrador
- Acceso a todos los módulos.
- Crear y suspender perfiles de cualquier rol.
- Crear, modificar y eliminar libros (no permite eliminar títulos con operaciones vigentes).
- Supervisar préstamos, devoluciones, reservas e historial.
- Consultar auditoría de acciones.
- Configurar el máximo de préstamos simultáneos y los días permitidos.

## Reglas de circulación iniciales

- Máximo de 3 préstamos simultáneos por lector.
- Duración predeterminada de 7 días.
- El préstamo solicitado por un lector queda Pendiente hasta la aprobación del bibliotecario.
- La aprobación descuenta un ejemplar; la devolución lo suma nuevamente.
- El bibliotecario puede registrar directamente una entrega presencial, aplicando los mismos límites.
- El administrador puede cambiar los límites para las nuevas operaciones.

## Persistencia y alcance

Los datos de demostración se guardan en `localStorage` del navegador. Por tanto, permanecen en el mismo navegador y dispositivo, no se sincronizan entre equipos y pueden borrarse al limpiar los datos del navegador. El sistema no utiliza todavía un servidor ni una base de datos compartida.

**Importante:** esta versión sirve como prototipo funcional de interfaz y flujo. Los roles y contraseñas del lado del navegador no constituyen seguridad de producción. Para una implementación real se debe conectar un backend (por ejemplo PHP/Node.js), base de datos MySQL, autenticación con contraseñas cifradas y autorización validada en el servidor para cada operación.

## Archivos

- `index.html`: acceso, estructura y contenedores de vistas.
- `styles.css`: estilos adaptables para escritorio y móvil.
- `app.js`: autenticación demostrativa, permisos, lógica de negocio y persistencia local.
