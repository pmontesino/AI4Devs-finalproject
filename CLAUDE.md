# Instrucciones para el Agente IA — AI4Devs Final Project

## 1. PRD (Product Requirements Document)

- Incluye siempre: objetivos, stakeholders, user stories, requisitos técnicos, métricas de éxito, non-goals (fuera de alcance) y criterios de aceptación.
- Cuando el PRD sea input para un agente de coding, estructúralo en **fases secuenciales**:
  - Cada fase con dependencias explícitas de las anteriores.
  - Resultados verificables al completar cada fase.
  - Definir qué NO debe cambiar en cada fase.
  - Alcance acotado (completable en 5-15 min por el agente).
- Trátalo como documento vivo: actualízalo sprint a sprint.
- Flujo recomendado: IA genera borrador → revisión crítica humana → refinamiento con equipo → iteración.

## 2. User Stories

- Formato estándar: `Como [rol], quiero [acción], para [beneficio]`.
- Toda story debe superar el checklist **INVEST**:
  - **I**ndependent — no depende de otras para entregarse.
  - **N**egotiable — define el "qué", no el "cómo".
  - **V**aluable — aporta valor real al usuario o negocio.
  - **E**stimable — el equipo puede estimar el esfuerzo.
  - **S**mall — completable en 2-4 días de trabajo.
  - **T**estable — tiene criterios de aceptación claros.
- Si una story viola algún criterio INVEST, reescríbela o divídela antes de que entre al sprint.
- Máximo **3-5 criterios de aceptación** por story; más indica que hay que dividirla.

## 3. Criterios de Aceptación (BDD)

- Usa siempre el formato **Given/When/Then**:
  ```
  Given [precondición/estado inicial]
  When [acción del usuario]
  Then [resultado esperado]
  ```
- Cubre: happy path, escenario de error y al menos un edge case.
- Los AC deben ser directamente convertibles en tests automatizados.

## 4. Backlog de Producto

- El backlog siempre está **ordenado por prioridad**; solo se trabaja lo que está al tope.
- Factores de priorización: valor de negocio, urgencia, dependencias, coste/esfuerzo, riesgos y feedback de usuarios.
- Reevalúa y ajusta prioridades regularmente (no es estático).
- Jerarquía: Roadmap → Épicas → User Stories → Tickets de trabajo.

## 5. Tickets de Trabajo

- Componentes mínimos obligatorios:
  1. **Título** — breve y descriptivo.
  2. **Descripción** — propósito y detalles específicos.
  3. **Criterios de aceptación** — condiciones para considerar el ticket completado.
  4. **Prioridad** — nivel de urgencia.
  5. **Estimación** — story points o tiempo.
- Componentes adicionales recomendados: asignación, etiquetas/tags, comentarios, enlaces a documentación relacionada.
- Tipos de tickets: Feature, Tarea técnica, Bug, Mejora, Spike (investigación).
- Un Spike siempre se divide en dos: uno de investigación y otro de implementación posterior.

## 6. Sprint Planning

- Solo se seleccionan stories del tope del backlog priorizado.
- Durante la planificación, las stories se descomponen en tickets con estimación de esfuerzo.
- La capacidad del sprint es fija: solo se añaden tickets hasta cubrir esa capacidad.
- El **Sprint Backlog** es el subconjunto del Product Backlog comprometido para el sprint.

## 7. Flujo IA end-to-end

```
PRD → User Stories + AC (Given/When/Then) → Tickets en Jira/Linear → PR automático
```

- La IA genera el primer borrador; el equipo siempre revisa y refina.
- Usa MCP para conectar el agente directamente a Jira/Linear y crear tickets sin salir del contexto.
- Para pasar de ticket a PR: asigna el issue a un coding agent (Claude Code, Copilot) con el contexto del ticket como input.
- El refinement humano se centra en: validar realidad técnica, corregir sizing y cubrir AC específicos del contexto real.

## 8. Calidad del contexto

- La calidad del output del agente es proporcional a la calidad del contexto proporcionado.
- Siempre revisa críticamente lo generado por IA: ajusta, amplía o corrige según criterio propio.
- Un PRD vago produce código vago; una story sin AC produce funcionalidad ambigua.
