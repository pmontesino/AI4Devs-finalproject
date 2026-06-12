> Prompts principales utilizados durante la creación del proyecto, organizados por fase del ciclo de vida. Máximo 3 por sección. Se incluye una nota de cómo se guió al asistente en cada caso.

## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:**
> "Con la adopción de la IA en el ciclo de desarrollo de software (SDLC) ha surgido la necesidad de contar con una aplicación que permita medir y dar visibilidad del uso de estas herramientas. Actualmente no hay forma de medir el uso de la IA en el SDLC: solo conocemos el número de tokens que consume cada usuario en Claude, pero no podemos determinar en qué proyectos ni tareas se usan. Tampoco disponemos de series temporales, estacionalidad ni segmentación por tipo de actividad. El objetivo es empezar a medir cómo y en qué se usa la IA para estimar si es rentable y optimizar su uso. Actúa como product manager senior y, a partir de este contexto, genera el PRD inicial del producto usando la plantilla disponible en `docs/prd.md`. Incluye: objetivo del producto, perfiles de usuario, alcance y fuera de alcance."

> _Nota: se proporcionó el contexto del problema de forma estructurada antes de pedir la generación del artefacto. El asistente tenía acceso a la plantilla vacía del PRD. Se optó por una estrategia iterativa — construir el PRD por secciones en mensajes sucesivos — en lugar de un único prompt monolítico, lo que permitió validar cada bloque antes de avanzar al siguiente._

---

**Prompt 2:**
> "Actúa como analista funcional senior. A partir del contexto del producto ya definido, amplía el PRD con los siguientes módulos: (1) Servidor MCP para registro automático de interacciones con Claude Code; (2) Gestión de la estructura organizativa: desarrolladores, equipos con un único Team Manager por equipo, proyectos con un único Jefe de Proyecto que puede ser desarrollador o team manager; (3) Dashboards de analítica: consumo de tokens por persona, equipo y proyecto; (4) Catálogo de tipos de tarea para segmentar el uso de la IA, incluyendo qué tareas gastan más tokens, qué equipos en qué tipo de tarea, y el gasto por proyecto. Para cada módulo genera las historias de usuario en formato INVEST y los casos de uso con criterios de aceptación en formato BDD."

> _Nota: prompt de expansión de alcance con las restricciones de cardinalidad explícitas (1 TM/equipo, 1 JP/proyecto) y los requisitos de analítica. Asignar el rol de "analista funcional senior" orientó al asistente a producir HUs bien estructuradas en lugar de listas de funcionalidades. El PRD se actualizó preservando las secciones ya validadas._

---

**Prompt 3:**
> "Refina la regla de negocio de clasificación de tareas: el tipo de tarea debe inferirse automáticamente del skill o agente invocado en Claude Code (por ejemplo, `/sdd:specify` corresponde a una tarea de especificación). Esta asociación entre identificador de skill y tipo de tarea debe ser configurable por el Administrador al crear o editar un tipo. Solo debe preguntarse al desarrollador si no se detecta ningún skill reconocido en la sesión. Actualiza las HUs, reglas de negocio, casos de uso y el diseño funcional del MCP y de la pantalla de gestión de tipos de tarea."

> _Nota: prompt de refinamiento quirúrgico de una regla de negocio existente. Se especificaron exactamente los artefactos a modificar para evitar que el asistente reescribiera secciones ya validadas. El resultado fue la introducción de HU02b, RN-010 y la entidad `SKILL_MAPPING` en el modelo._

---

## 2. Arquitectura del Sistema

**Prompt 1:**
> "Actúa como arquitecto de software. Para el proyecto DevAI Tracker (API REST .NET 10, SPA Angular, MCP Server TypeScript/Node.js, PostgreSQL) se está evaluando incluir Grafana como herramienta de visualización de dashboards. Analiza la viabilidad considerando: (1) compatibilidad con la estrategia de autenticación basada en JWT propio sin SSO, (2) impacto en la experiencia de usuario al combinar dos interfaces distintas, (3) complejidad de despliegue y mantenimiento adicional. Propón alternativas si las hubiera, evalúa los tradeoffs de cada una y haz una recomendación justificada."

> _Nota: se consultó al asistente antes de tomar la decisión tecnológica, proporcionándole el contexto completo de las restricciones (auth básica JWT, sin SSO). El asistente identificó la incompatibilidad entre los sistemas de autenticación y propuso tres opciones con sus tradeoffs, lo que permitió tomar una decisión informada en lugar de descubrirlo durante la implementación._

---

**Prompt 2:**
> "Descartamos Grafana en favor de una solución completamente integrada en Angular. Actualiza el PRD con el stack tecnológico definitivo: .NET 10 para el backend con Clean Architecture, Angular con ngx-echarts para todos los dashboards y pantallas de gestión, PostgreSQL 16 como base de datos y TypeScript/Node.js para el servidor MCP. Añade una sección de stack tecnológico con la justificación de cada elección y actualiza el diagrama de arquitectura en Mermaid para que refleje las tecnologías reales."

> _Nota: prompt de confirmación de decisión con el contexto de la elección ya justificado en el intercambio anterior. Se especificaron todas las tecnologías y se pidió explícitamente la justificación de cada una para que quedara documentada en el PRD._

---

**Prompt 3:**
> "Genera la sección de arquitectura del sistema para el readme del proyecto. Incluye: (1) diagrama de arquitectura en Mermaid que muestre los tres componentes principales —MCP Server, backend .NET y frontend Angular— con sus interacciones y tecnologías; (2) tabla de descripción de componentes con tecnología y responsabilidad de cada uno; (3) estructura de directorios de alto nivel del repositorio con el propósito de cada carpeta principal. El nivel de detalle debe ser técnico pero sin entrar en nombres de clases o métodos de implementación."

> _Nota: prompt de documentación con formato y nivel de detalle explícitos. Separar "qué documentar" (diagrama, componentes, estructura) del "nivel de detalle esperado" (técnico pero no de implementación) evitó que el asistente generara documentación demasiado granular para el readme._

---

## 3. Modelo de datos

**Prompt 1:**
> "Actúa como DBA senior. A partir del PRD del proyecto DevAI Tracker, diseña el modelo de datos relacional que soporte los siguientes requisitos de negocio: (1) un equipo tiene exactamente un Team Manager —restricción de cardinalidad 1:1—; (2) un proyecto tiene exactamente un Jefe de Proyecto que puede ser cualquier usuario activo; (3) los usuarios se identifican por correo corporativo único e inmutable; (4) las interacciones registran únicamente metadatos de sesión de Claude Code sin almacenar contenido de prompts ni código generado. Genera el diagrama ERD en formato Mermaid con claves primarias, foráneas, restricciones UNIQUE y NOT NULL relevantes para cada entidad."

> _Nota: las restricciones de cardinalidad del negocio (RN-002, RN-003 del PRD) se trasladaron directamente al prompt para que el asistente las expresara como restricciones de integridad en el modelo (`team_manager_id NOT NULL`, `UNIQUE` en `skill_name`). Asignar el rol de DBA orientó la respuesta hacia decisiones de diseño de BD en lugar de simplemente listar tablas._

---

**Prompt 2:**
> "La inferencia de tipo de tarea por skill introduce una nueva relación en el modelo: cada tipo de tarea puede tener asociados uno o varios identificadores de skill de Claude Code, y un mismo skill no puede apuntar a más de un tipo activo simultáneamente. Incorpora esta relación al modelo de datos con las restricciones de integridad apropiadas y actualiza el diagrama ERD."

> _Nota: prompt de evolución incremental del modelo. Al plantear la restricción de negocio ("un skill no puede apuntar a más de un tipo activo") el asistente determinó que era necesaria una tabla de asociación independiente `SKILL_MAPPING` con `UNIQUE` en `skill_name`, en lugar de un campo array en `TASK_TYPE`._

---

**Prompt 3:**
> "Añade al modelo una tabla `TOKEN_RATE` que permita calcular el coste estimado histórico de cada interacción usando la tarifa vigente en el momento en que ocurrió, no la tarifa actual. Define también los índices necesarios en la tabla `INTERACTION` para optimizar las consultas de los dashboards: agrupaciones por usuario, proyecto y tipo de tarea con filtros de rango temporal."

> _Nota: prompt orientado a requisitos no funcionales de rendimiento. Especificar el patrón de consulta esperado ("agrupaciones con filtros temporales") permitió al asistente proponer los índices compuestos `(user_id, occurred_at)`, `(project_id, occurred_at)` y `(task_type_id, occurred_at)` de forma razonada._

---

## 4. Especificación de la API

**Prompt 1:**
> "Diseña la especificación de los tres endpoints más representativos de la API REST del proyecto en formato OpenAPI simplificado. Los endpoints deben cubrir: (1) autenticación con soporte para primer acceso —usuario sin contraseña— y para el flujo post-reset de contraseña por administrador; (2) registro de interacciones desde el MCP Server, autenticado con service token personal independiente del JWT de sesión web; (3) consulta de métricas de consumo con agrupación configurable por persona/equipo/proyecto y filtrado automático de scope según el rol del usuario autenticado. Para cada endpoint incluye método HTTP, ruta, cabeceras, request body, y todos los códigos de respuesta posibles con su payload."

> _Nota: se eligieron los tres endpoints que representan los tres flujos críticos del sistema (auth, ingesta, analítica) en lugar de documentar todos los endpoints CRUD. Especificar los casos edge en el prompt (primer acceso, service token independiente, filtrado por scope) garantizó que el contrato de la API reflejara las reglas de negocio definidas en el PRD._

---

**Prompt 2:**
> "El modelo de autenticación del proyecto debe usar autenticación básica por email y contraseña, sin SSO ni federación de identidad. Define el flujo completo para tres escenarios: (1) primer acceso: el administrador crea el usuario con email pero sin contraseña, el usuario la establece al entrar por primera vez; (2) acceso normal con credenciales establecidas; (3) recuperación: el administrador resetea la contraseña, lo que fuerza al usuario a crear una nueva en su próximo acceso sin que el administrador conozca la contraseña en ningún momento. Actualiza el PRD con las historias de usuario, reglas de negocio, requisitos de seguridad y diseño funcional de la pantalla de login."

> _Nota: prompt de redefinición de un módulo completo. Se describieron los tres escenarios exactos en lugar de dejar que el asistente los infiriera. El resultado fue la actualización coordinada de HUs, RNs, CUs, requisitos de seguridad (bcrypt, JWT) y el diseño funcional del CU0003 y CU0018._

---

**Prompt 3:**
> "Define el mecanismo de autenticación del MCP Server frente al backend. El MCP debe identificarse con un token de servicio personal por desarrollador —no el JWT de sesión web— que sea revocable individualmente desde la plataforma sin afectar al resto de usuarios. Documenta el flujo de autenticación del endpoint `POST /api/interactions`, los escenarios de error relevantes y cómo se almacena y valida el token de servicio en el backend."

> _Nota: prompt de diseño de seguridad para un caso de uso específico. Separar la autenticación del MCP de la del usuario web fue una decisión deliberada para no exponer el JWT de sesión fuera del navegador. El prompt forzó al asistente a pensar en los mecanismos de revocación antes de proponer el almacenamiento._

---

## 5. Historias de usuario

**Prompt 1:**
> "Actúa como tech lead. Basándote en los documentos de formación disponibles en la carpeta `docs/` (buenas prácticas de PRD, gestión de producto y user stories), genera un fichero `CLAUDE.md` con las directrices para el agente de IA del proyecto. Las directrices deben estar organizadas por actividad del SDLC, ser concisas para optimizar el uso de la ventana de contexto, y cubrir: formato INVEST para user stories, criterios de aceptación en BDD Given/When/Then con máximo 5 AC por historia, estructura y componentes de tickets de trabajo, y el flujo PRD → user stories → tickets como input para agentes de coding."

> _Nota: crear `CLAUDE.md` antes de generar las historias de usuario hizo que el asistente aplicara las buenas prácticas del curso de forma consistente en todos los artefactos posteriores sin necesidad de repetirlas en cada prompt. Esta es una técnica de "prompt reutilizable" que ahorra contexto en sesiones largas._

---

**Prompt 2:**
> "A partir del PRD del proyecto DevAI Tracker, genera las historias de usuario siguiendo los criterios INVEST definidos en `CLAUDE.md`. Para cada historia incluye: identificador, título descriptivo, formato estándar 'Como [rol], quiero [acción], para [beneficio]', prioridad MoSCoW, cobertura (MVP/Fase 2) y evaluación INVEST. Cubre los módulos de: registro MCP, dashboards de consumo, dashboards por tipo de tarea y gestión de la estructura organizativa."

> _Nota: el prompt referencia explícitamente las directrices de `CLAUDE.md` en lugar de repetirlas. Listar los módulos a cubrir evitó que el asistente priorizara unos sobre otros o dejara módulos sin historias._

---

**Prompt 3:**
> "La historia HU02 debe dividirse: (1) HU02 — el tipo de tarea se infiere automáticamente del skill invocado en Claude Code, sin intervención del desarrollador; (2) HU02b — solo cuando no se detecte ningún skill reconocido, el MCP pregunta al desarrollador qué tipo de tarea está realizando. Actualiza ambas historias con sus criterios de aceptación BDD y propaga el cambio a las reglas de negocio y casos de uso afectados del PRD."

> _Nota: prompt de división de historia (story splitting). Separar la inferencia automática de la selección manual en dos historias independientes mejora el cumplimiento del criterio S (Small) de INVEST y permite implementarlas y testarlas de forma independiente._

---

## 6. Tickets de trabajo

**Prompt 1:**
> "Genera tres tickets de trabajo representativos del proyecto DevAI Tracker para documentarlos en el readme: (1) ticket de backend: endpoint `POST /api/interactions` con lógica de resolución de tipo de tarea por skill y cálculo de coste estimado; (2) ticket de frontend: componente de dashboard de consumo por equipo con ngx-echarts, filtros de dimensión y rango de fechas, y filtrado de scope por rol; (3) ticket de base de datos: migración inicial con el esquema completo, índices de rendimiento y seed de datos base. Para cada ticket incluye: título, tipo, descripción funcional, criterios de aceptación y estimación en story points. Nivel funcional, sin especificar nombres de clases ni métodos."

> _Nota: se especificaron los tres ejes requeridos (backend/frontend/BD) y el nivel de detalle esperado ("funcional, sin nombres de clases") en el mismo prompt. Esto evitó una iteración adicional de corrección de nivel de detalle._

---

**Prompt 2:**
> "Usando como referencia la plantilla de documento funcional del proyecto (Confluence página 19333121), genera ejemplos representativos para las secciones vacías del PRD: historias de usuario con criterios BDD, reglas de negocio, tabla de casos de uso y el diseño funcional detallado de al menos un caso de uso con su tabla de campos, flujo principal, validaciones y criterios de aceptación. Los ejemplos deben ser coherentes con el dominio del proyecto: plataforma de analítica de uso de IA en el SDLC."

> _Nota: anclar el prompt a la plantilla de Confluence garantizó consistencia de formato entre los ejemplos generados y la estructura esperada por el equipo. Especificar el dominio del proyecto ("analítica de uso de IA en el SDLC") evitó ejemplos genéricos desconectados del contexto real._

---

**Prompt 3:**
> "Revisa los tickets de trabajo generados y valida que cada uno cumple los componentes mínimos definidos en las directrices del proyecto: título descriptivo, descripción con propósito y detalles específicos, criterios de aceptación medibles, prioridad MoSCoW y estimación en story points. Ajusta los que no los cumplan y asegúrate de que los criterios de aceptación están redactados de forma que puedan verificarse objetivamente."

> _Nota: prompt de revisión de calidad que delega en el asistente la validación de sus propios artefactos contra una checklist definida. Esta técnica de "auto-evaluación guiada" es más efectiva que pedir correcciones genéricas._

---

## 7. Pull Requests

**Prompt 1:**
> "Define la estrategia de branching y el flujo de Pull Requests para el proyecto DevAI Tracker. El repositorio usa `main` como rama principal. Propón una convención de nombrado de ramas alineada con las fases del proyecto (infraestructura base, MCP + backend, dashboards) y describe el alcance y los criterios de aceptación de las tres PRs principales que estructurarán el desarrollo del MVP."

> _Nota: estructurar el desarrollo en tres PRs correspondientes a las fases del PRD (Fase 0, Fase 1 MVP, Fase 2) facilita la revisión incremental del código y mantiene la trazabilidad entre los artefactos de planificación y los cambios en el repositorio._

---

**Prompt 2:**
> "Genera las descripciones de las tres Pull Requests principales del proyecto para documentarlas en el readme. Para cada PR incluye: título en formato convencional (feat/fix/chore), rama origen → destino, descripción del alcance de los cambios, tecnologías y módulos involucrados, y criterios de aceptación a verificar antes del merge. Las PRs deben cubrir: (1) setup de infraestructura y esquema de BD, (2) MCP Server y endpoint de registro de interacciones, (3) dashboards de analítica con Angular y ngx-echarts."

> _Nota: especificar el formato del título (conventional commits) y los campos de cada PR alinea la documentación del readme con las convenciones de desarrollo del proyecto. Las tres PRs se corresponden con los tres hitos verificables de las fases de implementación del PRD._

---

**Prompt 3:**
> "Para el flujo de revisión de PRs del proyecto, define qué aspectos debe verificar el revisor en cada una de las tres PRs principales: qué tests deben pasar, qué reglas de negocio del PRD deben estar cubiertas, y qué criterios de calidad de código (seguridad, rendimiento) son relevantes para cada fase. El objetivo es tener una checklist de revisión específica por PR, no genérica."

> _Nota: las checklists de revisión específicas por PR —en lugar de una checklist genérica— reducen el tiempo de revisión y garantizan que los criterios de aceptación del PRD se verifican antes del merge, cerrando el ciclo entre la especificación funcional y la implementación._
