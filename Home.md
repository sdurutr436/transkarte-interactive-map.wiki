# 🏠 Wiki de Transkarte - Home

> **Bienvenido a la Wiki oficial del proyecto Transkarte**  
> Documentación completa de metodología, planificación y gestión del proyecto

---

## 🌍 Presentación del Proyecto

**Transkarte** es una aplicación web educativa interactiva que combina geografía y aprendizaje lingüístico de manera visual y divertida. Permite a los usuarios explorar el mundo a través de los idiomas mediante un mapa interactivo.

### 🎯 Funcionalidades principales:

- **🌍 Modo Traducción**: Traduce palabras o frases al idioma oficial de cualquier país seleccionado en el mapa mundial
- **🎯 Modo Adivinar Idioma**: Minijuego educativo para identificar países a partir de frases en su idioma oficial
- **🚩 Modo Adivinar Bandera**: Minijuego donde debes localizar países en el mapa basándote en su bandera nacional

### 📊 Datos del Proyecto

| Aspecto | Detalle |
|---------|---------|
| **Nombre** | Transkarte (anteriormente "Tradumap") |
| **Equipo** | Sergio Durán Utrera, Manolo Cárdeno Sánchez, Francisco José Redondo González |
| **Duración** | 6 sprints (31 Oct - 11 Dic 2025) |
| **Metodología** | SCRUM (Desarrollo Ágil) |
| **Stack** | MERN (MongoDB, Express, React, Node.js) |
| **Inversión total** | 8.373,95 € (256,35 horas de desarrollo) |

---

## 🗺️ Guía de Navegación por la Wiki

Esta Wiki está organizada en las siguientes secciones para facilitar el acceso a toda la documentación del proyecto:

### 📚 Secciones Principales

#### 1. **[Metodología SCRUM](Metodología-SCRUM)**
- Cómo implementamos SCRUM en el proyecto
- Eventos SCRUM realizados
- Roles y responsabilidades
- Herramientas utilizadas (GitHub Projects, Discord, reuniones síncronas)

#### 2. **[Roles del Equipo](Roles-del-Equipo)**
- Tabla completa de roles rotativos por sprint
- Rotación de Product Owner, Scrum Master y Development Team
- Justificación de las asignaciones

#### 3. **[Planificación de Sprints](Planificación-de-Sprints)**
- Tabla resumen de los 6 sprints con fechas, objetivos y entregables
- Desglose detallado por sprint
- Issues completados y métricas de tiempo

#### 4. **[Actas de Reuniones](Actas-de-Reuniones)**
Dividida en tres subsecciones:

- **[Daily Scrums](Daily-Scrums)**: Impedimentos significativos y bloqueos críticos
- **[Sprint Reviews](Sprint-Reviews)**: Resumen de funcionalidades completadas en cada sprint
- **[Sprint Retrospectives](Sprint-Retrospectives)**: Análisis de "Qué funcionó bien" y "Qué mejorar"

#### 5. **[Gestión de Recursos y Tiempos](Gestión-de-Recursos-y-Tiempos)**
- Asignación de tareas mediante GitHub Projects
- Estimación vs. Realidad (comparativa de horas)
- Gestión de la carga de trabajo
- Herramientas de seguimiento temporal

---

## 📖 Documentación Adicional del Proyecto

Además de la documentación de gestión, el proyecto cuenta con:

### 📄 Documentos Técnicos

| Documento | Descripción | Ubicación |
|-----------|-------------|-----------|
| **README.md** | Documentación principal con instrucciones de instalación y uso | `/README.md` |
| **README_CONFIG.md** | Guía de configuración avanzada | `/README_CONFIG.md` |
| **Viabilidad Técnica** | Análisis de tecnologías y arquitectura | `/docs/viabilidad-tecnica.md` |

### 📄 Documentos de Negocio

| Documento | Descripción | Ubicación |
|-----------|-------------|-----------|
| **Presupuesto** | Desglose económico completo con ROI y análisis de escenarios | `/docs/presupuesto.md` |
| **Objetivos y Alcance** | Definición SMART y MVP | `/docs/objetivos-alcance.md` |
| **Estructura Organizativa** | Organigrama y escalabilidad futura | `/docs/estructura-organizativa.md` |
| **Legislación** | Cumplimiento normativo (RGPD, accesibilidad, propiedad intelectual) | `/docs/legislacion.md` |
| **Análisis de Competencia** | Estudio de mercado y diferenciación | `/docs/analisis-competencia.md` |
| **Financiación** | Modelos de monetización y estrategias de inversión | `/docs/financiacion.md` |
| **Recursos** | Tecnologías, APIs y servicios externos utilizados | `/docs/recursos.md` |
| **Problema** | Identificación del problema que resuelve Transkarte | `/docs/problema.md` |

---

## 🚀 Resumen Ejecutivo del Proyecto

### Tecnologías Utilizadas

```
Frontend:
├── React 18+ (TypeScript)
├── Vite (Build Tool)
├── react-simple-maps (Mapas interactivos)
└── CSS moderno con modo oscuro

Backend:
├── Node.js 20
├── Express.js (API REST)
├── MongoDB 7.0 (Base de datos)
└── Mongoose (ODM)

APIs Externas:
├── DeepL Translator (traducción premium)
├── Google Translate (fallback gratuito)
└── Franc (detección de idioma)

DevOps:
├── Docker & Docker Compose
├── Railway (Hosting)
└── Git/GitHub (Control de versiones)
```

### Métricas del Proyecto

| Métrica | Valor |
|---------|-------|
| **Duración total** | 42 días (6 sprints de 7 días) |
| **Horas estimadas** | 239 horas |
| **Horas reales** | 256,35 horas |
| **Desviación** | +7,3% (excelente precisión) |
| **Líneas de código** | ~8.000 LOC (aprox.) |
| **Issues completados** | 50+ issues |
| **Commits** | 200+ commits |
| **Países soportados** | 195 países con traducción |

---

## 🎯 Objetivos SMART Alcanzados

| Objetivo | Estado | Descripción |
|----------|--------|-------------|
| **Specific** | ✅ | Aplicación web interactiva con mapa mundial + sistema de traducción automática |
| **Measurable** | ✅ | Traducciones correctas en **195 países** (superó el objetivo de 50) |
| **Achievable** | ✅ | Stack MERN + APIs de traducción (DeepL, Google Translate) + react-simple-maps |
| **Relevant** | ✅ | Facilita comprensión intercultural y aprendizaje lingüístico visual |
| **Time-bound** | ✅ | MVP funcional en **6 semanas** (42 días) con despliegue completo |

---

## 📌 Características Destacadas del Proyecto

### ✨ Funcionalidades Implementadas

#### Modo Traducción 🌍
- Traducción instantánea al hacer clic en cualquier país
- Detección automática del idioma de origen
- Caché inteligente de traducciones (MongoDB)
- Soporte para 195 países y +80 idiomas

#### Modos de Juego 🎮
- **Adivinar Idioma**: 3 países aleatorios, identifica el correcto por su idioma
- **Adivinar Bandera**: Localiza el país correcto en el mapa según su bandera
- Sistema de puntuación y estadísticas

#### Experiencia de Usuario 🎨
- Diseño moderno con modo oscuro
- Mapa interactivo con zoom y navegación
- Animaciones suaves y transiciones
- Interfaz multiidioma (Español/Inglés)
- Responsive design (móvil, tablet, escritorio)

#### Arquitectura Técnica 🏗️
- Dockerización completa (multi-stage builds)
- API REST documentada
- Sistema de caché optimizado
- Gestión de errores robusta
- Variables de entorno seguras

---

## 🏆 Logros y Resultados

### Éxitos del Proyecto

✅ **Metodología ágil exitosa**: Desviación de solo +7,3% en estimaciones  
✅ **Stack tecnológico moderno**: MERN con TypeScript  
✅ **Dockerización completa**: Despliegue reproducible  
✅ **3 modos funcionales**: Traducción + 2 juegos educativos  
✅ **195 países soportados**: Cobertura mundial completa  
✅ **Optimización avanzada**: Imágenes Docker reducidas de 1.2 GB a 180 MB  
✅ **Documentación exhaustiva**: 10+ documentos técnicos y de negocio  

### Aprendizajes Clave

🎓 **Gestión de tiempo**: Estimaciones precisas en 92,7% de los casos  
🎓 **Trabajo en equipo**: Rotación de roles efectiva cada sprint  
🎓 **Tecnologías nuevas**: Dominio del stack MERN y Docker  
🎓 **Metodología ágil**: SCRUM aplicado correctamente desde el inicio  
🎓 **Testing**: Importancia de pruebas continuas (no acumular al final)  

---

## 🔗 Enlaces Rápidos

### Repositorio y Código
- 🔗 [Repositorio GitHub](https://github.com/sdurutr436/ProyectoIntermodular-MapaInteractivo)
- 🔗 [GitHub Projects (Gestión de tareas)](https://github.com/users/sdurutr436/projects/X)
- 🔗 [Issues completados](https://github.com/sdurutr436/ProyectoIntermodular-MapaInteractivo/issues?q=is%3Aissue+is%3Aclosed)

### Despliegue
- 🌐 [Aplicación en producción (Railway)](https://transkarte.up.railway.app) *(si aplica)*
- 🐳 [Docker Hub](https://hub.docker.com/r/sdurutr436/transkarte) *(si aplica)*

### Comunicación del Equipo
- 💬 Discord: Canal privado del equipo
- 📧 Contacto: *(correos del equipo si son públicos)*

---

## 📞 Información de Contacto

### Equipo de Desarrollo

| Miembro | GitHub | Rol Principal |
|---------|--------|---------------|
| **Sergio Durán Utrera** | [@sdurutr436](https://github.com/sdurutr436) | Full Stack Developer |
| **Manolo Cárdeno Sánchez** | [@nolocardeno](https://github.com/nolocardeno) | Full Stack Developer |
| **Francisco J. Redondo González** | [@Fjrg0309](https://github.com/Fjrg0309) | Full Stack Developer |

---

## 📝 Cómo Contribuir a la Wiki

Esta Wiki es un documento vivo que se actualiza a medida que el proyecto evoluciona. Si deseas contribuir:

1. **Edita directamente**: Usa el botón "Edit" en cada página de la Wiki
2. **Sugiere cambios**: Abre un Issue en el repositorio con etiqueta `documentation`
3. **Mantén el formato**: Sigue la estructura y estilo Markdown establecido
4. **Revisa antes de guardar**: Verifica que los enlaces funcionen correctamente

---

## 🔄 Historial de Actualizaciones

| Fecha | Versión | Cambios |
|-------|---------|---------|
| 06 Dic 2025 | 1.0 | Creación inicial de la Wiki Home con estructura completa |
| *(futuras)* | 1.1+ | Actualizaciones tras el despliegue y feedback de usuarios |

---

## ❓ Preguntas Frecuentes (FAQ)

**¿Cómo instalo el proyecto localmente?**  
→ Consulta el [README.md principal](../README.md) con instrucciones de Docker

**¿Cómo se organizaron las tareas?**  
→ Ve a [Gestión de Recursos y Tiempos](Gestión-de-Recursos-y-Tiempos)

**¿Quién fue el Scrum Master en cada sprint?**  
→ Consulta la tabla en [Roles del Equipo](Roles-del-Equipo)

**¿Cuánto costó desarrollar el proyecto?**  
→ Revisa el [Presupuesto completo](../docs/presupuesto.md): 8.373,95 €

**¿Es viable comercialmente?**  
→ Sí, consulta los escenarios de ROI en [Presupuesto - Retorno de Inversión](../docs/presupuesto.md#-retorno-de-inversión-roi)

---

## 🎉 Agradecimientos

Este proyecto ha sido posible gracias a:

- **Nuestro equipo**: Por el compromiso y esfuerzo durante 6 sprints intensivos
- **Tecnologías open source**: React, Node.js, MongoDB, Docker y toda la comunidad MERN
- **APIs de traducción**: DeepL y Google Translate por facilitar la funcionalidad principal
- **Comunidad educativa**: Por inspirarnos a crear una herramienta de aprendizaje visual

---

<div align="center">

**🌍 Transkarte - Explora el mundo a través de los idiomas 🌍**

*Desarrollado con ❤️ por el equipo de Transkarte*

[⬆️ Volver arriba](#-wiki-de-transkarte---home)

</div>
