# 📋 Metodología SCRUM - Transkarte

> **Implementación de SCRUM en el proyecto Transkarte**  
> 6 Sprints | 31 Oct - 11 Dic 2025

---

## 📖 Índice

1. [Introducción](#-introducción)
2. [¿Por qué SCRUM?](#-por-qué-scrum)
3. [Implementación de SCRUM](#-implementación-de-scrum)
4. [Eventos SCRUM](#-eventos-scrum)
5. [Artefactos SCRUM](#-artefactos-scrum)
6. [Herramientas utilizadas](#-herramientas-utilizadas)
7. [Adaptaciones del equipo](#-adaptaciones-del-equipo)

---

## 🎯 Introducción

El proyecto **Transkarte** se desarrolló siguiendo la **metodología ágil SCRUM**, dividiendo el trabajo en **6 sprints de 7 días** cada uno. Esta metodología permitió al equipo adaptarse a cambios, priorizar funcionalidades y entregar valor de forma incremental.

### Datos generales del proyecto

| Aspecto | Detalle |
|---------|---------|
| **Duración total** | 42 días (6 semanas) |
| **Sprints** | 6 sprints de 7 días |
| **Tamaño del equipo** | 3 desarrolladores |
| **Roles rotativos** | Sí (cada sprint) |
| **Ceremonias SCRUM** | Daily Scrum, Sprint Planning, Sprint Review, Sprint Retrospective |

---

## 🤔 ¿Por qué SCRUM?

El equipo eligió SCRUM por las siguientes razones:

### ✅ Ventajas identificadas

1. **Flexibilidad ante cambios**: Permitió adaptarse a nuevos requisitos (ej: añadir modos de juego en Sprint 4 y 5)
2. **Entregas incrementales**: Cada sprint produjo un entregable funcional
3. **Visibilidad del progreso**: Reuniones diarias y revisiones de sprint mantuvieron al equipo alineado
4. **Mejora continua**: Las retrospectivas permitieron identificar problemas y ajustar procesos
5. **Aprendizaje en equipo**: Ideal para un proyecto educativo con tecnologías nuevas (MERN stack)

### 🎯 Adecuación al proyecto

- **Proyecto de duración media** (6 semanas): Ideal para sprints de 1 semana
- **Equipo pequeño** (3 personas): Comunicación directa sin overhead
- **Requisitos evolutivos**: Las funcionalidades se definieron progresivamente
- **Tecnologías nuevas**: SCRUM facilitó el aprendizaje iterativo (Sprint 1 dedicado a formación)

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
│  - Resolución de impedimentos                       │
├─────────────────────────────────────────────────────┤
│ DÍA 7: Sprint Review + Sprint Retrospective        │
│  - Review: Demostración del incremento (1-2 h)      │
│  - Retrospective: Análisis de mejoras (1 h)         │
└─────────────────────────────────────────────────────┘
```

### Duración de los sprints

**Sprints de 7 días (1 semana)** fueron elegidos porque:
- ✅ Suficiente tiempo para completar funcionalidades pequeñas-medianas
- ✅ Feedback rápido y ajustes frecuentes
- ✅ Compatible con horarios académicos del equipo
- ✅ Reduce el riesgo de desviaciones significativas

---

## 📅 Eventos SCRUM

### 1. Sprint Planning

**Frecuencia:** Inicio de cada sprint (Día 1)  
**Duración:** 2-3 horas  
**Participantes:** Todo el equipo

#### Actividades realizadas:

1. **Revisión del Product Backlog**: El Product Owner presentaba las prioridades
2. **Selección de User Stories**: El equipo elegía qué funcionalidades abordar
3. **Descomposición en tareas**: Cada User Story se dividía en tareas técnicas
4. **Estimación**: Se estimaban horas por tarea (reflejado en el presupuesto)
5. **Asignación de responsables**: Distribución según expertise y carga de trabajo
6. **Definición de criterio de priorización**: Cada sprint usó un criterio diferente (ver [Planificación de Sprints](WIKI_Planificacion_Sprints.md))

#### Criterios de priorización utilizados:

| Sprint | Criterio | Justificación |
|--------|----------|---------------|
| Sprint 1 | **Dependencias Técnicas Secuenciales** | Configuración base requería orden estricto |
| Sprint 2 | **MoSCoW** (Must/Should/Could) | Priorizar MVP funcional: API + traducción |
| Sprint 3 | **Valor vs Esfuerzo** | Quick wins: mapa interactivo básico primero |
| Sprint 4 | **Feature Completo Primero** | End-to-end del modo juego antes que estética |
| Sprint 5 | **Correcciones → Features → Pulido** | Bugs críticos primero, luego nuevas features |
| Sprint 6 | **Production-Ready (DevOps First)** | Infraestructura y estabilidad antes que UI |

---

### 2. Daily Scrum (Reunión Diaria)

**Frecuencia:** Diaria (Días 2-6 del sprint)  
**Duración:** 15 minutos máximo  
**Horario:** 10:00 AM (horario fijo)  
**Formato:** Remoto (Discord) o presencial según disponibilidad

#### Estructura de la reunión:

Cada miembro del equipo respondía **3 preguntas**:

1. **¿Qué hice ayer?** → Progreso realizado
2. **¿Qué haré hoy?** → Compromiso del día
3. **¿Tengo algún impedimento?** → Bloqueos o problemas

#### Documentación:

Solo se documentaron **impedimentos significativos** que bloqueaban el progreso (ver [Daily Scrums](WIKI_Daily_Scrums.md)).

**Ejemplo de impedimento significativo (Sprint 2):**
- **Problema:** API de DeepL no respondía (límite de caracteres alcanzado)
- **Solución:** Implementar Google Translate como fallback
- **Responsable:** nolocardeno
- **Tiempo de resolución:** 4 horas

---

### 3. Sprint Review

**Frecuencia:** Final de cada sprint (Día 7, 1ª parte)  
**Duración:** 1-2 horas  
**Participantes:** Todo el equipo + stakeholders (cuando aplicaba)

#### Objetivo:

Demostrar el **incremento de producto** completado durante el sprint y obtener feedback.

#### Actividades realizadas:

1. **Demostración en vivo** del software funcional
2. **Revisión del Sprint Backlog**: Qué se completó y qué no
3. **Actualización del Product Backlog**: Ajustar prioridades para el siguiente sprint
4. **Feedback y decisiones**: Cambios en funcionalidades según aprendizajes

#### Métricas presentadas:

- Tareas completadas vs. planificadas
- Horas reales vs. estimadas
- Funcionalidades entregadas
- Issues cerrados en GitHub

**Documentación:** Ver resumen de cada Sprint Review en [Sprint Reviews](WIKI_Sprint_Reviews.md).

---

### 4. Sprint Retrospective

**Frecuencia:** Final de cada sprint (Día 7, 2ª parte)  
**Duración:** 1 hora  
**Participantes:** Solo el Development Team

#### Objetivo:

Reflexionar sobre el **proceso de trabajo** y definir **acciones de mejora** para el siguiente sprint.

#### Formato utilizado (Start-Stop-Continue):

```
┌─────────────────────────────────────────────────────┐
│ 🟢 START (Empezar a hacer)                          │
│  → Nuevas prácticas o herramientas a adoptar        │
├─────────────────────────────────────────────────────┤
│ 🔴 STOP (Dejar de hacer)                            │
│  → Prácticas ineficientes o problemáticas           │
├─────────────────────────────────────────────────────┤
│ 🟡 CONTINUE (Seguir haciendo)                       │
│  → Prácticas exitosas que funcionan bien            │
└─────────────────────────────────────────────────────┘
```

#### Temas típicos tratados:

- Comunicación del equipo
- Herramientas y procesos
- Estimación de tiempos
- Distribución de tareas
- Calidad del código
- Documentación

**Documentación:** Ver retrospectivas completas en [Sprint Retrospectives](WIKI_Sprint_Retrospectives.md).

---

## 📦 Artefactos SCRUM

### 1. Product Backlog

**Responsable:** Product Owner (rol rotativo)

Lista priorizada de todas las funcionalidades, mejoras y correcciones del producto.

#### Gestión del Product Backlog:

- **Herramienta:** GitHub Issues + GitHub Projects
- **Formato:** Issues etiquetados por tipo (feature, bug, enhancement, documentation)
- **Priorización:** Ordenado según valor de negocio y dependencias técnicas
- **Refinamiento:** Continuo durante todo el proyecto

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

## 🛠️ Herramientas Utilizadas

### Gestión de Proyecto

| Herramienta | Uso | Responsable |
|-------------|-----|-------------|
| **GitHub Issues** | Product Backlog (listado de tareas) | Product Owner |
| **GitHub Projects** | Sprint Backlog (tablero Kanban) | Scrum Master |
| **GitHub Milestones** | Agrupación de issues por sprint | Scrum Master |
| **GitHub Pull Requests** | Code reviews y control de calidad | Development Team |

### Comunicación

| Herramienta | Uso | Frecuencia |
|-------------|-----|------------|
| **Discord** | Daily Scrums y comunicación asíncrona | Diaria |
| **Google Meet** | Sprint Planning, Review, Retrospective | Semanal (inicio/fin sprint) |
| **WhatsApp** | Coordinación rápida y urgencias | Según necesidad |

### Desarrollo

| Herramienta | Uso |
|-------------|-----|
| **Git + GitHub** | Control de versiones y colaboración |
| **VS Code + Live Share** | Pair programming y debugging colaborativo |
| **Docker** | Entornos de desarrollo consistentes |
| **Postman** | Testing de API REST |
| **Chrome DevTools** | Debugging frontend |

---

## 🔧 Adaptaciones del Equipo

### Desviaciones respecto a SCRUM puro

El equipo realizó las siguientes **adaptaciones** de SCRUM para ajustarse al contexto educativo:

#### 1. Roles rotativos

**En SCRUM tradicional:** Los roles (Product Owner, Scrum Master) son fijos durante todo el proyecto.

**Nuestra adaptación:** Los roles rotaban cada sprint para que todos experimentaran diferentes responsabilidades.

**Justificación:** Proyecto educativo donde el aprendizaje de gestión es tan importante como el desarrollo técnico.

**Tabla de rotación:** Ver [Roles del Equipo](WIKI_Roles_Equipo.md).

---

#### 2. Equipo pequeño (3 personas)

**En SCRUM tradicional:** Equipos de 5-9 personas.

**Nuestra realidad:** Solo 3 desarrolladores.

**Adaptaciones necesarias:**
- Todos los miembros participaban en todas las ceremonias
- No había roles exclusivos (todos desarrollaban)
- El Scrum Master también desarrollaba (no solo facilitaba)
- Las reuniones eran más cortas y directas

---

#### 3. Sin Product Owner externo

**En SCRUM tradicional:** El Product Owner representa a los stakeholders y define el producto.

**Nuestra adaptación:** Rol rotativo dentro del equipo, basándose en requisitos académicos y visión consensuada.

**Cómo funcionó:**
- Decisiones de producto se tomaban democráticamente
- El Product Owner del sprint organizaba prioridades, pero con input del equipo completo
- No había conflictos entre "negocio" y "desarrollo" (mismo equipo)

---

#### 4. Daily Scrums asíncronos (ocasionalmente)

**En SCRUM tradicional:** Reunión diaria presencial/sincrónica obligatoria.

**Nuestra adaptación:** Cuando los horarios académicos lo impedían, se usaban Daily Scrums asíncronos en Discord.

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
- Aprendizaje del stack más importante que DevOps avanzado
- Testing automatizado se introdujo progresivamente (Sprint 6)

---

## 📊 Métricas de Éxito de la Metodología

### Precisión en estimaciones

| Métrica | Valor |
|---------|-------|
| **Horas estimadas totales** | 239 h |
| **Horas reales totales** | 256,35 h |
| **Desviación** | +7,3% |
| **Conclusión** | ✅ Estimaciones muy precisas (< 10%) |

### Velocidad del equipo por sprint

| Sprint | Horas Planificadas | Horas Reales | Eficiencia |
|--------|-------------------|--------------|------------|
| Sprint 1 | 58 h | 60,21 h | 96,3% |
| Sprint 2 | 66 h | 71,02 h | 92,9% |
| Sprint 3 | 53 h | 56,03 h | 94,6% |
| Sprint 4 | 9 h | 9,94 h | 90,5% |
| Sprint 5 | 16 h | 17,90 h | 89,4% |
| Sprint 6 | 37 h | 41,25 h | 89,7% |

**Observación:** La eficiencia mejoró en sprints centrales (2-3) al ganar experiencia con el stack.

---

## 🎯 Lecciones Aprendidas sobre SCRUM

### ✅ Qué funcionó bien

1. **Rotación de roles**: Todos aprendieron gestión de proyecto, no solo desarrollo
2. **Sprints cortos (1 semana)**: Feedback rápido y ajustes frecuentes
3. **Daily Scrums**: Detección temprana de impedimentos
4. **Retrospectivas**: Mejora continua del proceso (ej: mejor estimación en sprints finales)
5. **GitHub Projects**: Transparencia total del progreso

### ❌ Qué mejoraríamos

1. **Testing automatizado desde Sprint 1**: Evitaría acumular testing en Sprint 6
2. **Refinamiento del backlog más frecuente**: Algunas tareas se descomponían tarde
3. **Definition of Done más estricta**: En sprints iniciales faltó rigor en code reviews
4. **Documentación continua**: Se acumuló documentación en Sprint 6 (debió ser incremental)
5. **Estimación de tareas de DevOps**: Subestimadas consistentemente (+20%)

---

## 📚 Referencias y Recursos

### Documentación SCRUM oficial
- [Scrum Guide](https://scrumguides.org/) (versión 2020)
- [Manifesto Ágil](https://agilemanifesto.org/)

### Herramientas recomendadas
- [GitHub Projects](https://docs.github.com/es/issues/planning-and-tracking-with-projects)
- [Trello](https://trello.com/) (alternativa visual)
- [Jira](https://www.atlassian.com/software/jira) (para proyectos más grandes)

---

## 🔗 Navegación

- [← Volver a Home](WIKI_HOME.md)
- [→ Ver Roles del Equipo](WIKI_Roles_Equipo.md)
- [→ Ver Planificación de Sprints](WIKI_Planificacion_Sprints.md)

---

*Documentado por el equipo de Transkarte - Diciembre 2025*