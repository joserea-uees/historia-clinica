# Diseño: pacientes, permisos y auditoría

**Fecha:** 9 de octubre de 2026  
**Estado:** aprobado en conversación para revisión del documento  
**Alcance:** primera entrega del módulo de pacientes, con autorización por rol y auditoría de operaciones.

## Objetivo

Permitir que personal autorizado de una organización encuentre y mantenga los datos demográficos de sus pacientes. Cada lectura y cambio debe respetar la organización activa, aplicar permisos en el servidor y dejar un registro de auditoría que no contenga valores clínicos ni datos personales innecesarios.

Esta entrega no incluye antecedentes, alergias, diagnósticos, consultas, archivos, identidad externa ni historia clínica longitudinal.

## Estado actual y decisiones

- La tabla `"persona"` ya existe con UUID, datos demográficos, identificador opcional y políticas RLS por organización y usuario.
- La sesión autenticada contiene la organización activa; `GuardiaOrganizacion` comprueba que la membresía siga activa, pero todavía no restringe acciones por rol.
- Los roles actuales son `medico`, `asistente` y `administrador`.
- La base PostgreSQL es la autoridad para el aislamiento entre organizaciones. La API comprobará además la autorización por rol antes de ejecutar la operación.
- Se usará una matriz de permisos fija en el código para el MVP. No se crearán permisos configurables desde la interfaz ni un servicio separado.
- Médico y asistente podrán buscar, crear, consultar y actualizar datos demográficos. Administrador no recibirá acceso automático a datos de pacientes por su rol; podrá operar sobre pacientes solo si también tiene una membresía con rol autorizado. Los permisos clínicos se definirán en el módulo clínico posterior.
- El acceso externo para consultar cédulas queda fuera de esta entrega. La captura manual seguirá disponible.

## Contrato de API

Todas las rutas estarán bajo `/api/v1/pacientes` y requerirán sesión válida, organización activa, membresía vigente y permiso correspondiente.

| Operación | Ruta | Permiso | Resultado |
| --- | --- | --- | --- |
| Buscar | `GET /api/v1/pacientes?buscar=&limite=&cursor=` | `pacientes:leer` | Página de datos resumidos y cursor siguiente opcional |
| Crear | `POST /api/v1/pacientes` | `pacientes:crear` | Paciente creado y representación demográfica |
| Consultar | `GET /api/v1/pacientes/{idPersona}` | `pacientes:leer` | Ficha demográfica dentro de la organización activa |
| Actualizar | `PATCH /api/v1/pacientes/{idPersona}` | `pacientes:actualizar` | Ficha actualizada; organización e identificador interno no son editables |

El cuerpo de creación permitirá: `tipoIdentificacion`, `numeroIdentificacion`, `nombres`, `apellidos`, `fechaNacimiento`, `sexoBiologico`, `telefono` y `correo`. La actualización aceptará los mismos campos demográficos como opcionales. Ningún DTO aceptará `idPersona`, `idOrganizacion`, fechas de auditoría, rol, autor u otros campos internos. La validación global existente rechazará campos desconocidos.

`buscar` será obligatorio, se recortarán espacios y aceptará entre 2 y 100 caracteres. La búsqueda tendrá un límite máximo de página fijo definido en código. Buscará por nombres/apellidos y permitirá coincidencia exacta por tipo y número de identificación. El orden será estable y el cursor opaco y validado evitará saltos o duplicados entre páginas. La respuesta incluirá solo datos demográficos necesarios para identificar al paciente, nunca información clínica.

Las respuestas usarán códigos HTTP convencionales: `400` para entradas inválidas, `401` para sesión ausente o inválida, `403` para permiso u organización no autorizados, `404` cuando el paciente no exista o no sea visible dentro de la organización y `409` para identificación duplicada dentro de la misma organización. No se revelará la existencia de pacientes de otras organizaciones.

## Permisos

La matriz inicial será explícita y de menor privilegio:

| Rol de membresía | Buscar y consultar | Crear | Actualizar |
| --- | --- | --- | --- |
| `medico` | Sí | Sí | Sí |
| `asistente` | Sí | Sí | Sí |
| `administrador` | No por defecto | No por defecto | No por defecto |

Los permisos serán nombres estables en español, por ejemplo `pacientes:leer`, `pacientes:crear` y `pacientes:actualizar`. Un decorador de ruta declarará el permiso requerido y un guard lo verificará en el servidor. El guard obtendrá el rol de la membresía vigente para el usuario y organización de la sesión; no confiará en el cuerpo, query, cabeceras ni rol enviado por el cliente. La política RLS seguirá activa como segunda barrera.

Si un usuario pertenece a varias organizaciones con roles distintos, se usará únicamente el rol de su membresía en la organización activa. Una membresía inactiva o inexistente denegará la operación.

## Auditoría

Se añadirá una tabla `"eventoAuditoria"` con nombres de columnas en español camelCase y como mínimo: `idEventoAuditoria`, `idOrganizacion`, `idUsuario`, `idPersona` (nullable para búsquedas), `accion`, `idSolicitud` y `fechaEvento`.

Acciones iniciales: búsqueda de pacientes, consulta de ficha, creación y actualización. Se registrarán eventos exitosos; los intentos denegados podrán registrarse sin datos personales si pueden asociarse con seguridad al usuario y organización autenticados. No se incluirán nombres, cédulas, correos, teléfonos, contenido clínico, contraseñas, cookies ni valores anteriores/nuevos. La acción y, si se requiere, una lista permitida de nombres de campos modificados serán los únicos detalles de la operación.

La fila de auditoría de una creación o actualización se insertará en la misma transacción que el cambio de paciente: si falla la auditoría, también falla el cambio. Las lecturas autorizadas escribirán su evento dentro de la transacción de lectura. La tabla aplicará RLS por organización y membresía. El rol runtime podrá insertar eventos, pero no consultarlos, actualizarlos ni eliminarlos. Esta entrega no agregará una ruta pública para consultar auditoría.

## Persistencia y límites de seguridad

- Todas las operaciones de pacientes usarán `ServicioBaseDatos.conTransaccionDeOrganizacion` para fijar `app.idUsuario` y `app.idOrganizacion` con alcance local a la transacción.
- La organización se obtendrá de la sesión del servidor, nunca del DTO.
- Las consultas SQL serán parametrizadas y la ordenación/filtros se construirán desde opciones permitidas, no desde fragmentos arbitrarios del cliente.
- Se mantendrán unicidad de identificación por organización y RLS existentes. Un error de índice duplicado se traducirá a `409` sin devolver valores sensibles.
- El detalle y la lista se proyectarán explícitamente; no se serializarán filas crudas de PostgreSQL.
- Los logs operativos no contendrán cuerpos de petición ni valores demográficos. La correlación usará `idSolicitud`.
- Esta entrega no cifra campos a nivel de aplicación. El diseño actual conserva la cédula en PostgreSQL; el cifrado y la estrategia de búsqueda sensible siguen siendo trabajo de seguridad previo al uso de datos reales.

## Pruebas y criterios de salida

La entrega estará lista cuando:

1. Médico y asistente puedan ejecutar las operaciones permitidas; administrador sin rol autorizado reciba `403`.
2. Sesión ausente, membresía inactiva u organización no seleccionada impida el acceso.
3. Una organización no pueda buscar, consultar, actualizar ni inferir la existencia de pacientes de otra.
4. Campos protegidos o desconocidos sean rechazados y nunca permitan cambiar organización, autor o fechas internas.
5. Identificación duplicada en una misma organización devuelva `409`; el mismo identificador en otra organización no revele datos entre organizaciones.
6. Búsqueda y paginación respeten validación, límite máximo, orden estable y proyección mínima.
7. Creación y actualización escriban paciente y evento de auditoría atómicamente; un fallo de auditoría revierta el cambio.
8. La tabla de auditoría no permita al rol runtime actualizar ni eliminar eventos y su RLS impida lectura cruzada entre organizaciones.
9. Las respuestas y logs de auditoría no incluyan valores clínicos o datos personales ajenos al propósito del endpoint.
10. El backend compile, las migraciones apliquen sobre PostgreSQL en Docker y los endpoints funcionen con una sesión de prueba.

Las pruebas usarán datos ficticios. No se habilitará este módulo para datos reales hasta completar cifrado y gestión de claves, auditoría operativa, revisión legal/clínica, respaldos y el resto de controles pendientes del plan maestro.

## Fuera de alcance

- Historia clínica, antecedentes, alergias, problemas, diagnósticos, medicación, consultas, resultados y documentos.
- Administrar membresías o cambiar roles desde la API.
- Roles personalizados, permisos editables, MFA o flujos de recuperación de cuenta.
- Fusión automática de pacientes o compartición de registros entre organizaciones.
- Integración con SRI, Registro Civil u otro proveedor de identidad.
- Cifrado de campo, exportación, eliminación legal, firma electrónica y publicación de OpenAPI completa.
