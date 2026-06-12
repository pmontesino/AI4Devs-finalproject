## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**
Pedro Javier Montesino Delgado

### **0.2. Nombre del proyecto:**
DevAI Tracker

### **0.3. Descripción breve del proyecto:**
Plataforma web que registra automáticamente el uso de Claude Code por parte de los equipos de desarrollo mediante un servidor MCP, y expone los datos en dashboards de analítica. Permite conocer quién usa la IA, en qué proyecto, en qué tipo de tarea y cuánto cuesta.

### **0.4. URL del proyecto:**

> _Pendiente de despliegue._

### 0.5. URL o archivo comprimido del repositorio

> https://github.com/PedroMontesino/AI4Devs-finalproject — rama `feature-entrega1-PJM`

---

## 1. Descripción general del producto

### **1.1. Objetivo:**

DevAI Tracker resuelve la imposibilidad de medir el uso de herramientas de IA dentro del SDLC. Los equipos solo conocen el número total de tokens consumidos por usuario, sin trazabilidad a proyectos, equipos ni tipos de actividad.

La plataforma aporta visibilidad completa del gasto en IA: **quién** la usa, **en qué proyecto**, **en qué tipo de tarea** y **cuánto cuesta**. Va dirigida a analistas, team managers, jefes de proyecto y administradores de equipos de desarrollo que trabajan con Claude Code.

### **1.2. Características y funcionalidades principales:**

| # | Funcionalidad | Descripción |
|---|---|---|
| 1 | **Registro automático vía MCP** | Servidor MCP instalable con un comando que captura los metadatos de cada sesión de Claude Code (tokens in/out, modelo, duración) sin almacenar el contenido de los prompts. |
| 2 | **Inferencia de tipo de tarea por skill** | El MCP detecta el skill/agente invocado (`/sdd:specify`, `/sdd:implement`…) y asigna automáticamente el tipo de tarea. Solo pregunta al desarrollador si no hay skill reconocido. |
| 3 | **Dashboard de consumo** | Visualización de tokens y coste estimado (€) por persona, equipo y proyecto, con filtros de rango de fechas. |
| 4 | **Dashboard por tipo de tarea** | Ranking de tipos de tarea por consumo; filtrado cruzado por equipo y por proyecto para identificar qué actividades generan más gasto de IA. |
| 5 | **Gestión de la estructura organizativa** | CRUD de desarrolladores, equipos (con Team Manager único), proyectos (con Jefe de Proyecto único) y catálogo de tipos de tarea con mapeo de skills. |
| 6 | **Autenticación básica** | Login por email + contraseña con flujo de primer acceso y reset de contraseña por Administrador. |

### **1.3. Diseño y experiencia de usuario:**

> _Pendiente — se incluirán capturas y videotutorial tras la implementación._

Flujo principal del desarrollador:
1. Instala el MCP con `npx devai-tracker-mcp --token <token-personal>`.
2. Trabaja en Claude Code con normalidad; el MCP clasifica las sesiones automáticamente por el skill invocado.
3. Si no se usa ningún skill reconocido, el MCP muestra un selector de tipo de tarea antes de iniciar la sesión.

Flujo principal del analista / team manager:
1. Accede a la aplicación web con su correo y contraseña.
2. Selecciona dimensión (persona / equipo / proyecto) y rango de fechas.
3. Visualiza los dashboards de consumo y por tipo de tarea.

### **1.4. Instrucciones de instalación:**

> _Pendiente de implementación. Se documentarán los pasos exactos con la Fase 1._

Stack necesario: .NET 10 SDK · Node.js 20+ · Angular CLI · Docker (para PostgreSQL).

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

```mermaid
flowchart TB
    subgraph Dev ["Entorno del desarrollador"]
        A[Claude Code] -->|hook de sesión| B[MCP Server\nTypeScript / Node.js]
    end

    B -->|POST metadatos de sesión\nservice token| C

    subgraph Backend [".NET 10 — ASP.NET Core"]
        C[API REST]
        C --> D[Lógica de negocio]
        D --> E[(PostgreSQL 16)]
    end

    subgraph Frontend ["Angular"]
        F[Dashboard de consumo\nngx-echarts]
        G[Dashboard por tipo de tarea\nngx-echarts]
        H[Gestión: Devs / Equipos\nProyectos / Tipos de tarea]
        I[Login / Auth]
    end

    F & G & H & I -->|HTTP + JWT| C
    J[Usuario — navegador] --> I
```

La aplicación sigue una arquitectura de tres capas desacopladas:

- **MCP Server**: captura eventos de Claude Code y los envía al backend de forma asíncrona. No bloquea el flujo de trabajo del desarrollador.
- **Backend .NET 10**: API REST con lógica de negocio, autenticación JWT y acceso a datos vía Entity Framework Core.
- **Frontend Angular**: SPA con módulos independientes para dashboards (ngx-echarts) y gestión. La autorización RBAC se aplica tanto en el backend (scope de datos) como en el frontend (visibilidad de opciones).

### **2.2. Descripción de componentes principales:**

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| **MCP Server** | TypeScript / Node.js | Detecta el skill activo, consulta el mapeo en caché local y envía los metadatos al backend al cerrar cada sesión. |
| **API REST** | ASP.NET Core .NET 10 | Autenticación, registro de interacciones, consultas de analítica y gestión de entidades. Autorización por rol en cada endpoint. |
| **Base de datos** | PostgreSQL 16 | Almacena usuarios, equipos, proyectos, tipos de tarea, mappings de skills, interacciones y tarifas de tokens. |
| **Frontend** | Angular + ngx-echarts | Dashboards interactivos y pantallas de gestión. El interceptor HTTP adjunta el JWT a cada petición. |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

```
devai-tracker/
├── backend/        # API REST .NET 10 (Clean Architecture)
├── frontend/       # SPA Angular con módulos de dashboard y gestión
├── mcp-server/     # Servidor MCP TypeScript/Node.js
├── docs/
│   └── prd.md      # Documento funcional completo
├── docker-compose.yml
├── readme.md
└── prompts.md
```

### **2.4. Infraestructura y despliegue**

> _Pendiente de definición. Se desplegará con Docker en la Fase 2._

En desarrollo local: Docker Compose levanta PostgreSQL; backend y frontend corren en modo local para hot-reload.

### **2.5. Seguridad**

| Práctica | Descripción |
|---|---|
| **Contraseñas** | Hasheadas con bcrypt (coste ≥ 12). Nunca se almacenan ni transmiten en texto plano. |
| **Sesiones** | JWT con expiración de 8 horas. Sin "recordarme". |
| **Control de acceso** | RBAC por rol: las queries de analítica filtran los datos según el scope del usuario (equipo, proyecto o global). |
| **Sin contenido de prompts** | El MCP solo envía metadatos numéricos. No existe ningún campo de contenido en el modelo de interacción. |
| **Tokens MCP** | Los tokens de servicio del MCP son personales y revocables individualmente desde la plataforma. |

### **2.6. Tests**

> _Pendiente de implementación._

Se contempla: tests unitarios de la lógica de negocio (resolución de tipo de tarea, cálculo de coste, reglas de unicidad TM/JP), tests de integración de los endpoints principales y tests de componente Angular para los módulos de login y dashboard.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

```mermaid
erDiagram
    USER {
        uuid id PK
        varchar email UK "NOT NULL"
        varchar name "NOT NULL"
        varchar password_hash
        boolean password_expired "DEFAULT false"
        varchar status "DEFAULT active"
        timestamp created_at
    }
    ROLE {
        int id PK
        varchar name UK "NOT NULL"
    }
    USER_ROLE {
        uuid user_id FK
        int role_id FK
    }
    TEAM {
        uuid id PK
        varchar name "NOT NULL"
        uuid team_manager_id FK "NOT NULL"
        timestamp created_at
    }
    TEAM_MEMBER {
        uuid team_id FK
        uuid user_id FK
    }
    PROJECT {
        uuid id PK
        varchar name "NOT NULL"
        uuid project_manager_id FK "NOT NULL"
        varchar status "DEFAULT active"
        timestamp created_at
    }
    PROJECT_TEAM {
        uuid project_id FK
        uuid team_id FK
    }
    TASK_TYPE {
        uuid id PK
        varchar name UK "NOT NULL"
        text description
        varchar status "DEFAULT active"
        timestamp created_at
    }
    SKILL_MAPPING {
        uuid id PK
        uuid task_type_id FK "NOT NULL"
        varchar skill_name UK "NOT NULL"
    }
    INTERACTION {
        uuid id PK
        uuid user_id FK "NOT NULL"
        uuid project_id FK "NOT NULL"
        uuid task_type_id FK "NOT NULL"
        varchar skill_used
        varchar model "NOT NULL"
        int tokens_input "NOT NULL"
        int tokens_output "NOT NULL"
        int duration_seconds
        timestamp occurred_at "NOT NULL"
    }
    TOKEN_RATE {
        uuid id PK
        varchar model_name "NOT NULL"
        decimal rate_input_per_1k "NOT NULL"
        decimal rate_output_per_1k "NOT NULL"
        date valid_from "NOT NULL"
        date valid_to
    }

    USER ||--o{ USER_ROLE : "tiene"
    ROLE ||--o{ USER_ROLE : "asignado a"
    USER ||--o{ TEAM : "gestiona como TM"
    USER ||--o{ PROJECT : "gestiona como JP"
    USER ||--o{ TEAM_MEMBER : "pertenece a"
    TEAM ||--o{ TEAM_MEMBER : "contiene"
    TEAM ||--o{ PROJECT_TEAM : "participa en"
    PROJECT ||--o{ PROJECT_TEAM : "tiene"
    TASK_TYPE ||--o{ SKILL_MAPPING : "mapeada desde"
    INTERACTION }o--|| USER : "generada por"
    INTERACTION }o--|| PROJECT : "en"
    INTERACTION }o--|| TASK_TYPE : "de tipo"
```

### **3.2. Descripción de entidades principales:**

**USER** — Cualquier persona con acceso a la plataforma. `email` es el identificador único e inmutable. `password_hash` es null hasta el primer acceso. `password_expired = true` indica que el admin ha reseteado la contraseña y el usuario debe crear una nueva en el próximo login.

**TEAM / TEAM_MEMBER** — Un equipo tiene exactamente un `team_manager_id` (NOT NULL). La relación con usuarios es N:M vía `TEAM_MEMBER`.

**PROJECT / PROJECT_TEAM** — Un proyecto tiene exactamente un `project_manager_id` (NOT NULL), que puede ser cualquier usuario activo. Puede tener varios equipos asociados vía `PROJECT_TEAM`.

**TASK_TYPE / SKILL_MAPPING** — Catálogo de categorías de actividad. `SKILL_MAPPING` almacena los identificadores de skills de Claude Code (`sdd:specify`, `sdd:implement`…) asociados a cada tipo. `skill_name` es UNIQUE para garantizar que un skill no apunte a dos tipos distintos.

**INTERACTION** — Unidad de registro. Se crea al cierre de cada sesión de Claude Code. `skill_used` recoge el skill detectado (null si el usuario lo seleccionó manualmente). Índices en `(user_id, occurred_at)`, `(project_id, occurred_at)` y `(task_type_id, occurred_at)` para las queries de dashboard.

**TOKEN_RATE** — Tarifa por modelo y período. Permite calcular el coste estimado histórico con la tarifa vigente en el momento de cada interacción.

---

## 4. Especificación de la API

### `POST /api/auth/login`

Autentica al usuario. Si tiene `password_hash` null o `password_expired = true`, devuelve `password_setup_required` en lugar del JWT.

```yaml
Request:
  { "email": "dev@empresa.com", "password": "miContraseña" }

Responses:
  200 — login exitoso:
    { "token": "eyJ...", "expiresAt": "2026-06-12T20:00:00Z",
      "user": { "name": "Ana García", "roles": ["Developer"] } }

  200 — primer acceso o contraseña reseteada:
    { "status": "password_setup_required", "setupToken": "one-time-token" }

  401 — credenciales incorrectas
  403 — cuenta desactivada
  404 — email no registrado
```

---

### `POST /api/interactions`

Registrado exclusivamente por el MCP Server con su token de servicio. Resuelve el tipo de tarea por skill y calcula el coste estimado.

```yaml
Authorization: Bearer <service-token>

Request:
  {
    "projectId": "uuid",
    "skillUsed": "sdd:specify",
    "taskTypeId": null,
    "model": "claude-sonnet-4-6",
    "tokensInput": 4821,
    "tokensOutput": 1203,
    "durationSeconds": 347,
    "occurredAt": "2026-06-12T10:15:00Z"
  }

Responses:
  201 — creado:
    { "id": "uuid", "taskTypeResolved": "Especificación",
      "estimatedCostEur": 0.0124 }
  400 — payload inválido
  401 — token de servicio inválido
```

---

### `GET /api/analytics/consumption`

Devuelve el consumo agregado. El scope de datos se aplica automáticamente según el rol del JWT.

```yaml
Authorization: Bearer <jwt>
Query params: groupBy=team&from=2026-05-01&to=2026-06-12

Response 200:
  {
    "period": { "from": "2026-05-01", "to": "2026-06-12" },
    "groupBy": "team",
    "items": [
      { "label": "Backend", "tokensInput": 284000, "tokensOutput": 71000,
        "totalTokens": 355000, "estimatedCostEur": 4.26, "interactionCount": 142 }
    ]
  }

  400 — groupBy inválido o rango > 12 meses
  403 — scope fuera del rol del usuario
```

---

## 5. Historias de Usuario

**Historia de Usuario 1**

> **Como** Desarrollador, **quiero** que mis interacciones con Claude Code se registren automáticamente al cerrar cada sesión, **para** no tener que documentarlas manualmente.
>
> - **Dado** que el MCP está instalado y activo, **cuando** el desarrollador cierra una sesión de Claude Code, **entonces** aparece un nuevo registro en la BD con tokens, modelo, proyecto y tipo de tarea en menos de 2 segundos.
> - **Dado** que el desarrollador invoca `/sdd:specify`, **cuando** la sesión se cierra, **entonces** el tipo de tarea se asigna automáticamente como "Especificación" sin ningún prompt al usuario.
> - **Dado** que la API no está disponible al cerrar la sesión, **cuando** el MCP intenta enviar los datos, **entonces** los almacena localmente y los reenvía en la próxima sesión.

---

**Historia de Usuario 2**

> **Como** Analista, **quiero** ver el consumo de tokens y coste estimado por persona, equipo y proyecto, **para** identificar patrones de adopción y gestionar el presupuesto de IA.
>
> - **Dado** que el Analista accede al dashboard sin filtros, **cuando** selecciona "Por equipo" y el mes en curso, **entonces** ve todos los equipos ordenados por tokens consumidos en menos de 3 segundos.
> - **Dado** que el Team Manager accede al dashboard, **cuando** selecciona "Por persona", **entonces** solo ve a los miembros de su equipo.
> - **Dado** que no hay datos en el rango seleccionado, **cuando** el dashboard carga, **entonces** muestra "Sin datos para el período seleccionado" sin errores.

---

**Historia de Usuario 3**

> **Como** Administrador, **quiero** gestionar los tipos de tarea y asociar a cada uno los skills de Claude Code que lo representan, **para** que el MCP clasifique las sesiones automáticamente.
>
> - **Dado** que el Admin crea el tipo "Especificación" y asocia `sdd:specify` y `sdd:clarify`, **cuando** guarda, **entonces** el MCP clasifica automáticamente esas sesiones como "Especificación".
> - **Dado** que `sdd:implement` ya está asociado a "Implementación", **cuando** el Admin intenta asociarlo a otro tipo, **entonces** el sistema muestra error y no lo permite.
> - **Dado** que un tipo tiene interacciones registradas, **cuando** el Admin lo archiva, **entonces** deja de usarse para nuevas sesiones pero sus datos históricos siguen visibles.

---

## 6. Tickets de Trabajo

**Ticket 1 — Backend**

| Campo | Detalle |
|---|---|
| **Título** | Endpoint POST /api/interactions — registro de sesión MCP |
| **Tipo** | Feature — Backend |
| **Descripción** | Crear el endpoint que recibe los metadatos del MCP Server, resuelve el tipo de tarea (por skill mapeado o por selección manual), calcula el coste estimado con la tarifa vigente y persiste la interacción. Autenticación por service token independiente del JWT de usuario. |
| **Criterios de aceptación** | Payload válido → 201 con `taskTypeResolved` y `estimatedCostEur`. Skill no mapeado → tipo "Sin clasificar". Service token inválido → 401. |
| **Prioridad** | Alta — MVP |
| **Estimación** | 5 puntos |

---

**Ticket 2 — Frontend**

| Campo | Detalle |
|---|---|
| **Título** | Dashboard de consumo por equipo con ngx-echarts |
| **Tipo** | Feature — Frontend |
| **Descripción** | Componente Angular que muestra tokens y coste estimado agrupado por equipo para el período seleccionado. Gráfica de barras horizontales (ngx-echarts) ordenadas descendente + tabla de detalle. El Team Manager solo ve su equipo; el Analista ve todos. Filtros: dimensión y rango de fechas. |
| **Criterios de aceptación** | Carga en < 3 s. Team Manager no ve equipos ajenos. Sin datos muestra mensaje informativo. |
| **Prioridad** | Alta — MVP |
| **Estimación** | 5 puntos |

---

**Ticket 3 — Base de datos**

| Campo | Detalle |
|---|---|
| **Título** | Migración inicial: esquema completo + datos semilla |
| **Tipo** | Tarea técnica — Base de datos |
| **Descripción** | Migración EF Core con todas las entidades del modelo de datos, índices de rendimiento en la tabla `INTERACTION` y seed inicial: roles, tipos de tarea predefinidos con sus skill mappings (`sdd:*`) y usuario administrador con `password_expired = true`. |
| **Criterios de aceptación** | `dotnet ef database update` sin errores. BD creada con tablas, índices y seed. Login con `admin@devai.local` redirige al flujo de primer acceso. |
| **Prioridad** | Alta — MVP |
| **Estimación** | 3 puntos |

---

## 7. Pull Requests

**Pull Request 1**

> **feat: infraestructura base y esquema de BD**
>
> Setup inicial del proyecto: solución .NET 10, proyecto Angular, MCP Server skeleton y Docker Compose con PostgreSQL. Incluye la migración inicial con el esquema completo y seed de datos (roles, tipos de tarea con skill mappings, usuario administrador).

---

**Pull Request 2**

> **feat: MCP Server y endpoint de registro de interacciones**
>
> Implementación del MCP Server en TypeScript (detección de skill, caché de mapeos, reintentos con backoff) y del endpoint `POST /api/interactions` con resolución de tipo de tarea y cálculo de coste estimado. Incluye autenticación por service token.

---

**Pull Request 3**

> **feat: dashboards de consumo y analítica por tipo de tarea**
>
> Dashboards Angular con ngx-echarts: consumo por persona/equipo/proyecto y ranking por tipo de tarea con filtros cruzados. Endpoints de analítica en el backend con filtrado de scope por rol (RBAC). Cada usuario solo ve los datos que le corresponden según su perfil.
