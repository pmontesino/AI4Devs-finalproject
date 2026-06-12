# 📝 Tabla de contenido

* [📜 Control de Versiones](#control-de-versiones)
* [🚀 Introducción](#introducción)
* [🔧 Stack Tecnológico](#stack-tecnológico)
* [👤 Perfiles](#perfiles)
* [📖 Historias de Usuario](#historias-de-usuario)
* [⚖️ Reglas de Negocio](#reglas-de-negocio)
* [✅ Requerimientos Funcionales](#requerimientos-funcionales)
* [📊 Métricas de Éxito (KPIs)](#métricas-de-éxito-kpis)
* [🔒 Requerimientos No Funcionales](#requerimientos-no-funcionales)
* [🖥️ Diseño Funcional](#diseño-funcional)
* [🗓️ Fases de Implementación](#fases-de-implementación)
* [📚 Apéndices](#apéndices)

---

# 📜 Control de Versiones

| Revisión | Fecha | Autor | Cambios |
| --- | --- | --- | --- |
| 1.0 | 2026-06-12 | Pedro Montesino | Versión inicial |

| Validación | Fecha | Validador | Observaciones |
| --- | --- | --- | --- |
| 1.0 | 2026-06-12 | Pedro Montesino | Aprobado para desarrollo |

---

# 🚀 Introducción

Con la adopción de la IA en el ciclo de desarrollo de software (SDLC) ha surgido la necesidad de contar con una aplicación que permita medir y dar visibilidad del uso de estas herramientas.

## 📖 Descripción general del proyecto

El proyecto crea una plataforma web que registra automáticamente las interacciones de los desarrolladores con Claude Code mediante un servidor MCP, y expone esos datos en dashboards de analítica. El objetivo es conocer **quién usa la IA, en qué proyecto, en qué tipo de tarea y cuánto cuesta**, con la granularidad suficiente para optimizar su uso y justificar la inversión.

### 🔍 Contexto y problema

> **Situación actual:** No existe forma de medir el uso de la IA en el SDLC. Solo se conoce el número de tokens por usuario en Claude, sin asociación a proyectos, tareas ni equipos. No hay series temporales ni segmentación por tipo de actividad.
>
> **Problema principal:** Imposibilidad de saber en qué se usa la IA dentro del SDLC, qué equipos o tipos de tarea consumen más, y si el gasto es proporcional al valor generado.
>
> **¿Por qué ahora?** Es necesario empezar a medir para estimar rentabilidad, optimizar costes y tomar decisiones informadas sobre la adopción de herramientas de IA.

## 🎯 Alcance del documento

Cubre el registro automático de interacciones vía MCP, la gestión de la estructura organizativa (desarrolladores, equipos, proyectos, tipos de tarea) y los dashboards de analítica de consumo.

## 🚫 Fuera de Alcance

* No se almacena el contenido de los prompts ni el código generado — solo metadatos de uso.
* No se evalúa la calidad del código producido con IA.
* No se integran herramientas de IA distintas a Claude Code en esta versión.
* No se gestiona facturación ni pagos — solo se estima el coste a partir de tokens.
* No se incluye gestión de permisos granulares a nivel de pantalla — se usa RBAC por perfil.
* No se implementa SSO ni autenticación federada en esta versión — se usa autenticación básica por email y contraseña.
* No se usa Grafana ni ninguna herramienta externa de BI — los dashboards se construyen en Angular con ngx-echarts.

## 🗺️ Diagrama de alto nivel del sistema

```mermaid
flowchart TB
    subgraph Dev ["Entorno del desarrollador"]
        A[Claude Code] -->|hook de sesión| B[MCP Server - TypeScript/Node.js]
    end
    B -->|POST metadatos| C[API REST - ASP.NET Core]
    subgraph Backend [".NET 10 Backend"]
        C --> D[Servicio de Registro]
        C --> E[Servicio de Analítica]
        D --> F[(PostgreSQL)]
        E --> F
        C --> G[Auth JWT + bcrypt]
    end
    subgraph Frontend ["Angular - Frontend"]
        H[Dashboards - ngx-echarts]
        I[Pantallas de Gestión]
        J[Login / Auth]
    end
    H & I & J -->|HTTP + JWT| C
    K[Usuario - navegador] --> J
```

---

## 🔧 Stack Tecnológico

| Capa | Tecnología | Justificación |
| --- | --- | --- |
| **Frontend** | Angular (última versión estable) | Framework corporativo maduro, TypeScript nativo, buena integración con librerías de gráficas. |
| **Gráficas** | ngx-echarts (Apache ECharts) | Librería Angular-native con soporte para series temporales, barras apiladas y rankings — cubre todos los dashboards del proyecto sin herramientas externas. |
| **Backend** | ASP.NET Core (.NET 10) | Última versión LTS de .NET; alto rendimiento para APIs REST, ecosistema maduro y tipado fuerte. |
| **ORM** | Entity Framework Core 10 | ORM oficial de .NET; migraciones integradas, soporte completo para PostgreSQL vía Npgsql. |
| **Base de datos** | PostgreSQL (última versión estable) | RDBMS robusto con soporte nativo para series temporales, agregaciones y JSONB si fuera necesario. |
| **Autenticación** | JWT (ASP.NET Core Identity) + bcrypt | Tokens de corta duración (8 h); contraseñas hasheadas con bcrypt (coste ≥ 12). Sin dependencias externas de IdP. |
| **MCP Server** | TypeScript / Node.js | Estándar de facto para servidores MCP de Claude Code; se publica como paquete npm instalable con un único comando. |
| **Contenedores** | Docker + Docker Compose | Despliegue reproducible de backend, base de datos y, opcionalmente, el MCP server en entornos de pruebas. |

---

## 👥 Stakeholders

| Nombre | Rol | Responsabilidad | Nivel de participación |
| --- | --- | --- | --- |
| Pedro Montesino | Product Owner | Priorización, validación funcional y aprobación final | 🔴 Alta |
| Equipo de desarrollo | Tech Lead | Diseño técnico, implementación y mantenimiento | 🔴 Alta |
| Dirección de Proyectos | Sponsor | Aprobación de objetivos y presupuesto | 🟡 Media |
| Team Managers | Usuario final | Consultan métricas de su equipo y validan la utilidad | 🟡 Media |
| Desarrolladores | Usuario final (fuente de datos) | Usan el MCP; su actividad genera los datos | 🟢 Baja (informativo) |

**Niveles de participación:**
* 🔴 **Alta** — Decide y aprueba
* 🟡 **Media** — Participa y opina
* 🟢 **Baja** — Se le informa

---

# 👤 Perfiles

| Perfil | Descripción | Acceso a datos |
| --- | --- | --- |
| Administrador | Gestiona la configuración global: usuarios, equipos, proyectos y tipos de tarea. | Total |
| Analista | Visualiza todos los dashboards sin restricción. No gestiona entidades. | Global (solo lectura) |
| Team Manager | Lidera un equipo. Puede ser además Jefe de Proyecto. Visualiza métricas de su equipo. | Su equipo |
| Jefe de Proyecto | Responsable de un proyecto. Puede ser Desarrollador o Team Manager. Visualiza métricas de su proyecto. | Su proyecto |
| Desarrollador | Genera las interacciones con Claude Code. Visualiza únicamente sus propias métricas. | Solo las propias |

> Un usuario está identificado por su **correo corporativo**, que es su nombre de usuario en la plataforma. La contraseña la establece el propio usuario en su primer acceso. Un usuario puede tener múltiples roles simultáneamente (p.ej. Team Manager y Jefe de Proyecto).

---

# 📖 Historias de Usuario

> Formato: **Como** [tipo de usuario], **quiero** [acción], **para** [beneficio].
> Cada historia debe cumplir **INVEST** y tener máximo 3-5 criterios de aceptación.

| ID | Historia de Usuario | Prioridad | Cobertura | INVEST OK |
| --- | --- | --- | --- | --- |
| HU01 | Como Desarrollador, quiero que mis interacciones con Claude Code se registren automáticamente vía MCP al iniciar y cerrar una sesión, para no tener que documentarlas manualmente. | Alta | MVP | ☑ |
| HU02 | Como Desarrollador, quiero que el tipo de tarea se infiera automáticamente del skill o agente que uso en Claude Code, para que mis sesiones queden segmentadas sin intervención manual. | Alta | MVP | ☑ |
| HU02b | Como Desarrollador, quiero que el MCP me pregunte el tipo de tarea solo cuando no uso ningún skill o agente reconocido, para no interrumpir mi flujo de trabajo innecesariamente. | Alta | MVP | ☑ |
| HU03 | Como Administrador, quiero gestionar desarrolladores (crear, editar, desactivar) asociándolos a su correo corporativo, para mantener el directorio actualizado. | Alta | MVP | ☑ |
| HU04 | Como Administrador, quiero gestionar equipos y asignar exactamente un Team Manager por equipo, para reflejar la estructura organizativa. | Alta | MVP | ☑ |
| HU05 | Como Administrador, quiero gestionar proyectos y asignar exactamente un Jefe de Proyecto (que puede ser Desarrollador o Team Manager), para reflejar la responsabilidad de cada proyecto. | Alta | MVP | ☑ |
| HU06 | Como Administrador, quiero gestionar el catálogo de tipos de tarea (crear, editar, archivar) y asociar a cada tipo los nombres de skills o agentes de Claude Code que lo representan, para que el MCP clasifique automáticamente las sesiones. | Alta | MVP | ☑ |
| HU07 | Como Analista, quiero ver un dashboard con el consumo de tokens por persona, equipo y proyecto en un período seleccionado, para identificar patrones de adopción y coste. | Alta | MVP | ☑ |
| HU08 | Como Analista, quiero ver qué tipos de tarea generan más consumo de tokens, tanto globalmente como filtrado por equipo y por proyecto, para optimizar el uso de la IA. | Alta | MVP | ☑ |
| HU09 | Como Team Manager, quiero ver el consumo de tokens de mi equipo desglosado por tipo de tarea y proyecto, para gestionar el presupuesto de IA. | Alta | MVP | ☑ |
| HU10 | Como Jefe de Proyecto, quiero ver el consumo de tokens de mi proyecto desglosado por tipo de tarea y por desarrollador, para controlar el gasto en IA del proyecto. | Alta | MVP | ☑ |
| HU12 | Como usuario nuevo, quiero establecer mi contraseña la primera vez que accedo con mi correo, para activar mi cuenta sin depender del Administrador. | Alta | MVP | ☑ |
| HU13 | Como Administrador, quiero resetear la contraseña de cualquier usuario, para que pueda volver a acceder cuando la haya olvidado. | Alta | MVP | ☑ |
| HU11 | Como Analista, quiero exportar los datos del dashboard en CSV, para poder elaborar informes externos. | Media | Fase 2 | ☑ |

---

## ⚖️ Reglas de Negocio

| ID | Regla | Descripción | Historias relacionadas |
| --- | --- | --- | --- |
| RN-001 | Identificación por correo | Cada usuario se identifica de forma única por su correo corporativo. Es el campo inmutable que vincula identidad, rol y datos de uso. | HU03 |
| RN-011 | Primer acceso — creación de contraseña | Cuando un usuario introduce su correo por primera vez (registrado por el Admin sin contraseña), el sistema le pide crear una contraseña y confirmarla. Hasta que no la establece, no puede acceder. La contraseña debe tener mínimo 8 caracteres. | HU12 |
| RN-012 | Reset de contraseña por Administrador | El Administrador puede resetear la contraseña de cualquier usuario. Tras el reset, el usuario queda en estado "contraseña caducada": en su próximo acceso el sistema le obliga a introducir una nueva contraseña antes de entrar a la aplicación. El Administrador no ve ni recibe la contraseña en ningún momento. | HU13 |
| RN-002 | Un solo Team Manager por equipo | Un equipo tiene exactamente un Team Manager en todo momento. Para asignar uno nuevo, el actual debe ser desasignado previamente. | HU04 |
| RN-003 | Un solo Jefe de Proyecto por proyecto | Un proyecto tiene exactamente un Jefe de Proyecto. Puede ser un Desarrollador o un Team Manager. Un usuario puede ser Jefe de Proyecto en varios proyectos simultáneamente. | HU05 |
| RN-004 | Roles acumulables | Un usuario puede tener más de un rol activo al mismo tiempo (p.ej., Team Manager y Jefe de Proyecto). El acceso a datos es la unión de los permisos de todos sus roles. | HU03, HU04, HU05 |
| RN-005 | Sin almacenamiento de contenido | La plataforma NO registra el contenido de los prompts ni el código generado. Solo se almacenan metadatos: tokens de entrada, tokens de salida, modelo, proyecto, tipo de tarea, usuario y timestamp. | HU01 |
| RN-006 | Inferencia automática del tipo de tarea | El MCP detecta el skill o agente invocado en la sesión de Claude Code (p.ej. `/sdd:specify`, `/sdd:implement`) y lo mapea al tipo de tarea asociado en el catálogo. Si el skill detectado no tiene mapeo configurado, se pregunta al desarrollador. Si no hay skill y el desarrollador no responde en 30 s, la sesión se registra como "Sin clasificar". | HU02, HU02b |
| RN-010 | Mapeo agente → tipo de tarea | Cada tipo de tarea puede tener asociados uno o varios identificadores de skill/agente (p.ej. `sdd:specify`, `sdd:plan`). La asociación se gestiona en el catálogo de tipos de tarea (CU0007). Un mismo skill no puede estar asociado a más de un tipo de tarea activo simultáneamente. | HU06 |
| RN-007 | Visibilidad de datos por rol | Desarrollador: solo sus datos. Team Manager: datos de su equipo. Jefe de Proyecto: datos de su proyecto. Analista y Administrador: datos globales. | HU07, HU08, HU09, HU10 |
| RN-008 | Cálculo de coste estimado | El coste en € se calcula aplicando la tarifa vigente de la API de Claude (configurable por Administrador) sobre los tokens de entrada y salida de cada interacción. | HU07, HU09, HU10 |
| RN-009 | Retención de datos | Los metadatos de interacciones se retienen 12 meses. Pasado ese período se archivan y no aparecen en dashboards por defecto. | HU07 |

---

# ✅ Requerimientos Funcionales

## 📋 Criterios para Prioridad y Cobertura

### Prioridad (MoSCoW)
* **Alta**: Crítico e indispensable (_Must have_).
* **Media**: Importante pero no bloqueante (_Should have_).
* **Baja**: Deseable, no esencial (_Could have_).

### Cobertura
* **MVP** / **Fase 2** / **Futuro**

---

| Nº | Descripción breve del CU | Prioridad | Cobertura |
| --- | --- | --- | --- |
| CU0001 | MCP: Registro automático de metadatos de sesión Claude Code | Alta | MVP |
| CU0002 | MCP: Inferencia automática de tipo de tarea por skill/agente; pregunta solo si no hay mapeo | Alta | MVP |
| CU0003 | Autenticación por email y contraseña (con flujo de primer acceso) | Alta | MVP |
| CU0018 | Reset de contraseña de usuario por Administrador | Alta | MVP |
| CU0004 | Gestión de desarrolladores (CRUD + asignación a equipo) | Alta | MVP |
| CU0005 | Gestión de equipos (CRUD + asignación de Team Manager único) | Alta | MVP |
| CU0006 | Gestión de proyectos (CRUD + asignación de Jefe de Proyecto único) | Alta | MVP |
| CU0007 | Gestión de tipos de tarea (CRUD + archivado + mapeo de skills/agentes) | Alta | MVP |
| CU0008 | Dashboard: consumo de tokens por persona | Alta | MVP |
| CU0009 | Dashboard: consumo de tokens por equipo | Alta | MVP |
| CU0010 | Dashboard: consumo de tokens por proyecto | Alta | MVP |
| CU0011 | Dashboard: consumo de tokens por tipo de tarea (global) | Alta | MVP |
| CU0012 | Dashboard: consumo por tipo de tarea filtrado por equipo | Alta | MVP |
| CU0013 | Dashboard: consumo por tipo de tarea filtrado por proyecto | Alta | MVP |
| CU0014 | Filtrado global de dashboards por rango de fechas | Alta | MVP |
| CU0015 | Configuración de tarifa de coste por token (por modelo) | Media | MVP |
| CU0016 | Exportación de datos del dashboard a CSV | Media | Fase 2 |
| CU0017 | Notificación al Administrador cuando un usuario no tiene correo registrado en plataforma | Baja | Fase 2 |

---

# 📊 Métricas de Éxito (KPIs)

| KPI | Situación actual | Objetivo | Cómo se mide |
| --- | --- | --- | --- |
| % de desarrolladores activos con MCP instalado y enviando datos | 0% | ≥ 85% en 60 días tras lanzamiento | Desarrolladores con ≥1 interacción en los últimos 30 días / total desarrolladores activos |
| % de interacciones con tipo de tarea clasificado (no "Sin clasificar") | — | ≥ 90% | Interacciones con tipo de tarea ≠ "Sin clasificar" / total interacciones |
| Tiempo de carga del dashboard principal | — | < 3 segundos para datos de hasta 100.000 registros | Medición en navegador (Lighthouse / RUM) |
| Visibilidad de coste por equipo y proyecto | 0% (no disponible) | 100% de equipos y proyectos activos con coste visible | Cobertura en plataforma |
| Satisfacción del Analista y Team Manager (CSAT) | — | ≥ 4/5 | Encuesta in-app tras primer mes de uso |

---

# 🔒 Requerimientos No Funcionales

## 🛡️ Seguridad

| Nº | Descripción | Prioridad | Cobertura |
| --- | --- | --- | --- |
| SG001 | Autenticación básica por email y contraseña. Las contraseñas se almacenan hasheadas (bcrypt, coste ≥ 12). No se almacenan en texto plano en ningún punto. | Alta | MVP |
| SG006 | Las sesiones se gestionan con token JWT de corta duración (expiración 8 h). No hay "recordarme" en esta versión. | Alta | MVP |
| SG002 | Control de acceso basado en roles (RBAC): Administrador, Analista, Team Manager, Jefe de Proyecto, Desarrollador. | Alta | MVP |
| SG003 | Todas las comunicaciones (frontend ↔ backend, MCP ↔ API) deben ir cifradas con TLS 1.2 o superior. | Alta | MVP |
| SG004 | El MCP server se autentica contra la API usando un token de servicio por instalación, revocable desde la plataforma. | Alta | MVP |
| SG005 | Ningún prompt ni fragmento de código se transmite ni almacena en ningún punto del sistema. | Alta | MVP |

## 🎨 Usabilidad

| Nº | Descripción | Prioridad | Cobertura |
| --- | --- | --- | --- |
| US001 | La aplicación web es accesible desde navegador sin instalación de software adicional. | Alta | MVP |
| US002 | El MCP se instala con un único comando y no requiere configuración manual del desarrollador más allá de la autenticación inicial. | Alta | MVP |
| US003 | El dashboard principal debe ser legible sin formación previa en menos de 5 minutos. | Media | MVP |

## ⚡ Rendimiento

| Nº | Descripción | Prioridad | Cobertura |
| --- | --- | --- | --- |
| RD001 | El dashboard carga con datos del mes en curso en menos de 3 segundos para conjuntos de hasta 100.000 registros. | Alta | MVP |
| RD002 | El endpoint de recepción de métricas del MCP responde en menos de 500 ms y no bloquea el flujo de trabajo del desarrollador. | Alta | MVP |
| RD003 | El MCP server debe funcionar de forma asíncrona: el envío de datos no interrumpe la sesión de Claude Code. | Alta | MVP |

## 🔐 Protección de datos

| Nº | Descripción | Prioridad | Cobertura |
| --- | --- | --- | --- |
| PD001 | Solo se almacenan metadatos (tokens in/out, modelo, proyecto, tipo de tarea, usuario, timestamp). Ningún contenido de prompt o código. | Alta | MVP |
| PD002 | Los datos de un usuario son anonimizables bajo petición, sustituyendo el identificador por un hash irreversible. | Media | Fase 2 |
| PD003 | El acceso a los datos de interacciones está restringido por rol (RN-007). Ningún usuario puede ver datos de otros fuera de su scope. | Alta | MVP |

## 🌐 Disponibilidad

| Nº | Descripción | Prioridad | Cobertura |
| --- | --- | --- | --- |
| DS001 | La plataforma web tiene un uptime del 99,5% en horario laboral (L-V 07:00-20:00 CET). | Alta | MVP |
| DS002 | El endpoint de recepción del MCP debe tener disponibilidad del 99,9% para no perder registros de sesiones. | Alta | MVP |

---

# 🖥️ Diseño Funcional

## 📱 Listado de pantallas/artefactos

| Nº | Descripción | Tipo |
| --- | --- | --- |
| 1 | Login — Autenticación SSO | PANTALLA |
| 2 | Dashboard de consumo — tokens por persona, equipo y proyecto | PANTALLA |
| 3 | Dashboard por tipo de tarea — consumo global, por equipo y por proyecto | PANTALLA |
| 4 | Gestión de desarrolladores | PANTALLA |
| 5 | Gestión de equipos | PANTALLA |
| 6 | Gestión de proyectos | PANTALLA |
| 7 | Gestión de tipos de tarea | PANTALLA |
| 8 | Mi uso — vista personal del desarrollador | PANTALLA |
| 9 | Configuración de tarifas por modelo | PANTALLA |

## 🔎 Descripción funcional detallada

> Criterios de Aceptación en formato BDD:
> * **Dado** [estado inicial]
> * **Cuando** [acción del usuario]
> * **Entonces** [resultado esperado]
>
> Incluir: camino feliz, escenario de error y caso límite. Máximo 5 criterios por CU.

---

### Pantalla 1: Login — Autenticación SSO

#### CU0003: Autenticación por email y contraseña

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU12, HU13 |
| **Descripción** | Pantalla de login con dos fases: (1) introducir correo, (2) el sistema determina si el usuario existe y tiene contraseña, no tiene contraseña (primer acceso o reset), o no existe en la plataforma. Cada caso lleva a un flujo diferente. |
| **Flujo principal — usuario existente con contraseña** | 1. El usuario introduce su correo y pulsa Continuar. 2. El sistema encuentra el usuario con contraseña establecida. 3. Se muestra el campo de contraseña. 4. El usuario la introduce y pulsa Entrar. 5. Si es correcta, accede al dashboard según su rol. |
| **Flujo — primer acceso o tras reset** | 1. El usuario introduce su correo y pulsa Continuar. 2. El sistema encuentra el usuario sin contraseña (nuevo) o en estado "contraseña caducada" (reset por admin). 3. Se muestra formulario: nueva contraseña + confirmación. 4. El usuario la establece y pulsa Guardar. 5. La contraseña queda guardada y el usuario accede directamente al dashboard. |
| **Validaciones** | • Correo no registrado en la plataforma: muestra "Este correo no está registrado. Contacta con el Administrador." No permite crear cuenta libremente. • Contraseña incorrecta: muestra "Contraseña incorrecta" sin revelar si el correo existe. • Nueva contraseña: mínimo 8 caracteres; confirmación debe coincidir exactamente. • Usuario desactivado: muestra "Tu cuenta está desactivada. Contacta con el Administrador." |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Login exitoso:** Dado que el usuario tiene correo registrado y contraseña establecida, cuando introduce ambos correctamente, entonces accede al dashboard con los permisos de su rol. **Escenario 2 — Primer acceso:** Dado que el Administrador ha creado el usuario con correo pero sin contraseña, cuando el usuario introduce su correo, entonces el sistema muestra el formulario de creación de contraseña; al guardarla, accede directamente al dashboard. **Escenario 3 — Tras reset por Admin:** Dado que el Administrador ha reseteado la contraseña del usuario, cuando el usuario introduce su correo en el siguiente acceso, entonces el sistema muestra el formulario de nueva contraseña antes de dejarle entrar. **Escenario 4 — Correo no registrado:** Dado que el correo introducido no existe en la plataforma, cuando el usuario pulsa Continuar, entonces se muestra "Este correo no está registrado. Contacta con el Administrador" y no se da acceso. **Escenario 5 — Usuario desactivado:** Dado que el usuario existe pero está desactivado, cuando introduce su correo, entonces se muestra "Tu cuenta está desactivada" y se deniega el acceso. |
| **Permisos por perfil** | Todos los perfiles pasan por este flujo. |

---

#### CU0018: Reset de contraseña por Administrador

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU13 |
| **Descripción** | Desde la pantalla de Gestión de Desarrolladores, el Administrador puede resetear la contraseña de cualquier usuario. El reset no genera ni envía ninguna contraseña temporal; simplemente marca al usuario como "contraseña caducada", de forma que en su próximo acceso el sistema le pedirá establecer una nueva. |
| **Flujo principal** | 1. El Administrador accede a Gestión de Desarrolladores. 2. Localiza al usuario en el listado. 3. Pulsa la acción "Resetear contraseña" en la fila del usuario (o en el detalle). 4. El sistema muestra confirmación: "¿Seguro que quieres resetear la contraseña de [nombre]? El usuario deberá crear una nueva en su próximo acceso." 5. El Administrador confirma. 6. El sistema marca al usuario como "contraseña caducada" y muestra "Contraseña reseteada correctamente". |
| **Validaciones** | • El Administrador no puede resetear la contraseña de un usuario desactivado (el botón aparece deshabilitado). • La acción requiere confirmación explícita para evitar resets accidentales. • El sistema no genera ni muestra ninguna contraseña temporal en ningún momento. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Reset exitoso:** Dado que el Administrador confirma el reset de contraseña del usuario "dev@empresa.com", cuando el sistema procesa la acción, entonces el usuario queda en estado "contraseña caducada" y en su próximo login se le pide crear una nueva contraseña. **Escenario 2 — Usuario desactivado:** Dado que el usuario está desactivado, cuando el Administrador accede a su ficha, entonces la opción "Resetear contraseña" aparece deshabilitada y no puede ejecutarse. **Escenario 3 — El usuario intenta entrar tras el reset:** Dado que su contraseña ha sido reseteada, cuando introduce su correo en el login, entonces el sistema detecta el estado "caducada" y le muestra el formulario de nueva contraseña antes de darle acceso al dashboard. |
| **Permisos por perfil** | Solo Administrador. |

---

### Pantalla 2: Dashboard de consumo

#### CU0008-CU0010: Dashboard de tokens por persona, equipo y proyecto

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU07, HU09, HU10 |
| **Descripción** | Dashboard centralizado que muestra el consumo de tokens (y coste estimado en €) con tres vistas intercambiables: por persona, por equipo y por proyecto. Incluye filtros por rango de fechas. Cada perfil ve solo su scope permitido (RN-007). |
| **Flujo principal** | 1. El usuario accede al dashboard. 2. El sistema carga la vista por defecto (mes en curso, agrupado por equipo si es Analista/Admin). 3. El usuario selecciona la dimensión de análisis (persona / equipo / proyecto). 4. El usuario aplica filtros de fecha. 5. El dashboard actualiza las métricas y gráficas. |
| **Validaciones** | • Rango de fechas máximo: 12 meses. • Si no hay datos para el filtro, se muestra mensaje "Sin datos para el período seleccionado". |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Analista ve consumo por equipo:** Dado que el Analista accede al dashboard, cuando selecciona la vista "Por equipo" y el mes en curso, entonces ve una tabla/gráfica con todos los equipos ordenados por tokens consumidos descendente, con coste estimado en €. **Escenario 2 — Team Manager ve solo su equipo:** Dado que el Team Manager accede al dashboard, cuando selecciona la vista "Por persona", entonces solo ve a los desarrolladores de su equipo, no al resto. **Escenario 3 — Sin datos en el período:** Dado que no hay interacciones en el rango seleccionado, cuando el dashboard intenta cargar, entonces muestra "Sin datos para el período seleccionado" sin gráficas vacías ni errores. |
| **Permisos por perfil** | Administrador / Analista: datos globales. Team Manager: su equipo. Jefe de Proyecto: su proyecto. Desarrollador: solo vista "Mi uso" (pantalla 8). |

---

### Pantalla 3: Dashboard por tipo de tarea

#### CU0011-CU0013: Consumo de tokens por tipo de tarea

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU08, HU09, HU10 |
| **Descripción** | Dashboard analítico que responde a tres preguntas: (1) ¿Qué tipos de tarea consumen más tokens globalmente? (2) ¿En qué tipo de tarea gasta más tokens cada equipo? (3) ¿En qué tipo de tarea se gastan más tokens en cada proyecto? Permite combinar filtros. |
| **Flujo principal** | 1. El usuario accede al dashboard de tipos de tarea. 2. El sistema muestra el ranking global de tipos de tarea por tokens consumidos. 3. El usuario puede filtrar por equipo para ver el desglose de ese equipo. 4. El usuario puede filtrar por proyecto para ver el desglose de ese proyecto. 5. Ambos filtros son combinables. |
| **Validaciones** | • Las interacciones sin tipo de tarea aparecen bajo "Sin clasificar" y se muestran siempre, para visibilizar el gap de clasificación. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Ranking global:** Dado que el Analista accede al dashboard de tipos de tarea sin filtros, cuando se carga la vista, entonces ve un ranking de todos los tipos de tarea ordenados por tokens consumidos de mayor a menor, con el % que representa cada uno sobre el total. **Escenario 2 — Filtro por equipo:** Dado que el Analista selecciona el equipo "Backend" en el filtro, cuando se actualiza el dashboard, entonces solo muestra el consumo por tipo de tarea de los desarrolladores de ese equipo. **Escenario 3 — Filtro por proyecto:** Dado que el Jefe de Proyecto filtra por su proyecto, cuando se actualiza el dashboard, entonces ve qué tipos de tarea han generado más tokens dentro de ese proyecto en el período seleccionado. **Escenario 4 — Interacciones sin clasificar:** Dado que existen interacciones con tipo "Sin clasificar", cuando se muestra el dashboard, entonces "Sin clasificar" aparece siempre en el ranking con su peso sobre el total, para visibilizar el gap de clasificación. |
| **Permisos por perfil** | Administrador / Analista: datos globales. Team Manager: su equipo. Jefe de Proyecto: su proyecto. |

---

### Pantalla 4: Gestión de desarrolladores

#### CU0004: Gestión de desarrolladores

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU03 |
| **Descripción** | El Administrador puede crear, editar, desactivar y asignar desarrolladores a equipos. El correo corporativo es el identificador único e inmutable una vez creado. |
| **Flujo principal** | 1. El Administrador accede a Gestión de Desarrolladores. 2. Ve el listado paginado con nombre, correo, equipo asignado y estado (activo/inactivo). 3. Puede crear un nuevo desarrollador introduciendo nombre, correo corporativo y equipo. 4. Puede editar nombre y equipo. 5. Puede desactivar (nunca eliminar si ya tiene interacciones registradas). |
| **Validaciones** | • El correo debe ser único en la plataforma. • No se puede eliminar un desarrollador con interacciones registradas; solo desactivar. • Un desarrollador solo puede pertenecer a un equipo a la vez. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Alta exitosa:** Dado que el Administrador introduce nombre y correo únicos y selecciona un equipo, cuando guarda, entonces el desarrollador queda creado, activo, y puede autenticarse en la plataforma. **Escenario 2 — Correo duplicado:** Dado que ya existe un usuario con el correo "dev@empresa.com", cuando el Administrador intenta crear otro con el mismo correo, entonces el sistema muestra "El correo ya está registrado" y no crea el usuario. **Escenario 3 — Desactivar con datos:** Dado que el desarrollador tiene interacciones registradas, cuando el Administrador pulsa "Desactivar", entonces el desarrollador queda inactivo (no puede acceder), pero sus datos históricos se conservan y aparecen en los dashboards. |
| **Permisos por perfil** | Solo Administrador. |

---

### Pantalla 5: Gestión de equipos

#### CU0005: Gestión de equipos con Team Manager único

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU04 |
| **Descripción** | El Administrador gestiona equipos: crear, editar nombre, asignar miembros y designar un único Team Manager. El sistema impide asignar más de un Team Manager por equipo. |
| **Flujo principal** | 1. El Administrador accede a Gestión de Equipos. 2. Ve el listado de equipos con nombre, Team Manager asignado y número de miembros. 3. Puede crear un equipo indicando nombre y Team Manager. 4. Puede editar el equipo: cambiar nombre, Team Manager o miembros. 5. Para cambiar el Team Manager, selecciona el nuevo; el sistema desasigna automáticamente el anterior. |
| **Validaciones** | • Un equipo no puede quedar sin Team Manager (el campo es obligatorio). • Un desarrollador solo puede ser Team Manager de un equipo a la vez. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Creación de equipo:** Dado que el Administrador introduce nombre de equipo y selecciona un Team Manager existente, cuando guarda, entonces el equipo queda creado con ese Team Manager asignado. **Escenario 2 — Cambio de Team Manager:** Dado que el equipo "Backend" tiene como Team Manager a "Ana García", cuando el Administrador asigna a "Luis Pérez" como nuevo Team Manager, entonces "Luis Pérez" queda asignado y "Ana García" pierde el rol de Team Manager de ese equipo (pasa a perfil Desarrollador si no tiene otro rol). **Escenario 3 — Team Manager ya asignado en otro equipo:** Dado que "Luis Pérez" ya es Team Manager del equipo "Frontend", cuando el Administrador intenta asignarlo como Team Manager de "Backend", entonces el sistema muestra "Este usuario ya es Team Manager de otro equipo" y no permite la asignación. |
| **Permisos por perfil** | Solo Administrador. |

---

### Pantalla 6: Gestión de proyectos

#### CU0006: Gestión de proyectos con Jefe de Proyecto único

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU05 |
| **Descripción** | El Administrador gestiona proyectos: crear, editar, asignar equipos participantes y designar un único Jefe de Proyecto (puede ser Desarrollador o Team Manager). Un usuario puede ser Jefe de Proyecto en varios proyectos. |
| **Flujo principal** | 1. El Administrador accede a Gestión de Proyectos. 2. Ve el listado con nombre del proyecto, Jefe de Proyecto y equipos asignados. 3. Puede crear un proyecto indicando nombre, Jefe de Proyecto y equipos. 4. Puede editar cualquiera de esos campos. 5. Para cambiar el Jefe de Proyecto, selecciona el nuevo; el sistema desasigna el anterior en ese proyecto. |
| **Validaciones** | • El Jefe de Proyecto es obligatorio. Puede ser cualquier usuario activo en la plataforma (Desarrollador o Team Manager). • Un proyecto puede tener varios equipos asignados. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Creación de proyecto:** Dado que el Administrador introduce nombre, selecciona Jefe de Proyecto y equipos, cuando guarda, entonces el proyecto queda creado y el Jefe de Proyecto puede ver sus métricas en el dashboard. **Escenario 2 — Jefe de Proyecto es Desarrollador:** Dado que "Carlos Ruiz" tiene perfil Desarrollador, cuando el Administrador le asigna como Jefe de Proyecto de "Proyecto Alpha", entonces Carlos puede ver las métricas del proyecto aunque no sea Team Manager. **Escenario 3 — Cambio de Jefe de Proyecto:** Dado que "Ana García" es Jefe de Proyecto de "Proyecto Alpha", cuando el Administrador asigna a "Luis Pérez", entonces "Luis Pérez" obtiene acceso a las métricas del proyecto y "Ana García" pierde ese acceso (salvo que tenga otro rol que lo justifique). |
| **Permisos por perfil** | Solo Administrador. |

---

### Pantalla 7: Gestión de tipos de tarea

#### CU0007: Gestión del catálogo de tipos de tarea con mapeo de skills/agentes

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU06 |
| **Descripción** | El Administrador gestiona el catálogo de tipos de tarea y asocia a cada tipo los identificadores de skills o agentes de Claude Code que lo representan (p.ej. el tipo "Especificación" tiene asociados los skills `sdd:specify` y `sdd:clarify`). El MCP consulta este mapeo para clasificar automáticamente las sesiones. |
| **Flujo principal** | 1. El Administrador accede a Gestión de Tipos de Tarea. 2. Ve el listado con nombre, descripción, skills/agentes asociados y estado (activo/archivado). 3. Al crear o editar un tipo, puede añadir o eliminar identificadores de skill/agente (campo de texto con chips, p.ej. `sdd:specify`). 4. Puede archivar un tipo (deja de usarse para nuevas sesiones; sus datos históricos se conservan). |
| **Validaciones** | • El nombre del tipo de tarea debe ser único. • Un identificador de skill no puede estar asociado a más de un tipo activo. Si se intenta duplicar, el sistema avisa. • No se puede eliminar un tipo con interacciones registradas; solo archivar. • Debe existir siempre al menos un tipo activo. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Creación con skills:** Dado que el Administrador crea el tipo "Especificación" y asocia los skills `sdd:specify` y `sdd:clarify`, cuando guarda, entonces el MCP clasifica automáticamente como "Especificación" cualquier sesión en la que se invoque `/sdd:specify` o `/sdd:clarify`. **Escenario 2 — Skill duplicado en otro tipo:** Dado que `sdd:implement` ya está asociado al tipo "Implementación", cuando el Administrador intenta asociarlo también a "Desarrollo", entonces el sistema muestra "El skill `sdd:implement` ya está asociado al tipo Implementación" y no permite la asignación. **Escenario 3 — Archivado con datos:** Dado que el tipo "Revisión de código" tiene interacciones registradas, cuando el Administrador lo archiva, entonces sus skills dejan de mapearse en nuevas sesiones y sus datos históricos siguen visibles en los dashboards. **Escenario 4 — Sin skills asociados:** Dado que un tipo de tarea no tiene ningún skill asociado, cuando se crea o edita sin añadir skills, entonces queda disponible solo como opción manual en el selector que el MCP muestra cuando no detecta un skill reconocido. |
| **Permisos por perfil** | Solo Administrador. |

---

### MCP: Registro de sesión Claude Code

#### CU0001-CU0002: Registro automático de metadatos vía MCP con inferencia de tipo de tarea

| Campo | Detalle |
| --- | --- |
| **Historia asociada** | HU01, HU02, HU02b |
| **Descripción** | El MCP se engancha a los hooks de inicio y cierre de sesión de Claude Code. Al detectar el inicio de sesión, lee el skill o agente invocado (p.ej. `/sdd:specify`), consulta el catálogo de mapeos y asigna automáticamente el tipo de tarea. Solo pregunta al desarrollador cuando no detecta ningún skill reconocido. Al cerrar la sesión, envía los metadatos (tokens in/out, modelo, duración, proyecto, tipo de tarea, skill detectado, correo del usuario) al endpoint `/api/interactions`. |
| **Flujo principal** | 1. El desarrollador inicia una sesión de Claude Code (con o sin skill invocado). 2. El MCP detecta si hay skill activo y consulta el mapeo en caché local (sincronizado con la plataforma). 3a. **Con skill mapeado:** asigna el tipo de tarea automáticamente, sin interrupción. 3b. **Sin skill o sin mapeo:** muestra selector inline con los tipos de tarea activos y espera respuesta. 4. Si no hay respuesta en 30 s, asigna "Sin clasificar". 5. Al cerrar la sesión, envía los metadatos de forma asíncrona. |
| **Validaciones** | • El mapeo de skills se descarga de la plataforma al iniciar el MCP y se actualiza cada hora en caché local. • Si el skill detectado no tiene mapeo, se trata igual que si no hay skill (pregunta al desarrollador). • Si el envío falla por error de red, el MCP reintenta hasta 3 veces con backoff exponencial; si persiste, almacena localmente y reenvía en la siguiente sesión. • El MCP se autentica con un token de servicio personal, revocable desde la plataforma. |
| **Criterios de Aceptación (BDD)** | **Escenario 1 — Inferencia automática con skill mapeado:** Dado que el Administrador tiene `sdd:specify` asociado al tipo "Especificación" y el desarrollador invoca `/sdd:specify`, cuando inicia la sesión, entonces el tipo de tarea se asigna automáticamente como "Especificación" sin ningún prompt al desarrollador. **Escenario 2 — Pregunta cuando no hay skill:** Dado que el desarrollador inicia Claude Code sin invocar ningún skill, cuando el MCP no detecta un agente reconocido, entonces muestra el selector de tipos de tarea activos y espera selección. **Escenario 3 — Timeout sin respuesta:** Dado que el desarrollador no selecciona tipo de tarea en 30 segundos, cuando transcurre el tiempo, entonces la sesión se registra con tipo "Sin clasificar" y continúa sin interrupciones. **Escenario 4 — Fallo de red al cerrar sesión:** Dado que el endpoint de la API no está disponible al cerrar la sesión, cuando el MCP intenta enviar los metadatos, entonces los almacena localmente y los reenvía al inicio de la siguiente sesión sin pérdida de datos. **Escenario 5 — Skill sin mapeo configurado:** Dado que el desarrollador invoca `/sdd:review` y ese skill no tiene mapeo en el catálogo, cuando el MCP lo detecta, entonces lo trata como sesión sin skill reconocido y muestra el selector manual al desarrollador. |
| **Permisos por perfil** | Se ejecuta en el contexto del Desarrollador autenticado con token de servicio personal. |

---

# 🗓️ Fases de Implementación

| Fase | Descripción | Dependencias | Salida verificable | Cobertura |
| --- | --- | --- | --- | --- |
| Fase 0 | Setup de infraestructura, modelado de BD, diseño de arquitectura y esqueleto del MCP server | — | Entorno de desarrollo operativo + esquema de BD aprobado + MCP enviando datos de prueba al endpoint | Semana 1-2 |
| Fase 1 — MVP | Autenticación SSO (CU0003), gestión de devs/equipos/proyectos/tipos de tarea (CU0004-CU0007), MCP funcional (CU0001-CU0002), dashboard de consumo por persona/equipo/proyecto (CU0008-CU0010) y configuración de tarifas (CU0015) | Fase 0 completada | Dashboard con datos reales de al menos 3 desarrolladores en entorno de pruebas | Sprint 1-4 |
| Fase 2 | Dashboard por tipo de tarea (CU0011-CU0013), filtrado cruzado (CU0014), exportación CSV (CU0016) y anonimización de datos (PD002) | Fase 1 en producción con datos suficientes | Todos los dashboards operativos con datos reales + exportación funcional | Sprint 5-7 |

---

## 📖 Glosario

| Término | Definición |
| --- | --- |
| SDLC | Software Development Life Cycle — ciclo de vida del desarrollo de software. |
| Token | Unidad mínima de procesamiento de un modelo de IA. Aprox. ¾ de una palabra en inglés. El coste de la API se calcula sobre tokens de entrada + salida. |
| MCP | Model Context Protocol — protocolo estándar para conectar herramientas externas con modelos de IA. En este proyecto, es el componente que se instala en el entorno del desarrollador para capturar metadatos de sesión. |
| Interacción | Cada sesión de Claude Code desde que se abre hasta que se cierra. Es la unidad de registro de la plataforma. |
| Tipo de tarea | Categoría que clasifica una sesión de IA (p.ej.: "Especificación", "Implementación", "Resolución de bugs"). Se infiere automáticamente del skill invocado o se selecciona manualmente si no hay skill reconocido. |
| Skill / Agente | Comando de Claude Code con nombre prefijado por `/` (p.ej. `/sdd:specify`, `/sdd:implement`). El MCP lo detecta al inicio de sesión y lo usa para inferir el tipo de tarea mediante el mapeo configurado en el catálogo. |
| Mapeo skill → tipo de tarea | Asociación entre uno o varios identificadores de skill y un tipo de tarea. Se configura en la pantalla de Gestión de Tipos de Tarea. Un skill solo puede estar asociado a un tipo activo a la vez. |
| RBAC | Role-Based Access Control — control de acceso basado en roles. |
| Contraseña caducada | Estado de un usuario cuya contraseña ha sido reseteada por el Administrador. En este estado el usuario no puede acceder hasta que establezca una nueva contraseña en el flujo de login. |
| JWT | JSON Web Token — token firmado que la API devuelve tras un login exitoso. El frontend lo incluye en cada petición para autenticarse. Expira en 8 horas. |
| ngx-echarts | Wrapper Angular de Apache ECharts. Librería de gráficas usada para construir todos los dashboards de la aplicación (series temporales, barras, rankings). |
| EF Core | Entity Framework Core — ORM oficial de .NET para acceso a base de datos con migraciones integradas. |
| Sin clasificar | Tipo de tarea especial asignado automáticamente cuando el desarrollador no selecciona tipo en los primeros 30 segundos de sesión. |
| Coste estimado | Cálculo en € basado en tokens consumidos × tarifa vigente por modelo, configurable por el Administrador. No es facturación real. |

---

# 📚 Apéndices

* **Documentación del protocolo MCP:** [modelcontextprotocol.io](https://modelcontextprotocol.io)
* **Referencia de costes de la API de Claude:** [docs.anthropic.com/pricing](https://docs.anthropic.com)
* **Plantilla de documento funcional:** Confluence página 19333121 — Base de conocimientos / Desarrollo.
* **CLAUDE.md del proyecto:** Instrucciones para el agente IA con buenas prácticas de PRD, user stories y tickets.
