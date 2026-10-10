# Pacientes, permisos y auditoría: plan de implementación

> **Para agentes de implementación:** requisito: usar `superpowers:executing-plans` para ejecutar las tareas una por una. Mantener las casillas y completar cada ciclo de prueba antes de avanzar.

**Objetivo:** habilitar búsqueda y mantenimiento de datos demográficos de pacientes por organización, con autorización por rol y auditoría transaccional.

**Arquitectura:** NestJS expondrá rutas en español y aplicará permisos en guards desde el rol de la membresía de la organización activa. PostgreSQL mantendrá RLS y guardará eventos de auditoría append-only; cada lectura o modificación de pacientes usará una transacción con contexto de usuario y organización.

**Tecnologías:** NestJS, TypeScript, PostgreSQL, migraciones SQL, `node:test`, `tsx`, `@nestjs/testing` y `supertest` para pruebas HTTP.

**Diseño:** `docs/superpowers/specs/2026-10-09-pacientes-permisos-auditoria-design.md`

## Restricciones globales

- Los identificadores propios de funciones, clases, variables, rutas, DTO y scripts serán en español; nombres requeridos por NestJS, Node.js, Express, PostgreSQL y librerías conservarán su forma oficial.
- Tablas y columnas serán descriptivas, en español camelCase con inicial minúscula y entre comillas dobles en SQL.
- Médico y asistente pueden buscar, crear, consultar y actualizar datos demográficos; administrador no obtiene esos permisos automáticamente.
- Cada consulta y cambio de pacientes se limita a la organización activa, con RLS como segunda barrera.
- Los DTO rechazan campos no permitidos; `idOrganizacion`, `idPersona`, actor y marcas internas los determina el servidor.
- La tabla de auditoría solo admite inserciones del rol runtime; no guarda valores demográficos ni clínicos.
- Los registros de auditoría para creación y actualización comparten transacción con el cambio de paciente.
- Las pruebas usan datos ficticios y una base configurada específicamente para pruebas; nunca apuntan a datos reales.

## Enfoque de revisión

- Un rol `administrador` sin otra membresía autorizada intenta buscar o alterar pacientes: el servidor responde `403`.
- Una solicitud con `idOrganizacion` o `idPersona` inyectados intenta cambiar el propietario o la autoría: la validación la rechaza y la DB no cambia.
- Un usuario de otra organización enumera, lee o actualiza un UUID válido: RLS impide la operación y la API no revela si existe.
- Un registro de auditoría falla durante una creación o actualización: la transacción revierte el cambio del paciente.
- Un cursor o búsqueda manipulado intenta saltarse el límite o alterar el orden: se rechaza con `400` sin ampliar la consulta.

---

### Tarea 1: Infraestructura de pruebas del backend

**Archivos:**
- Modificar: `package.json`
- Crear: `src/configurar-aplicacion.ts`
- Modificar: `src/main.ts`
- Modificar: `src/autenticacion/tipos-autenticacion.ts`
- Modificar: `src/autenticacion/decoradores-autenticacion.ts`
- Crear: `pruebas/configuracion-pruebas.ts`
- Crear: `pruebas/crear-aplicacion-pruebas.ts`
- Crear: `pruebas/configuracion-pruebas.test.ts`
- Crear: `pruebas/autorizacion/matriz-permisos.test.ts`
- Dependencias de desarrollo: `@nestjs/testing`, `supertest`, `@types/supertest`

**Interfaces:**
- Produce: scripts `probar` y `probar:integracion`; `configurarAplicacion(aplicacion: INestApplication): void` compartida por el arranque real y las pruebas HTTP; configuración de pruebas que use datos ficticios.
- La configuración de integración exige `DATABASE_TEST_URL` y comprueba que el nombre de base sea `historia_clinica_pruebas`; si falta o apunta a otra base, termina sin conectarse.
- Cada petición recibe un `idSolicitud` UUID generado por el servidor, disponible en `SolicitudAutenticada` y devuelto en `X-Request-Id`.

- [ ] **Paso 1: escribir una prueba fallida para los scripts y la protección de la conexión de pruebas.** Verificar que los scripts ejecuten pruebas TypeScript y que la configuración rechace URL ausente o con nombre de base distinto.
- [ ] **Paso 2: ejecutar la prueba y confirmar que falla por no existir la configuración/script.** Ejecutar `node --import tsx --test --test-name-pattern="configuracion" pruebas/configuracion-pruebas.test.ts`.
- [ ] **Paso 3: añadir el runner `node:test` con `tsx`, la comprobación de base de pruebas, la configuración compartida de Nest y el generador de `idSolicitud`.** Mantener las funciones de configuración en español.
- [ ] **Paso 4: ejecutar `npm run probar` y confirmar que la configuración protege la base local y genera una correlación distinta para cada solicitud.**
- [ ] **Paso 5: guardar el avance en un commit `test: preparar pruebas del backend`.**

### Tarea 2: Matriz y guard de permisos

**Archivos:**
- Crear: `src/autorizacion/matriz-permisos.ts`
- Crear: `src/autorizacion/decoradores-permisos.ts`
- Crear: `src/autorizacion/guardia-permisos.ts`
- Crear: `src/autorizacion/modulo-autorizacion.ts`
- Crear: `pruebas/autorizacion/guardia-permisos.test.ts`
- Modificar: `src/modulo-aplicacion.ts`

**Interfaces:**
- Consume: `ServicioBaseDatos.conTransaccionDeUsuario(idUsuario, operacion)` y el usuario/organización activa de `SolicitudAutenticada`.
- Produce: `PermisoPaciente = 'pacientes:leer' | 'pacientes:crear' | 'pacientes:actualizar'`, `rolTienePermiso(rol: string, permiso: PermisoPaciente): boolean`, decorador `RequierePermiso(permiso)` y `GuardiaPermisos`.
- Matriz fija: `medico` y `asistente` reciben los tres permisos; `administrador` no recibe ninguno.

- [ ] **Paso 1: probar la matriz para los tres roles y permisos.** Cubrir acceso permitido de médico/asistente, denegación de administrador y denegación de rol desconocido.
- [ ] **Paso 2: ejecutar solo la prueba de matriz y confirmar que falla porque `rolTienePermiso` no existe.** Ejecutar `node --import tsx --test pruebas/autorizacion/matriz-permisos.test.ts`.
- [ ] **Paso 3: implementar la matriz fija y ejecutar la prueba hasta que pase.**
- [ ] **Paso 4: escribir pruebas del guard para falta de sesión, organización activa, membresía vigente, rol autorizado y rol denegado.** El rol siempre se obtiene de la membresía en PostgreSQL; nunca del request.
- [ ] **Paso 5: ejecutar las pruebas del guard y confirmar que fallan antes de implementar el guard.** Ejecutar `node --import tsx --test pruebas/autorizacion/guardia-permisos.test.ts`.
- [ ] **Paso 6: implementar `GuardiaPermisos`, `RequierePermiso` y su módulo; registrarlo después del guard de organización.** Sin metadata de permiso en una ruta que requiera organización, denegar la solicitud.
- [ ] **Paso 7: ejecutar `npm run probar` y `npm run compilar`; ambas deben finalizar con código 0.**
- [ ] **Paso 8: guardar el avance en un commit `feat: controlar permisos por rol`.**

### Tarea 3: Auditoría append-only con RLS

**Archivos:**
- Crear: `database/migrations/006_evento_auditoria.sql`
- Crear: `src/auditoria/tipos-auditoria.ts`
- Crear: `src/auditoria/servicio-auditoria.ts`
- Crear: `src/auditoria/modulo-auditoria.ts`
- Crear: `pruebas/auditoria/servicio-auditoria.test.ts`
- Modificar: migraciones y scripts de pruebas según el esquema existente.

**Interfaces:**
- Consume: `PoolClient` de `pg` dentro de una transacción de organización.
- Produce: `NuevoEventoAuditoria = { idOrganizacion: string; idUsuario: string; idPersona: string | null; accion: AccionAuditoria; idSolicitud: string }`; `AccionAuditoria` es la unión de acciones listadas; `ServicioAuditoria.registrarEvento(cliente: PoolClient, evento: NuevoEventoAuditoria): Promise<void>`. La base genera `idEventoAuditoria` y `fechaEvento`.
- Acciones permitidas: `pacientes:buscar`, `pacientes:consultar`, `pacientes:crear`, `pacientes:actualizar`.

- [ ] **Paso 1: probar que `registrarEvento` inserta únicamente campos permitidos, no incluye datos demográficos y propaga errores de base de datos.**
- [ ] **Paso 2: ejecutar la prueba y confirmar que falla porque el servicio no existe.** Ejecutar `node --import tsx --test pruebas/auditoria/servicio-auditoria.test.ts`.
- [ ] **Paso 3: crear migración con columnas españolas camelCase, política RLS por organización/membresía, grant `INSERT` para `app_runtime` y sin grants `SELECT`, `UPDATE` ni `DELETE`.** El `idPersona` será nullable para búsquedas.
- [ ] **Paso 4: implementar `ServicioAuditoria.registrarEvento` parametrizado y ejecutar la prueba hasta que pase.**
- [ ] **Paso 5: aplicar migración en la base aislada de pruebas y verificar con el rol runtime que puede insertar dentro de su organización y que no puede leer, actualizar, borrar ni insertar en otra organización.**
- [ ] **Paso 6: ejecutar `npm run probar` y `npm run compilar`; ambas deben finalizar con código 0.**
- [ ] **Paso 7: guardar el avance en un commit `feat: registrar auditoria protegida por organizacion`.**

### Tarea 4: DTO, módulo y operaciones de ficha

**Archivos:**
- Crear: `src/pacientes/dto/crear-paciente.dto.ts`
- Crear: `src/pacientes/dto/actualizar-paciente.dto.ts`
- Crear: `src/pacientes/dto/buscar-pacientes.dto.ts`
- Crear: `src/pacientes/servicio-pacientes.ts`
- Crear: `src/pacientes/controlador-pacientes.ts`
- Crear: `src/pacientes/modulo-pacientes.ts`
- Crear: `src/pacientes/tipos-pacientes.ts`
- Crear: `pruebas/pacientes/servicio-pacientes.test.ts`
- Modificar: `src/modulo-aplicacion.ts`

**Interfaces:**
- Consume: `GuardiaPermisos`, `ServicioBaseDatos.conTransaccionDeOrganizacion` y `ServicioAuditoria.registrarEvento`.
- Produce: `ContextoPaciente = { idUsuario: string; idOrganizacion: string; idSolicitud: string }`; rutas `POST /api/v1/pacientes`, `GET /api/v1/pacientes/:idPersona` y `PATCH /api/v1/pacientes/:idPersona`; métodos `crearPaciente(datos, contexto)`, `obtenerPaciente(idPersona, contexto)` y `actualizarPaciente(idPersona, datos, contexto)`.
- La entidad de salida incluye solo `idPersona`, campos demográficos permitidos y `fechaCreacion`/`fechaActualizacion`; no devuelve `idOrganizacion` ni datos clínicos.

- [ ] **Paso 1: escribir pruebas del servicio para crear, consultar y actualizar ficha, rechazar nombres/apellidos vacíos o nulos, identificación incompleta, campos protegidos (`idPersona`, `idOrganizacion`), y comprobar que un fallo de auditoría revierta la transacción.**
- [ ] **Paso 2: ejecutar las pruebas y confirmar fallos esperados por servicios y rutas faltantes.** Ejecutar `node --import tsx --test pruebas/pacientes/servicio-pacientes.test.ts`.
- [ ] **Paso 3: implementar DTO con allowlist y validación de tipos, longitudes, fecha, tipo de identificación y correo.** `nombres`/`apellidos` serán obligatorios, recortados y no vacíos; identificación será `cedula`, `pasaporte` u `otro`, con tipo y número presentes juntos; DTO de actualización permite cambios parciales, nunca campos internos.
- [ ] **Paso 4: implementar `ServicioPacientes` para crear, consultar y actualizar usando consultas parametrizadas dentro de una única transacción de organización; registrar auditoría antes del commit.** Traducir colisión del índice de identificación a `409` sin valores sensibles.
- [ ] **Paso 5: implementar el controlador con `@RequiereOrganizacion()` y el permiso correspondiente en cada ruta; usar `ParseUUIDPipe` para `idPersona`, obtener `idSolicitud` de `SolicitudActual()` y pasar `ContextoPaciente` al servicio; registrar el módulo en la aplicación.**
- [ ] **Paso 6: ejecutar las pruebas de ficha y confirmar creación/actualización atómicas y respuestas mínimas.**
- [ ] **Paso 7: ejecutar `npm run probar` y `npm run compilar`; ambas deben finalizar con código 0.**
- [ ] **Paso 8: guardar el avance en un commit `feat: gestionar fichas demograficas de pacientes`.**

### Tarea 5: Búsqueda paginada y aislamiento entre organizaciones

**Archivos:**
- Modificar: `src/pacientes/dto/buscar-pacientes.dto.ts`
- Modificar: `src/pacientes/servicio-pacientes.ts`
- Modificar: `src/pacientes/controlador-pacientes.ts`
- Crear: `pruebas/pacientes/busqueda-pacientes.test.ts`
- Crear: `pruebas/pacientes/aislamiento-organizaciones.test.ts`

**Interfaces:**
- Consume: permisos de lectura, contexto RLS y servicio de auditoría de Task 4.
- Produce: `buscarPacientes(entrada: BuscarPacientesDto, contexto: ContextoPaciente): Promise<PaginaPacientes>`; query obligatorio de 2–100 caracteres, límite predeterminado de 20 y máximo de 50, cursor opaco validado.
- La búsqueda por nombre/apellido es parcial; por tipo y número de identificación es exacta. Orden estable por apellidos, nombres e `idPersona`.

- [ ] **Paso 1: probar búsqueda parcial, identificación exacta, cursor inválido, límite máximo, orden estable y registro de auditoría sin valores consultados.**
- [ ] **Paso 2: ejecutar las pruebas y verificar que fallan antes del método de búsqueda.** Ejecutar `node --import tsx --test pruebas/pacientes/busqueda-pacientes.test.ts`.
- [ ] **Paso 3: implementar normalización y validación del query/cursor; parametrizar filtros y proyectar campos de salida explícitamente.**
- [ ] **Paso 4: probar con una base de integración que dos organizaciones no puedan buscar, consultar ni modificar los pacientes de la otra y que un UUID ajeno responda igual que uno inexistente.**
- [ ] **Paso 5: ejecutar `npm run probar`, `npm run probar:integracion` y `npm run compilar`; todos deben finalizar con código 0.**
- [ ] **Paso 6: guardar el avance en un commit `feat: buscar pacientes con paginacion segura`.**

### Tarea 6: Verificación Docker y guía de uso

**Archivos:**
- Modificar: `README.md`
- Modificar si se requiere: `compose.yaml`, `package.json`
- Pruebas: suite unitaria e integración completa.

**Interfaces:**
- Consume: endpoints finales del módulo y migración `006_evento_auditoria.sql`.
- Produce: instrucciones reproducibles de migración, ejecución y prueba usando exclusivamente base de pruebas con datos ficticios.

- [ ] **Paso 1: aplicar migraciones 001–006 en PostgreSQL Docker de pruebas y confirmar que son repetibles sin perder datos.**
- [ ] **Paso 2: ejecutar pruebas de integración de sesión, permisos, búsqueda, alta, actualización, duplicados, aislamiento RLS y auditoría atómica.**
- [ ] **Paso 3: iniciar la API en Docker y comprobar las cuatro operaciones HTTP con sesión de prueba; comprobar errores `400`, `401`, `403`, `404` y `409` previstos.**
- [ ] **Paso 4: documentar rutas, DTO, roles, configuración de la base de pruebas y comandos npm en español; no documentar ni imprimir secretos reales.**
- [ ] **Paso 5: ejecutar `npm run probar`, `npm run probar:integracion`, `npm run compilar`, `docker compose config --quiet` y `git diff --check`; revisar cada salida.**
- [ ] **Paso 6: guardar la documentación en un commit `docs: documentar modulo de pacientes`.**

## Revisión del plan

- Cada apartado del diseño tiene una tarea: permisos (2), auditoría/RLS (3), operaciones y DTO (4), búsqueda/paginación/aislamiento (5), ejecución y documentación (6).
- Los cinco riesgos de `Review Focus` tienen pruebas asignadas en las tareas 2–5.
- Los identificadores de funciones/contratos usados entre tareas se mantienen consistentes: `RequierePermiso`, `GuardiaPermisos`, `rolTienePermiso`, `ServicioAuditoria.registrarEvento` y los métodos del servicio de pacientes.
- La auditoría no habilita lectura mediante API ni permisos de administración nuevos.
- Los tests HTTP y de base de datos deben usar una base con nombre exacto `historia_clinica_pruebas`; si no está configurada, la suite de integración falla antes de conectarse.
