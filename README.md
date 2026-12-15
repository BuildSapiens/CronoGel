# CRONOGEL

### Planificación anual colaborativa

CRONOGEL es una aplicación web para organizar, visualizar y coordinar la planificación anual de un equipo desde un único espacio compartido.

Permite registrar eventos, fechas clave y puntos de seguimiento, consultar la actividad desde diferentes perspectivas y mantener la información sincronizada entre usuarios autorizados.

---

## Visión general

CRONOGEL reúne cuatro perspectivas complementarias de planificación:

| Vista | Función |
|---|---|
| Calendario | Visión anual de los doce meses y sus actividades. |
| Línea de Tiempo | Representación temporal de eventos e hitos. |
| Repositorio | Consulta y gestión de todos los registros. |
| Hitos y Notas | Seguimiento cronológico de fechas clave y mini-hitos. |

## Funcionalidades

- Planificación anual mediante eventos con fechas de inicio y fin.
- Identificación visual de eventos mediante colores y abreviaturas.
- Registro de hitos independientes.
- Mini-hitos asociados a eventos.
- Consulta de actividad por trimestres.
- Búsqueda de registros en el repositorio.
- Sincronización de datos mediante Firebase Firestore.
- Exportación de eventos e hitos en formato JSON.
- Acceso mediante autenticación y verificación de correo.
- Control de permisos según el perfil del usuario.
- Interfaz adaptable a escritorio, tablet y móvil.

## Modelo de colaboración

CRONOGEL utiliza tres perfiles de acceso:

| Perfil | Consultar | Editar | Gestionar miembros |
|---|:---:|:---:|:---:|
| Owner | Sí | Sí | Sí |
| Editor | Sí | Sí | No |
| Viewer | Sí | No | No |

Los permisos se aplican tanto en la interfaz como en las operaciones de datos.

## Arquitectura

- **Interfaz:** aplicación web HTML, CSS y JavaScript.
- **Estilos:** Tailwind CSS.
- **Iconografía:** Font Awesome.
- **Tipografía:** Inter.
- **Autenticación:** Firebase Authentication.
- **Persistencia:** Cloud Firestore.
- **Seguridad:** reglas de acceso de Firestore.
- **Pruebas de seguridad:** Firebase Emulator y `@firebase/rules-unit-testing`.

Firestore constituye la fuente central de datos para eventos e hitos.

## Documentación

La documentación de usuario se encuentra en:

**[Abrir la guía de usuario de CRONOGEL](guia.html)**

La guía explica el acceso, la navegación, las cuatro vistas, la creación de registros, los permisos, la exportación y la resolución de problemas.

## Desarrollo

El repositorio incluye configuración y pruebas de reglas de seguridad de Firestore.

Para ejecutar las pruebas:

```bash
npm install
npm run test:rules
```

Las pruebas utilizan Firestore Emulator. Su resultado no implica por sí mismo que las reglas estén publicadas en el proyecto Firebase de producción.

## Estado del proyecto

CRONOGEL se encuentra en evolución activa.

Las funcionalidades, la documentación y los mecanismos
de seguridad se desarrollan de forma progresiva.

Consulta `PROJECT_STATUS.md` para conocer el estado
técnico, las incidencias conocidas y las próximas tareas.

## Estructura principal

```text
cronogel/
├── index.html
├── guia.html
├── README.md
├── PROJECT_STATUS.md
├── firebase.json
├── firestore.rules
├── firestore/
│   └── tests/
│       └── firestore.rules.test.mjs
├── package.json
└── package-lock.json
```

## Principios del proyecto

- Una única fuente de verdad para los datos compartidos.
- Acceso controlado mediante autenticación y permisos.
- Experiencia coherente entre dispositivos.
- Seguridad aplicada en la capa de datos.
- Documentación versionada junto al código.
- Evolución progresiva sin duplicar funcionalidades.

---

**CRONOGEL · Planificación anual colaborativa**
