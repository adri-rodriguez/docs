# OrchAId - Documentación

**Fecha:** 29 de junio de 2026  
**Estado:** demo/research project en consolidación  
**Enfoque actual:** gobernanza de desarrollo asistido por agentes, basada en evidencia, SOT y validación.

## Resumen Ejecutivo

OrchAId no debe entenderse como un simple "runner" de agentes ni como un producto SaaS cerrado. Es una **capa de gobernanza para desarrollo agentic**.

La idea central es:

> Convertir información dispersa de un proyecto en una definición validada, generar una Source of Truth operativa y, desde ahí, coordinar agentes de desarrollo, revisión y mantenimiento con gates deterministas.

La pieza diferencial es el flujo:

**evidencia → definición del proyecto → SOT → mesh de agentes → ejecución controlada → revisión → promoción manual.**

## Qué Problema Intenta Resolver

OrchAId ataca el problema de que los agentes de desarrollo pueden ser útiles para tareas individuales, pero tienden a fallar cuando el proyecto necesita:

- mantener contexto entre muchas sesiones;
- distinguir hechos observados de suposiciones;
- trabajar sobre repositorios existentes;
- respetar decisiones de arquitectura previas;
- actualizar documentación y código de forma coherente;
- coordinar roles como developer, reviewer y maintainer;
- evitar que cada agente "redescubra" el proyecto desde cero;
- reducir drift entre requisitos, documentación, código y tests.

## Conceptos Principales

### Evidence Knowledge Base

Representa la información disponible antes de programar o modificar el proyecto.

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

### Project Knowledge Base

Representa el conocimiento vivo del proyecto durante el desarrollo.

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

### SOT — Source of Truth

La **SOT** es la fuente de verdad operativa del proyecto.

No es un documento decorativo. Es el contrato contra el que los agentes deben trabajar.

## Flujo Macro

```
Fuentes dispersas
  → Evidence Collection
  → Evidence Readiness Assessment
  → Project Definition
  → Gap Analysis
  → Conversación iterativa
  → SOT aprobada
  → Agent Mesh
  → Ejecución de tareas
  → Reviewer
  → Maintainer
  → Promoción manual
```

## Modos de Entrada

### New Project

Sirve para validar instalación, routing, perfiles, gates y generación inicial de estructura.

### Existing Project

Es el modo más valioso para una demo real. Permite demostrar discovery del repo, detección de estructura real, contraste entre documentación y código, e identificación de contradicciones.

### Brief-Driven Mode

Permite empezar desde un documento o brief inicial sin repo completo.

## Agentes y Flujo de Trabajo

El flujo más diferencial es:

```
SOT / tarea aprobada
  → Developer Agent
  → Reviewer Agent
  → ¿Cumple SOT y gates?
  → Maintainer Agent
  → Actualiza documentación
  → Promoción manual
```

El valor no está en que el Developer escriba código, sino en que:

- el Developer trabaje contra una SOT;
- el Reviewer revise contra evidencia, contratos y gates;
- el Maintainer mantenga documentación, decisiones y coherencia;
- el humano conserve la promoción final.

## Fase 1 Recomendada

Enfocarse en demostrar un flujo completo, pequeño y serio:

1. Seleccionar un repo de prueba
2. Hacer discovery estructural del repo
3. Clasificar evidencias
4. Generar una SOT mínima
5. Identificar gaps y contradicciones
6. Generar agentes desde la SOT
7. Ejecutar una tarea pequeña
8. Pasar gates
9. Revisar cambios
10. Actualizar documentación
11. Dejar promoción manual

## Posicionamiento

> OrchAId es una capa de gobernanza para desarrollo asistido por agentes. Convierte evidencia dispersa de un proyecto en una Source of Truth versionada, genera un mesh de agentes alineado con esa verdad y coordina trabajo con gates deterministas.

Versión más corta:

> OrchAId evita que los agentes programen "a ciegas": primero construye una verdad operativa del proyecto y después coordina agentes contra esa verdad.

---

[← Back to index](../)
