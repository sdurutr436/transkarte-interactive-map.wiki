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

### Estructura de Sprints

Cada sprint siguió esta estructura temporal:

```
┌─────────────────────────────────────────────────────┐
│ DÍA 1: Sprint Planning (2-3 horas)                 │
│  - Revisión del Product Backlog                     │
│  - Selección de User Stories                        │
│  - Estimación de tareas                             │
│  - Creación de Sprint Backlog                       │
├─────────────────────────────────────────────────────┤
│ DÍAS 2-6: Desarrollo + Daily Scrums (15 min/día)   │
│  - Trabajo en tareas del Sprint Backlog             │
│  - Sincronización diaria                            │
---

## 🔄 Implementación de SCRUM

### Estructura de Sprints (7 días)

| Fase | Duración | Actividades |
| --- | --- | --- |
| **DÍA 1: Sprint Planning** | 2-3 horas | Revisión Product Backlog, selección User Stories, estimación, creación Sprint Backlog |
| **DÍAS 2-6: Desarrollo** | 15 min/día (Daily) | Trabajo en tareas, sincronización diaria, resolución impedimentos |
| **DÍA 7: Review + Retrospective** | 2-3 horas | Demostración incremento (1-2h), análisis mejoras (1h) |

**Razones de sprints de 1 semana:**
- ✅ Tiempo suficiente para funcionalidades pequeñas-medianas
- ✅ Feedback rápido, ajustes frecuentes
- ✅ Compatible con horarios académicos
---

## 📅 Eventos SCRUM

### 1. Sprint Planning (Día 1, 2-3h)

**Actividades:** Revisión Product Backlog → Selección User Stories → Descomposición en tareas → Estimación de horas → Asignación de responsables

**Criterios de priorización por sprint:**

| Sprint | Criterio | Justificación |
| --- | --- | --- |
| Sprint 1 | Dependencias Técnicas Secuenciales | Configuración base requería orden estricto |
| Sprint 2 | MoSCoW (Must/Should/Could) | Priorizar MVP funcional: API + traducción |
| Sprint 3 | Valor vs Esfuerzo | Quick wins: mapa interactivo básico primero |
| Sprint 4 | Feature Completo Primero | End-to-end del modo juego antes que estética |
| Sprint 5 | Correcciones → Features → Pulido | Bugs críticos primero |
| Sprint 6 | Production-Ready (DevOps First) | Infraestructura antes que UI |

---

### 2. Daily Scrum (Días 2-6, 15 min, 10:00 AM)

**Formato:** Discord/presencial | **3 preguntas:** ¿Qué hice ayer? ¿Qué haré hoy? ¿Impedimentos?

**Documentación:** Solo impedimentos significativos (ver [Daily Scrums](WIKI_Daily_Scrums.md))

**Ejemplo impedimento (Sprint 2):** API DeepL sin respuesta → Solución: Google Translate fallback (4h, nolocardeno)

---

### 3. Sprint Review (Día 7, 1-2h)

**Objetivo:** Demostrar incremento de producto y obtener feedback

**Actividades:** Demo en vivo → Revisión Sprint Backlog → Actualización Product Backlog → Decisiones

**Métricas:** Tareas completadas vs planificadas, horas reales vs estimadas, issues cerrados

Ver [Sprint Reviews](WIKI_Sprint_Reviews.md)

---

### 4. Sprint Retrospective (Día 7, 1h)

**Objetivo:** Reflexionar sobre el proceso y definir mejoras

**Formato Start-Stop-Continue:**
- 🟢 **START:** Nuevas prácticas a adoptar
- 🔴 **STOP:** Prácticas ineficientes
- 🟡 **CONTINUE:** Prácticas exitosas

**Temas:** Comunicación, herramientas, estimación, distribución tareas, calidad código

Ver [Sprint Retrospectives](WIKI_Sprint_Retrospectives.md)

#### Ejemplo de estructura de Issue:

```markdown
### User Story
Como usuario, quiero hacer clic en un país del mapa para ver la traducción

### Criterios de aceptación
- [ ] El mapa es interactivo
- [ ] Al hacer clic en un país, se abre un modal
- [ ] El modal muestra la traducción al idioma oficial del país
- [ ] Si no hay traducción, se muestra un mensaje de error

### Estimación
6 horas

### Dependencias
- Issue #12: Implementación del mapa con react-simple-maps
- Issue #15: Endpoint de traducción en backend
```

---

### 2. Sprint Backlog

**Responsable:** Development Team

Subconjunto del Product Backlog seleccionado para el sprint actual, con tareas detalladas.

#### Características:

- **Transparente:** Visible para todo el equipo en GitHub Projects
- **Dinámico:** Se actualizaba diariamente conforme avanzaba el trabajo
- **Detallado:** Cada User Story descompuesta en tareas de 2-8 horas

#### Tablero Kanban utilizado:

```
┌──────────┬──────────┬──────────┬──────────┐
│  TODO    │ IN PROG  │  REVIEW  │   DONE   │
├──────────┼──────────┼──────────┼──────────┤
│ Issue #X │ Issue #Y │ Issue #Z │ Issue #W │
│ Issue #A │          │          │ Issue #B │
│          │          │          │ Issue #C │
└──────────┴──────────┴──────────┴──────────┘
```

---

### 3. Incremento de Producto

**Definición de "Done":**

Una funcionalidad se consideraba **completada** cuando cumplía:

✅ Código implementado y funcional  
✅ Integrado en la rama `main` (tras Pull Request)  
✅ Testeado manualmente (casos de uso principales)  
✅ Sin errores críticos en consola  
✅ Responsive (móvil, tablet, escritorio)  
✅ Documentado (comentarios en código + README si aplica)  
✅ Revisado por al menos 1 compañero (code review)  

#### Incrementos entregados por sprint:

Ver tabla completa en [Planificación de Sprints](WIKI_Planificacion_Sprints.md).

---
---

## 📦 Artefactos SCRUM

### 1. Product Backlog (Responsable: Product Owner)

Lista priorizada de funcionalidades, mejoras y correcciones.

**Gestión:** GitHub Issues + GitHub Projects | **Formato:** Issues etiquetados (feature, bug, enhancement, documentation) | **Refinamiento:** Continuo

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
- Proyecto de duración limitada (6 semanas totales)
- Feedback rápido necesario por inexperiencia con el stack
- Horarios académicos: ciclos semanales más predecibles
- Menor riesgo de desviaciones grandes

---

#### 6. Testing manual (sin automatización completa)

**En SCRUM tradicional:** Testing automatizado (CI/CD) es estándar.

**Nuestra realidad:** Testing principalmente manual, con automatización parcial en Sprint 6.

**Justificación:**
- Prioridad en funcionalidades sobre infraestructura de testing
---

## 🛠️ Herramientas Utilizadas

| Categoría | Herramienta | Uso |
| --- | --- | --- |
| **Gestión** | GitHub Issues | Product Backlog |
| | GitHub Projects | Sprint Backlog (Kanban) |
| | GitHub Milestones | Agrupación por sprint |
| | GitHub Pull Requests | Code reviews |
| **Comunicación** | Discord | Daily Scrums (diario) |
| | Google Meet | Planning/Review/Retrospective (semanal) |
| | WhatsApp | Coordinación urgente |
| **Desarrollo** | Git + GitHub | Control de versiones |
| | VS Code + Live Share | Pair programming |
| | Docker | Entornos consistentes |
| | Postman | Testing API REST |
| | Chrome DevTools | Debugging frontend |

## 🎯 Lecciones Aprendidas sobre SCRUM

### ✅ Qué funcionó bien

1. **Rotación de roles**: Todos aprendieron gestión de proyecto, no solo desarrollo
2. **Sprints cortos (1 semana)**: Feedback rápido y ajustes frecuentes
3. **Daily Scrums**: Detección temprana de impedimentos
4. **Retrospectivas**: Mejora continua del proceso (ej: mejor estimación en sprints finales)
5. **GitHub Projects**: Transparencia total del progreso

### ❌ Qué mejoraríamos

---

## 🔧 Adaptaciones del Equipo

Ajustes realizados para contexto educativo:

| Adaptación | SCRUM Tradicional | Nuestra Implementación | Justificación |
| --- | --- | --- | --- |
| **Roles** | Fijos todo el proyecto | Rotativos cada sprint | Aprendizaje de gestión (ver [Roles del Equipo](WIKI_Roles_Equipo.md)) |
| **Tamaño equipo** | 5-9 personas | 3 desarrolladores | Todos participan en ceremonias, reuniones más cortas |
| **Product Owner** | Externo (stakeholders) | Rotativo interno | Decisiones democráticas, sin conflicto negocio-desarrollo |
| **Daily Scrums** | Presencial/síncrono | Asíncrono en Discord (ocasional) | Formato: ✅ Ayer / 🔨 Hoy / ⚠️ Impedimentos |
| **Duración sprints** | 2-4 semanas | 1 semana | Feedback rápido, compatible con horarios académicos |
| **Testing** | Automatizado (CI/CD) | Manual + automatización parcial (S6) | Prioridad en funcionalidades sobre infraestructura |---

## 📊 Métricas de Éxito

**Precisión en estimaciones:** 239h estimadas vs 256,35h reales = **+7,3% desviación** ✅ (excelente < 10%)

**Velocidad del equipo:**

| Sprint | Horas Plan. | Horas Reales | Eficiencia |
| --- | --- | --- | --- |
| Sprint 1 | 58 h | 60,21 h | 96,3% |
| Sprint 2 | 66 h | 71,02 h | 92,9% |
| Sprint 3 | 53 h | 56,03 h | 94,6% |
| Sprint 4 | 9 h | 9,94 h | 90,5% |
| Sprint 5 | 16 h | 17,90 h | 89,4% |
| Sprint 6 | 37 h | 41,25 h | 89,7% |

**Observación:** Mejor eficiencia en sprints 2-3 (experiencia con el stack)

---

## 🎯 Lecciones Aprendidas

**✅ Qué funcionó bien:**
1. Rotación de roles (aprendizaje gestión + desarrollo)
2. Sprints cortos (feedback rápido)
3. Daily Scrums (detección temprana impedimentos)
4. Retrospectivas (mejora continua)
5. GitHub Projects (transparencia)

**❌ Qué mejoraríamos:**
1. Testing automatizado desde Sprint 1
2. Refinamiento backlog más frecuente
3. Definition of Done más estricta
4. Documentación incremental (no acumular en S6)
5. Mejor estimación tareas DevOps (+20% buffer)