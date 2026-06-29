---
title: OrchAId
nav_order: 3
permalink: /orchaid/
---

# Estado actual de OrchAId

**Fecha:** 29 de junio de 2026  
**Estado:** demo/research project en consolidación  
**Enfoque actual:** gobernanza de desarrollo asistido por agentes, basada en evidencia, SOT y validación.

## 1. Resumen ejecutivo

OrchAId no debe entenderse ahora mismo como un simple “runner” de agentes ni como un producto SaaS cerrado. El estado actual encaja mejor con una **capa de gobernanza para desarrollo agentic**, orientada a que varios agentes de desarrollo trabajen sobre un proyecto sin perder contexto, sin inventar requisitos y sin desviarse de una fuente de verdad aprobada.

La idea central es:

> Convertir información dispersa de un proyecto en una definición validada, generar una Source of Truth operativa y, desde ahí, coordinar agentes de desarrollo, revisión y mantenimiento con gates de evidencia y calidad.

La pieza diferencial no es “tener agentes”, porque eso ya existe en GitHub Copilot, Codex u otras herramientas. La pieza diferencial es el flujo:

**evidencia → definición del proyecto → SOT → mesh de agentes → ejecución controlada → revisión → promoción manual.**

OrchAId está, por tanto, en una fase donde lo importante no es automatizarlo todo, sino demostrar que el trabajo de los agentes puede ser **trazable, revisable y alineado con documentación viva**.

La incorporación reciente más importante es el uso de **Codex como acelerador para crear la primera versión**: Codex puede construir y ejecutar, pero OrchAId debe seguir siendo la capa que gobierna mediante SOT, gates, handoffs y artefactos persistentes.

## 2. Qué problema intenta resolver

El problema que OrchAId ataca es que los agentes de desarrollo actuales pueden ser muy útiles para tareas individuales, pero tienden a fallar cuando el proyecto necesita:

- mantener contexto entre muchas sesiones;
- distinguir hechos observados de suposiciones;
- trabajar sobre repositorios existentes;
- respetar decisiones de arquitectura previas;
- actualizar documentación y código de forma coherente;
- coordinar roles como developer, reviewer y maintainer;
- evitar que cada agente “redescubra” el proyecto desde cero;
- reducir drift entre requisitos, documentación, código y tests.

La propuesta de OrchAId es introducir una capa previa y transversal de gobierno del conocimiento del proyecto.

## 3. Naturaleza actual del proyecto

El enfoque actual debe tratarse como una **demo técnica / research project enseñable**, no todavía como producto comercial.

Esto es importante porque evita sobredimensionar decisiones prematuras como:

- multi-tenant real;
- billing;
- permisos empresariales complejos;
- integración completa con todas las fuentes corporativas;
- marketplace;
- runtime autónomo de agentes;
- orquestación distribuida compleja.

La versión actual debe demostrar bien un caso concreto antes de crecer. El caso más natural ahora mismo es:

> Dado un repo existente y un conjunto de documentos/briefs, OrchAId analiza la evidencia disponible, genera o actualiza la SOT, crea el mesh mínimo de agentes y controla la ejecución mediante gates.

## 4. Conceptos principales

### 4.1 Evidence Knowledge Base

La **Evidence Knowledge Base** representa la información disponible antes de programar o modificar el proyecto.

Puede incluir:

- documentos funcionales;
- PDFs;
- emails;
- actas;
- chats;
- documentación técnica;
- decisiones previas;
- brief inicial;
- repo existente;
- pruebas o informes de discovery.

Su función no es ser “documentación final”, sino material de entrada que debe clasificarse, contrastarse y convertir en conocimiento utilizable.

### 4.2 Project Knowledge Base

La **Project Knowledge Base** representa el conocimiento vivo del proyecto durante el desarrollo.

Incluye:

- SOT aprobada;
- ADRs;
- documentación del repo;
- decisiones arquitectónicas;
- código;
- tests;
- OpenAPI u otros contratos;
- reglas de agentes;
- validaciones;
- historial de cambios relevantes.

La diferencia es clave: la Evidence KB sirve para descubrir y construir una base; la Project KB sirve para operar y mantener el proyecto.

### 4.3 PDP / definición del proyecto

Hasta ahora se ha usado el término **PDP — Project Definition Package** para describir el paquete estructurado que define el proyecto.

El contenido previsto incluía secciones como:

- contexto de producto;
- alcance funcional;
- contexto técnico;
- arquitectura;
- discovery del repositorio;
- modelo de delivery;
- necesidades de agentes;
- validación, calidad y seguridad;
- riesgos, supuestos y preguntas abiertas;
- roadmap;
- slices de ejecución;
- readiness de delivery.

Punto crítico: el concepto es útil, pero el nombre y el formato pueden resultar demasiado “inventados” o pesados. Conviene mantener la idea, pero quizá simplificarla o alinearla con términos más reconocibles: **Project Brief**, **SOT Pack**, **Architecture Pack**, **RFC**, **ADR set** o **Delivery Definition Pack**.

La decisión actual no debería ser “defender PDP a toda costa”, sino conservar su función: estructurar el conocimiento antes de dejar trabajar a los agentes.

### 4.4 SOT — Source of Truth

La **SOT** es la fuente de verdad operativa del proyecto.

No es un documento decorativo. Es el contrato contra el que los agentes deben trabajar.

Debe indicar:

- qué está aprobado;
- qué es una hipótesis;
- qué falta por validar;
- qué decisiones son vinculantes;
- qué restricciones no se pueden romper;
- qué áreas del sistema existen;
- qué agentes pueden actuar;
- qué gates deben pasar los cambios.

La SOT es más importante que el PDP. El PDP puede ser una fase de entrada; la SOT es la base diaria de ejecución.

## 5. Flujo macro actual

El flujo conceptual consolidado es:

```mermaid
flowchart TD
    A[Fuentes dispersas] --> B[Evidence Collection]
    B --> C[Evidence Readiness Assessment]
    C --> D[Project Definition / PDP]
    D --> E[Gap Analysis]
    E --> F[Conversación iterativa / aclaraciones]
    F --> G[SOT aprobada]
    G --> H[Agent Mesh]
    H --> I[Ejecución de tareas]
    I --> J[Reviewer]
    J --> K[Maintainer]
    K --> L[Promoción manual]
```

Este flujo todavía no debe verse como un sistema totalmente automatizado. La promoción manual sigue siendo importante. OrchAId no debe aprobar cambios críticos sin revisión humana.

## 6. Modos de entrada previstos

OrchAId no debe depender de una única forma de empezar. Se han identificado tres modos principales.

### 6.1 New project

Sirve para validar instalación, routing, perfiles, gates y generación inicial de estructura.

No es el caso más interesante, porque un proyecto nuevo tiene menos contradicciones y menos deuda documental.

### 6.2 Existing project

Es el modo más valioso para una demo real.

Permite demostrar:

- discovery del repo;
- detección de estructura real;
- contraste entre documentación y código;
- identificación de contradicciones;
- generación de SOT desde evidencia observada;
- creación de agentes alineados con un sistema ya existente.

Este debería ser el foco principal de la siguiente fase.

### 6.3 Brief-driven mode

Permite empezar desde un documento, conversación o brief inicial sin repo completo.

Es útil, pero corre más riesgo de inventar o asumir cosas. Por eso necesita un Evidence Gate fuerte.

## 7. Taxonomía de evidencia

Una parte clave de OrchAId es etiquetar el conocimiento para evitar que todo tenga el mismo peso.

Taxonomía propuesta:

- **DECLARED FACT:** algo declarado explícitamente por el usuario o documentación fuente.
- **OBSERVED FACT:** algo observado directamente en el repo, código, configuración o artefactos reales.
- **UNVERIFIED PROVIDED EVIDENCE:** evidencia aportada pero no verificada.
- **ASSUMPTION:** hipótesis razonable, pero no confirmada.
- **MISSING EVIDENCE:** información necesaria que no está disponible.
- **OPEN QUESTION:** punto que requiere decisión humana.
- **PROPOSED DESIGN:** propuesta generada por OrchAId, todavía no aprobada.
- **CONTRADICTION:** conflicto entre fuentes, documentación, código o decisiones.

Esta taxonomía es una de las piezas más importantes del sistema. Sin ella, OrchAId se convertiría en otro generador de documentación que mezcla hechos, opiniones y suposiciones.

## 8. Arquitectura conceptual actual

La arquitectura física propuesta separa UI, API, ingesta, recuperación, validación y escritura de resultados.

```mermaid
flowchart LR
    A[OrchAId Studio] --> B[OrchAId API]
    B --> C[Ingestion Worker]
    C --> D[Vector DB / Search Index]
    B --> E[Query Builder]
    E --> F[Retriever]
    F --> G[Prompt Builder]
    G --> H[LLM Client]
    H --> I[Response Parser]
    I --> J[Validator / Gates]
    J --> K[Output Writer]
    K --> L[Target Repo]
```

Punto importante: no todo tiene que ser un LLM. Componentes como Query Builder, Retriever, Prompt Builder, Validator o Output Writer pueden y deben ser código determinista siempre que sea posible.

Esto reduce coste, aumenta control y evita que el sistema dependa de prompts para tareas que pueden resolverse con reglas.

## 9. Estado del repositorio / implementación actual

El repo actual ya cubre varias piezas de base:

- bootstrap;
- agent mesh;
- routing;
- profiles;
- gates;
- validation;
- plan mode;
- brief-driven mode.

Esto significa que ya existe una base útil para demostrar la idea, pero todavía no equivale a un producto completo.

Lo que parece faltar o estar menos cerrado:

- definición estratégica final del flujo completo;
- decisión clara sobre el formato final de PDP/SOT;
- integración real con fuentes externas;
- experiencia de Studio/chatbot;
- persistencia y versionado robusto del conocimiento;
- telemetría completa por agente, skill, prompt y decisión;
- caso demo cerrado de principio a fin;
- validación fuerte contra repo real;
- packaging de una fase 1 claramente vendible o enseñable.

## 10. Agentes y flujo de trabajo

El flujo de agentes más diferencial detectado es:

```mermaid
flowchart TD
    A[SOT / tarea aprobada] --> B[Developer Agent]
    B --> C[Reviewer Agent]
    C --> D{¿Cumple SOT y gates?}
    D -- No --> B
    D -- Sí --> E[Maintainer Agent]
    E --> F[Actualiza documentación / changelog / decisiones]
    F --> G[Promoción manual]
```

El valor no está en que el Developer escriba código. Eso ya lo hacen muchas herramientas.

El valor está en que:

- el Developer trabaje contra una SOT;
- el Reviewer revise contra evidencia, contratos y gates;
- el Maintainer mantenga documentación, decisiones y coherencia del proyecto;
- el humano conserve la promoción final.

Este flujo debería ser el núcleo de la demo.

## 11. Lo que OrchAId no debería intentar todavía

Para mantener foco, OrchAId no debería intentar en la fase actual:

- ser una plataforma SaaS completa;
- tener integración perfecta con todas las fuentes corporativas;
- automatizar despliegues complejos;
- sustituir completamente a GitHub Copilot, Codex o VS Code Agents;
- construir una UI enorme antes de validar el flujo;
- meter GraphRAG si todavía no hay una SOT y un caso repo-first sólido;
- crear una ontología demasiado ambiciosa antes de validar entidades y relaciones realmente útiles;
- prometer autonomía completa de agentes.

El riesgo principal ahora mismo es el sobre-diseño. La solución tiene buenas piezas, pero puede volverse demasiado abstracta si no se aterriza en una prueba clara.

## 12. Fase 1 recomendada

La fase 1 debería centrarse en demostrar un flujo completo, pequeño y serio. La vía más pragmática es usar **Codex para construir esa primera versión**, siempre que el estado del sistema no dependa de la memoria de Codex sino de artefactos versionados.

Objetivo:

> A partir de un repo existente y una entrada documental mínima, generar una SOT operativa, crear un mesh de agentes y ejecutar una tarea controlada con revisión y actualización documental.

Alcance recomendado:

1. seleccionar un repo de prueba;
2. hacer discovery estructural del repo;
3. clasificar evidencias con la taxonomía definida;
4. generar una SOT mínima;
5. identificar gaps, contradicciones y preguntas abiertas;
6. generar perfiles/agentes desde la SOT;
7. ejecutar una tarea pequeña;
8. pasar gates;
9. revisar cambios;
10. actualizar documentación;
11. dejar promoción manual.

Entregables de fase 1:

- SOT inicial del proyecto;
- informe de evidencia/readiness;
- agent mesh generado;
- tarea ejecutada;
- revisión documentada;
- changelog o decision log;
- demo reproducible;
- README que explique el flujo completo.

Criterio de éxito:

> Una persona externa debería poder ver la demo y entender que OrchAId no es “otro chatbot”, sino una capa que convierte evidencia en ejecución agentic gobernada.

## 13. Uso de Codex para crear una primera versión

Una pieza reciente que debe incorporarse al estado actual es el uso de **Codex como acelerador para construir la primera versión real de OrchAId**.

La idea no es sustituir OrchAId por Codex. La lectura correcta es:

> **OrchAId sigue siendo la capa de gobierno determinista; Codex se usa como runtime/conductor práctico para materializar la V0/V1.**

Esto permite avanzar sin construir desde el primer día una plataforma completa de orquestación, UI, workers y runtime propio. Codex puede escribir código, reorganizar el repo, crear prompts, generar artefactos y ejecutar tareas acotadas. Pero las decisiones, el estado y la autoridad del sistema no deberían vivir en la memoria de una sesión de Codex.

### 13.1 Rol correcto de Codex

Codex debería actuar como:

- **constructor inicial** del repo y de la estructura V1;
- **ejecutor asistido** de tareas pequeñas contra una SOT;
- **herramienta de refactor y generación** de agentes, prompts, skills, validadores y documentación;
- **runtime provisional** para demostrar el flujo end-to-end;
- **interfaz práctica de trabajo** mientras OrchAId todavía no tiene Studio propio.

Codex no debería actuar como:

- fuente de verdad del proyecto;
- aprobador final de decisiones;
- orquestador soberano;
- memoria persistente del sistema;
- sustituto de gates deterministas;
- agente autónomo con capacidad de promocionar cambios sin revisión humana.

La distinción es importante. Si Codex decide, recuerda y aprueba por sí solo, OrchAId se diluye. Si Codex ejecuta contra una SOT versionada, entonces OrchAId conserva su valor diferencial.

### 13.2 Problema detectado: pérdida de contexto

Ya se ha visto un problema práctico: se puede montar un mesh de agentes con routing, prompts, skills y handoff en Codex, pero el contexto de sesión se pierde o se degrada.

Por eso la primera versión no debería depender de que Codex “recuerde” lo anterior. Debe apoyarse en artefactos persistentes:

- SOT versionada;
- evidence bundle;
- blackboard por ejecución;
- handoff files entre agentes;
- run log;
- decision log;
- task state;
- reportes de gates;
- cambios en Git.

La regla de diseño debería ser:

> **Codex puede leer y escribir artefactos, pero no ser el lugar donde vive el estado del sistema.**

### 13.3 Arquitectura mínima para una V1 con Codex

Una primera versión razonable podría vivir casi entera dentro del repo, sin plataforma externa pesada.

Estructura conceptual propuesta:

```text
.orchaid/
  sot/
    project-sot.md
    architecture-sot.md
    agent-operating-model.md
  evidence/
    evidence-index.json
    evidence-readiness-report.md
  agents/
    developer.agent.md
    reviewer.agent.md
    maintainer.agent.md
  prompts/
    bootstrap.prompt.md
    discovery.prompt.md
    generate-sot.prompt.md
    execute-task.prompt.md
    review-task.prompt.md
    maintain-docs.prompt.md
  gates/
    gate-config.yml
    validation-report.md
  runs/
    <run-id>/
      blackboard.md
      plan.md
      handoff-developer-to-reviewer.md
      handoff-reviewer-to-maintainer.md
      run-report.md
  decisions/
    decision-log.md
```

No hace falta que todo esto exista desde el primer commit. Pero sí conviene que la V1 tenga una carpeta clara donde el estado de OrchAId sea visible, versionable y revisable.

### 13.4 Flujo recomendado con Codex

El flujo práctico sería:

```mermaid
flowchart TD
    A[SOT inicial / brief de OrchAId] --> B[Prompt maestro para Codex]
    B --> C[Codex genera scaffold V1]
    C --> D[Artefactos persistentes de OrchAId]
    D --> E[Plan de ejecución]
    E --> F[Codex implementa una tarea acotada]
    F --> G[Reviewer valida contra SOT y gates]
    G --> H[Maintainer actualiza docs y decision log]
    H --> I[Promoción humana]
```

En esta V1, Codex puede ser quien ejecute físicamente gran parte del trabajo, pero siempre contra artefactos explícitos. El flujo no debería depender de una conversación larga ni de memoria implícita.

### 13.5 Alcance realista de la primera versión

La primera versión no debería intentar demostrar todos los conceptos a la vez.

Alcance recomendado:

1. crear o endurecer el repo base de OrchAId;
2. definir la estructura `.orchaid/`;
3. crear una SOT mínima del propio OrchAId;
4. crear prompts de trabajo para Codex;
5. crear un flujo de una tarea: planificar → implementar → revisar → mantener docs;
6. generar reportes de evidencia y gates;
7. dejar la promoción final como decisión humana.

El mesh inicial debería ser pequeño. Mejor empezar con:

- un **writer principal** que implementa;
- un **reviewer** que revisa contra SOT, gates y restricciones;
- un **maintainer** que actualiza documentación, changelog y decisiones.

No conviene arrancar con demasiados agentes especializados. Eso puede parecer más potente, pero aumenta la fragilidad y dificulta depurar el sistema.

### 13.6 Qué debería generar Codex primero

Orden recomendado de generación:

1. **SOT mínima de OrchAId**: qué es, qué no es, restricciones, fase actual y criterios de éxito.
2. **Operating model**: cómo trabajan Developer, Reviewer y Maintainer.
3. **Estructura de artefactos persistentes**: carpetas, naming, run logs, handoffs y decision log.
4. **Prompts base**: bootstrap, discovery, execute-task, review-task y maintain-docs.
5. **Gates mínimos**: validación de documentación, coherencia con SOT, tests/build si aplica.
6. **Demo task**: una tarea pequeña ejecutada de principio a fin.
7. **README de demo**: explicación reproducible del flujo.

Este orden evita empezar por código suelto sin contrato. Primero se define el sistema operativo de OrchAId; después se usa Codex para materializarlo.

### 13.7 Criterio de éxito específico para Codex

La prueba no debería ser “Codex ha generado muchos archivos”. Eso no demuestra OrchAId.

El criterio de éxito debería ser:

> Codex puede construir y ejecutar una primera versión de OrchAId, pero todo el estado relevante queda fuera de la sesión: en SOT, artefactos, handoffs, gates, logs y Git.

Si se consigue eso, Codex deja de ser una caja negra conversacional y pasa a ser una herramienta de ejecución dentro de un sistema gobernado.

### 13.8 Prompt maestro recomendado para iniciar la V1

El primer prompt a Codex debería pedir explícitamente que no improvise una plataforma grande, sino que cree una V1 repo-first y artifact-driven.

```text
Quiero que construyas una primera versión repo-first de OrchAId.

Contexto:
OrchAId no es un chatbot ni un simple runner de agentes. Es una capa de gobernanza para desarrollo asistido por agentes. Su función es convertir evidencia del proyecto en una Source of Truth versionada y usar esa SOT para guiar tareas de desarrollo, revisión y mantenimiento.

Objetivo de esta fase:
Crear una V1 mínima, reproducible y basada en artefactos persistentes. No construyas todavía una plataforma SaaS, una UI compleja, GraphRAG ni conectores corporativos. La prioridad es demostrar el flujo end-to-end dentro del repo.

Debes crear o actualizar una estructura tipo:
.orchaid/
  sot/
  evidence/
  agents/
  prompts/
  gates/
  runs/
  decisions/

Reglas:
- La memoria de Codex no es fuente de verdad.
- Toda decisión importante debe quedar en SOT, decision log o run report.
- Todo handoff entre agentes debe escribirse como artefacto.
- La promoción final es humana.
- No inventes requisitos no respaldados por la SOT.
- Si falta información, márcala como MISSING EVIDENCE u OPEN QUESTION.
- Empieza con tres roles: Developer, Reviewer y Maintainer.
- Evita sobre-diseñar.

Entregables:
1. SOT mínima de OrchAId.
2. Operating model de agentes.
3. Estructura de carpetas `.orchaid/`.
4. Prompts base para bootstrap, discovery, ejecución, revisión y mantenimiento.
5. Gates mínimos y formato de validation report.
6. Una demo task pequeña que pueda ejecutarse de principio a fin.
7. README explicando cómo reproducir el flujo.

Antes de escribir archivos, dame un plan breve con los cambios propuestos y los artefactos que vas a crear.
```

Este prompt debe tratarse como arranque de construcción, no como definición final. Después habría que iterar con prompts más pequeños para cada bloque.

### 13.9 Decisión estratégica

La decisión recomendada es usar Codex para acelerar la primera versión, pero con una frontera clara:

> **Codex construye y ejecuta; OrchAId gobierna y deja trazabilidad.**

Esta frontera evita dos errores:

- construir demasiado runtime propio demasiado pronto;
- dejar que Codex se convierta en una sesión larga sin memoria fiable ni control verificable.

Por tanto, la V1 más sólida no es “OrchAId reemplaza a Codex”, sino:

> **OrchAId convierte Codex en una herramienta de ejecución gobernada por SOT, gates y artefactos persistentes.**


## 14. Fases futuras

### Fase 2 — OrchAId Studio e intake conversacional

Incorporar una UI tipo Studio con:

- chatbot de intake;
- edición de PDP/SOT en lienzo;
- revisión de evidencias;
- aceptación/rechazo de propuestas;
- visualización de gaps y contradicciones;
- generación asistida de agent mesh.

### Fase 3 — Ingesta documental y fuentes corporativas

Añadir conectores o procesos para:

- SharePoint;
- Confluence;
- Teams;
- emails;
- PDFs;
- documentos sueltos;
- Markdown;
- repositorios múltiples.

La prioridad no debe ser conectar muchas fuentes, sino mantener trazabilidad de qué evidencia viene de dónde.

### Fase 4 — Grafo / GraphRAG

El grafo tiene sentido cuando ya exista suficiente conocimiento estructurado.

Puede ayudar a representar:

- sistemas;
- módulos;
- decisiones;
- requisitos;
- riesgos;
- dependencias;
- agentes;
- tareas;
- artefactos;
- evidencias.

Pero no debería bloquear la fase 1. Antes de GraphRAG hace falta validar que la SOT y los gates funcionan.

### Fase 5 — Telemetría, coste y drift

Una fase madura debería medir:

- coste por agente;
- coste por prompt;
- tokens por tarea;
- fallos de gates;
- retrabajo;
- drift entre documentación y código;
- decisiones sobrescritas;
- contradicciones nuevas;
- productividad real.

Esta parte puede acabar siendo muy diferencial, porque convierte OrchAId en una herramienta de control y observabilidad del desarrollo agentic.

## 15. Decisiones abiertas

Las decisiones más importantes pendientes son:

1. **Nombre y formato final del PDP.**  
   Conviene decidir si se mantiene PDP o se renombra a algo más estándar y fácil de defender.

2. **Caso demo principal.**  
   La opción más fuerte parece ser repo existente + SOT + Developer/Reviewer/Maintainer.

3. **Nivel de UI para fase 1.**  
   Puede que una UI completa sea prematura. Una demo CLI/docs-first puede ser suficiente si el flujo queda claro.

4. **Dónde alojar la orquestación.**  
   Todavía no parece cerrada la decisión entre local, contenedores, Azure Container Apps, Kubernetes o una mezcla.

5. **Qué parte es determinista y qué parte usa LLM.**  
   Hay que evitar que todo sea prompt. Validación, escritura de outputs, parsing y gates deberían ser lo más deterministas posible.

6. **Cómo se versiona la SOT.**  
   La SOT debería vivir en el repo o en un espacio versionado, no solo en memoria de conversación.

7. **Qué significa “aprobado”.**  
   Hace falta distinguir propuesta generada, propuesta revisada, decisión aprobada y cambio promocionado.

## 16. Riesgos actuales

### Riesgo 1: sobre-diseño

Hay muchas piezas potentes: PDP, SOT, Evidence KB, Project KB, Studio, GraphRAG, agentes, gates, telemetría. El riesgo es intentar construir todo antes de demostrar el flujo mínimo.

Mitigación: fase 1 pequeña, repo-first y demo reproducible.

### Riesgo 2: lenguaje demasiado propio

Términos como PDP pueden sonar inventados. No es necesariamente malo, pero dificulta explicar el proyecto.

Mitigación: usar nombres más reconocibles o explicar PDP como una variante de Project Brief / Architecture Pack / SOT Pack.

### Riesgo 3: confundir documentación con gobernanza

Generar documentos no es suficiente. OrchAId debe demostrar que esos documentos condicionan el comportamiento de los agentes.

Mitigación: gates que fallen si el cambio no respeta la SOT.

### Riesgo 4: depender demasiado de LLM

Si toda la validación depende de prompts, el sistema será frágil.

Mitigación: validadores deterministas, contratos, schemas, reglas y tests.

### Riesgo 5: no tener una historia demo clara

La explicación puede volverse demasiado abstracta.

Mitigación: construir una narrativa simple: “este repo está mal documentado; OrchAId lo entiende, genera SOT, crea agentes y ejecuta una tarea sin perder control”.

## 17. Posicionamiento actual recomendado

Una forma clara de explicar OrchAId sería:

> OrchAId es una capa de gobernanza para desarrollo asistido por agentes. Convierte evidencia dispersa de un proyecto en una Source of Truth versionada, genera un mesh de agentes alineado con esa fuente de verdad y controla la ejecución mediante gates de revisión, documentación y calidad.

Versión más corta:

> OrchAId evita que los agentes programen “a ciegas”: primero construye una verdad operativa del proyecto y después coordina agentes contra esa verdad.

Versión más directa para demo:

> OrchAId analiza un repo y su documentación, detecta qué sabe y qué no sabe, genera una SOT y usa esa SOT para guiar agentes de desarrollo, revisión y mantenimiento.

## 18. Conclusión

El estado actual de OrchAId es prometedor, pero todavía debe cerrarse alrededor de una demo concreta.

La dirección más sólida es no intentar competir con Copilot o Codex como herramienta de generación de código, sino colocarse por encima como sistema de gobierno:

- qué evidencia existe;
- qué decisiones están aprobadas;
- qué agentes pueden actuar;
- contra qué reglas se valida;
- cómo se revisa;
- cómo se mantiene viva la documentación.

La siguiente fase debería producir una prueba end-to-end sencilla, con un repo existente, una SOT mínima, un mesh de agentes y un flujo Developer → Reviewer → Maintainer. Si esa historia funciona, el resto de piezas —Studio, GraphRAG, conectores, telemetría avanzada— tendrán una base mucho más fuerte.
