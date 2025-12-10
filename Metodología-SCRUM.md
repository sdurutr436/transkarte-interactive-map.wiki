# 📋 Metodología SCRUM - Transkarte

> **Implementación de SCRUM en el proyecto Transkarte**  
> 6 Sprints | 31 Oct - 11 Dic 2025

---

## 🎯 Introducción

**Transkarte** se desarrolló siguiendo **metodología ágil SCRUM** en **6 sprints de 7 días** cada uno, permitiendo entregas incrementales, adaptación a cambios y mejora continua.

| Aspecto | Detalle |
| --- | --- |
| **Duración total** | 42 días (6 semanas) |
| **Sprints** | 6 sprints de 7 días |
| **Tamaño del equipo** | 3 desarrolladores |
| **Roles rotativos** | Sí (cada sprint) |
| **Ceremonias SCRUM** | Daily Scrum, Sprint Planning, Sprint Review, Sprint Retrospective |

---

## 🤔 ¿Por qué SCRUM?

**Ventajas clave:**
- ✅ **Flexibilidad**: Adaptación a nuevos requisitos (modos de juego añadidos en Sprint 4-5)
- ✅ **Entregas incrementales**: Cada sprint produjo un entregable funcional
- ✅ **Visibilidad**: Daily Scrums y Sprint Reviews mantuvieron al equipo alineado
- ✅ **Mejora continua**: Retrospectivas permitieron ajustar procesos
- ✅ **Aprendizaje**: Ideal para proyecto educativo con tecnologías nuevas (MERN stack)

**Adecuación:**
- Proyecto de 6 semanas → Sprints de 1 semana (feedback rápido)
- Equipo pequeño (3 personas) → Comunicación directa
- Requisitos evolutivos → Funcionalidades definidas progresivamente

---

## 🔄 Implementación de SCRUM

### Estructura de Sprints (7 días)

**DÍA 1 - Sprint Planning (2-3 horas):**
- Revisión del Product Backlog
- Selección de User Stories
- Estimación de tareas
- Creación del Sprint Backlog

**DÍAS 2-6 - Desarrollo + Daily Scrums (15 min/día):**
- Trabajo en tareas del Sprint Backlog
- Sincronización diaria del equipo
- Resolución de impedimentos

**DÍA 7 - Sprint Review + Retrospective (2-3 horas):**
- Review: Demostración del incremento (1-2h)
- Retrospective: Análisis de mejoras (1h)

**¿Por qué sprints de 1 semana?**
- ✅ Tiempo suficiente para funcionalidades pequeñas-medianas
- ✅ Feedback rápido y ajustes frecuentes
- ✅ Compatible con horarios académicos
- ✅ Menor riesgo de desviaciones
---

## 📅 Eventos SCRUM

### 1. Sprint Planning (Día 1, 2-3h)

**Actividades:** Revisión Product Backlog → Selección User Stories → Descomposición en tareas → Estimación de horas → Asignación de responsables

**Criterios de priorización por sprint:**
---

## 📅 Eventos SCRUM

### 1️⃣ Sprint Planning (Día 1, 2-3h)

**Proceso:** Revisión Product Backlog → Selección User Stories → Descomposición en tareas → Estimación → Asignación

**Criterios de priorización utilizados:**

**Sprint 1:** Dependencias Técnicas Secuenciales  
→ Configuración base requería orden estricto

**Sprint 2:** MoSCoW (Must/Should/Could)  
→ Priorizar MVP funcional: API + traducción

**Sprint 3:** Valor vs Esfuerzo  
→ Quick wins: mapa interactivo básico primero

**Sprint 4:** Feature Completo Primero  
→ End-to-end del modo juego antes que estética

**Sprint 5:** Correcciones → Features → Pulido  
→ Bugs críticos primero

**Sprint 6:** Production-Ready (DevOps First)  
→ Infraestructura antes que UI

---

### 2️⃣ Daily Scrum (Días 2-6, 15 min, 10:00 AM)

**Formato:** Discord o presencial

**3 preguntas diarias:**
1. ¿Qué hice ayer?
2. ¿Qué haré hoy?
3. ¿Tengo impedimentos?

**Documentación:** Solo impedimentos significativos → Ver [Daily Scrums](WIKI_Daily_Scrums.md)

**Ejemplo (Sprint 2):** API DeepL sin respuesta → Implementar Google Translate fallback (4h, nolocardeno)

---

### 3️⃣ Sprint Review (Día 7, 1-2h)

**Objetivo:** Demostrar incremento y obtener feedback

**Actividades:**
- Demostración en vivo del software funcional
- Revisión de qué se completó y qué no
- Actualización de prioridades para siguiente sprint

**Métricas presentadas:** Tareas completadas vs planificadas, horas reales vs estimadas, issues cerrados

Ver resumen completo → [Sprint Reviews](WIKI_Sprint_Reviews.md)

---

### 4️⃣ Sprint Retrospective (Día 7, 1h)

**Objetivo:** Reflexionar y definir mejoras

**Formato Start-Stop-Continue:**
- 🟢 **START:** Nuevas prácticas a adoptar
- 🔴 **STOP:** Prácticas ineficientes
- 🟡 **CONTINUE:** Prácticas exitosas

**Temas tratados:** Comunicación, herramientas, estimación, distribución tareas, calidad código

Ver retrospectivas completas → [Sprint Retrospectives](WIKI_Sprint_Retrospectives.md)estión:** GitHub Issues + GitHub Projects | **Formato:** Issues etiquetados (feature, bug, enhancement, documentation) | **Refinamiento:** Continuo

---

### 2. Sprint Backlog (Responsable: Development Team)

Subconjunto del Product Backlog para el sprint actual con tareas detalladas (2-8h).

**Tablero Kanban:** TODO → IN PROGRESS → REVIEW → DONE | **Herramienta:** GitHub Projects

---

### 3. Incremento de Producto

**Definición de "Done":**

✅ Código funcional  
✅ Integrado en `main` (Pull Request)  
✅ Testeado manualmente  
✅ Sin errores críticos  
✅ Responsive (móvil/tablet/escritorio)  
✅ Documentado  
✅ Code review (mínimo 1 compañero)

Ver incrementos por sprint en [Planificación de Sprints](WIKI_Planificacion_Sprints.md)ily Scrums asíncronos en Discord.

**Formato asíncrono:**
```
Cada miembro publicaba en Discord (antes de las 12:00):
✅ Ayer: [tareas completadas]
🔨 Hoy: [tareas planificadas]
⚠️ Impedimentos: [bloqueos si los hay]
```

---

#### 5. Sprints de 1 semana (vs 2-4 semanas)

**En SCRUM tradicional:** Sprints de 2-4 semanas.

**Nuestra elección:** Sprints de **1 semana** (7 días).

**Razones:**
---

## 📦 Artefactos SCRUM

### 1️⃣ Product Backlog
**Responsable:** Product Owner (rol rotativo)

Lista priorizada de funcionalidades, mejoras y correcciones del producto.

- **Herramienta:** GitHub Issues + GitHub Projects
- **Formato:** Issues etiquetados (feature, bug, enhancement, documentation)
- **Refinamiento:** Continuo durante todo el proyecto

---

### 2️⃣ Sprint Backlog
**Responsable:** Development Team

Subconjunto del Product Backlog seleccionado para el sprint actual, con tareas detalladas de 2-8 horas.

- **Herramienta:** GitHub Projects (tablero Kanban)
- **Flujo:** TODO → IN PROGRESS → REVIEW → DONE
- **Actualización:** Diaria conforme avanzaba el trabajo

---

### 3️⃣ Incremento de Producto

**Definición de "Done"** (una funcionalidad estaba completa cuando cumplía):

✅ Código implementado y funcional  
✅ Integrado en rama `main` (tras Pull Request)  
✅ Testeado manualmente  
✅ Sin errores críticos en consola  
---

## 🛠️ Herramientas Utilizadas

**Gestión de Proyecto:**
- **GitHub Issues:** Product Backlog (listado de tareas)
- **GitHub Projects:** Sprint Backlog (tablero Kanban)
- **GitHub Milestones:** Agrupación de issues por sprint
- **GitHub Pull Requests:** Code reviews y control de calidad

**Comunicación:**
- **Discord:** Daily Scrums y comunicación asíncrona (diario)
---

## 🔧 Adaptaciones del Equipo

Ajustes realizados para contexto educativo:

**1. Roles rotativos**
- SCRUM tradicional: Roles fijos durante todo el proyecto
- Nuestra implementación: Rotación cada sprint
- Justificación: Aprendizaje de gestión para todos (ver [Roles del Equipo](WIKI_Roles_Equipo.md))

**2. Equipo pequeño (3 personas)**
- SCRUM tradicional: Equipos de 5-9 personas
- Nuestra implementación: 3 desarrolladores---

## 📊 Métricas de Éxito

### Precisión en estimaciones

**230 horas estimadas** vs **240,1 horas reales** = **+4,4% desviación** ✅

Conclusión: Estimaciones muy precisas (< 10% se considera excelente)

### Velocidad del equipo por sprint

| Sprint | Planificadas | Reales | Eficiencia |
|--------|-------------|--------|-----------|
| Sprint 1 | 58 h | 60,21 h | 96,3% |
| Sprint 2 | 66 h | 71,02 h | 92,9% |
| Sprint 3 | 53 h | 56,03 h | 94,6% |
| Sprint 4 | 9 h | 9,94 h | 90,5% |
| Sprint 5 | 16 h | 17,90 h | 89,4% |
| Sprint 6 | 28 h | 25 h | 112,0% |

**Observación:** Sprint 6 superó las estimaciones (112% eficiencia) al completar tareas más rápido de lo previsto gracias a la experiencia acumulada

**6. Testing manual**
- SCRUM tradicional: Testing automatizado (CI/CD) desde el inicio
- Nuestra implementación: Testing manual + automatización parcial en Sprint 6
- Justificación: Prioridad en funcionalidades sobre infraestructura de testing