# Proyecto Mapa Interactivo de Traducción - Sprints

## Sprint 1

**Fechas:** 31 Oct - 6 Nov

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Aprendizaje de React | Fjrg0309, nolocardeno, sdurutr436 |
| Aprendizaje de TypeScript | Fjrg0309, nolocardeno, sdurutr436 |
| Aprendizaje de Node.js y Express | Fjrg0309, nolocardeno, sdurutr436 |
| Aprendizaje de MongoDB y Mongoose | Fjrg0309, nolocardeno, sdurutr436 |
| Aprendizaje de Docker y Docker Compose | Fjrg0309, nolocardeno, sdurutr436 |
| Configuración de Estructura del Proyecto | Fjrg0309 |
| Configuración de Vite y TypeScript en Frontend | sdurutr436 |
| Creación de Dockerfiles Básicos | nolocardeno |
| Dockerfile para Backend | sdurutr436 |
| Configuración Completa de docker-compose.yml | nolocardeno |
| Configuración de Volúmenes Persistentes | Fjrg0309 |
| Configuración de Variables de Entorno en Docker | sdurutr436 |

**Entregable esperado:** Entorno de desarrollo configurado con Vite + TypeScript, estructura del proyecto definida, Dockerfiles básicos para backend y frontend, docker-compose.yml funcional con volúmenes persistentes y variables de entorno.

#### **Criterio de priorización:** Dependencias Técnicas Secuenciales

Orden: Estructura del proyecto → Vite/TypeScript → Dockerfiles → docker-compose → Volúmenes → Variables de entorno

*Razón: Cada capa depende de la anterior. Aprendizaje en paralelo sin bloquear*

---

## Sprint 2

**Fechas:** 7 Nov - 13 Nov

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Configuración de MongoDB en Docker | Fjrg0309 |
| Creación de Archivo de Configuración de DB | sdurutr436 |
| Diseño del Schema de Translation | Fjrg0309 |
| Implementación del Modelo Translation | nolocardeno |
| Configuración de Server.js con Express | sdurutr436 |
| Configuración de Variables de Entorno | sdurutr436 |
| Creación de Estructura de Rutas API | nolocardeno |
| Implementación de Endpoint Test Básico | sdurutr436 |
| Creación de Mapeos de Países e Idiomas | nolocardeno |
| Registro y configuración de Deepl API | nolocardeno |
| Instalación de Dependencias de Traducción | sdurutr436 |
| Implementación de Detección de Idioma con Keywords | sdurutr436 |
| Configuración Inicial de Vite React | sdurutr436 |
| Instalación de Dependencias Frontend | Fjrg0309 |
| Implementación de Traducción con DeepL | nolocardeno |
| Definición de Tipos TypeScript | sdurutr436 |
| Implementación de Google Translate Fallback | nolocardeno |
| Implementación del Componente SearchBar | Fjrg0309 |
| Implementación del Endpoint Completo de Traducción | nolocardeno |
| Implementación del Componente WorldMap | nolocardeno |
| Documentación de API Backend | Fjrg0309, nolocardeno, sdurutr436 |
| Manejo de Casos Edge | Fjrg0309 |
| Testing Exhaustivo de Traducciones | Fjrg0309 |

**Entregable esperado:** API REST funcional con endpoints de traducción, integración con DeepL y Google Translate, base de datos MongoDB configurada con schemas y caché, componentes React básicos (SearchBar, WorldMap, TranslationModal), documentación de API completa.

#### **Criterio de priorización:** MoSCoW

**Must:** MongoDB + Schema + Server.js + API DeepL + Endpoint de traducción  
**Should:** Google Translate fallback + Detección de idioma + Frontend básico  
**Could:** Mapeos + Documentación

*Razón: API funcional primero, robustez después, comodidades al final*

---

## Sprint 3

**Fechas:** 14 Nov - 20 Nov

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Integración de Franc para Detección Estadística | nolocardeno |
| Sistema de Caché con MongoDB | nolocardeno |
| Creación del Componente App Principal | Fjrg0309 |
| Integración de World Atlas GeoJSON | Fjrg0309 |
| Implementación del Componente TranslationModal | Fjrg0309 |
| Implementación de Eventos Click en Países | sdurutr436 |
| Diseño de Estilos CSS Base | sdurutr436 |
| Implementación de Controles de Zoom | sdurutr436 |
| Implementación de Responsive Design | sdurutr436 |
| Integración de ZoomableGroup | Fjrg0309 |
| Indicador Visual de Nivel de Zoom | sdurutr436 |
| Estilos Hover e Interacción de Países | nolocardeno |
| Filtrado de Antarctica | nolocardeno |

**Entregable esperado:** Mapa mundial interactivo con GeoJSON de World Atlas, sistema de zoom con controles e indicador visual, eventos de click en países funcionales, modal de traducción integrado, estilos hover e interacción, diseño responsive, detección estadística de idiomas con Franc, filtrado de territorios no relevantes.

#### **Criterio de priorización:** Valor vs Esfuerzo

**Alto valor/Bajo esfuerzo:** App + GeoJSON + Click en países + Modal  
**Alto valor/Alto esfuerzo:** Zoom + Responsive + Estilos base  
**Mejoras:** Franc + Hover + Filtros

*Razón: Quick wins primero (mapa interactivo básico), luego navegación y detalles*

---

## Sprint 4

**Fechas:** 21 Nov - 27 Nov

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Añadir estilos visuales para los países | Fjrg0309 |
| Implementación de modo oscuro | Fjrg0309 |
| Implementación Backend de nuevo modo de juego (Acertar idioma) | sdurutr436 |
| Conexión Frontend de nuevo modo de juego (Acertar idioma) | nolocardeno |
| Primer estilo nuevo modo de juego (Acertar idioma) | Fjrg0309 |
| Rediseñar menú hamburguesa | nolocardeno, sdurutr436 |
| Añadir función desplegable de modos a menú de hamburguesa | nolocardeno, sdurutr436 |

**Entregable esperado:** Modo de juego "Acertar idioma" completamente funcional (backend + frontend + estilos), modo oscuro implementado, estilos visuales mejorados para países, menú hamburguesa rediseñado con función desplegable de modos de juego.

#### **Criterio de priorización:** Feature Completo Primero

**Prioridad 1:** Backend + Frontend + Estilos del modo "Acertar idioma"  
**Prioridad 2:** Estilos visuales países  
**Prioridad 3:** Modo oscuro + Menú hamburguesa

*Razón: Funcionalidad end-to-end antes que estética*

---

## Sprint 5

**Fechas:** 28 Nov - 4 Dic

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Corrección de bloqueo de países en la traducción | nolocardeno |
| Corrección de visualización de países en nuevo modo de juego (Diseño) | sdurutr436 |
| Landing page para selección de modo inicial | Fjrg0309 |
| Guardado en cache de selección de modo | Fjrg0309 |
| Creación de botón y modal para información sobre la página | Fjrg0309 |
| Creación de diseño de la landing page y estilos del modal de información | sdurutr436 |
| Añadir botón de regreso a landing page | Fjrg0309 |
| Creación de modo multi-idioma | nolocardeno |
| Modificación de estilos de header para aceptar nuevo botón | sdurutr436 |
| Implementación Backend de nuevo modo de juego (Adivinar banderas) | nolocardeno |
| Implementación Frontend de nuevo modo de juego (Adivinar banderas) | Fjrg0309, nolocardeno |
| Creación de primera iteración de estilos de nuevo modo de juego (Adivinar banderas) | sdurutr436 |

**Entregable esperado:** Landing page con selección de modo inicial y guardado en caché, modo multi-idioma funcional, modo de juego "Adivinar banderas" completo (backend + frontend + estilos), modal de información sobre la aplicación, botón de regreso a landing page, correcciones de bloqueo y visualización de países.

#### **Criterio de priorización:** Correcciones → Features → Pulido

**Prioridad 1:** Corrección bloqueo países + visualización  
**Prioridad 2:** Landing page + Modo multi-idioma + Backend/Frontend "Adivinar banderas"  
**Prioridad 3:** Diseños landing + modal info + estilos header

*Razón: Bugs críticos primero, luego features de alto impacto, después UX*

---

## Sprint 6

**Fechas:** 5 Dic - 11 Dic

### Objetivos y Entregables

| Tarea | Responsables |
|-------|-------------|
| Documentación general del proyecto | Fjrg0309, nolocardeno, sdurutr436 |
| Dockerfile Multi-stage para Frontend (Docker) | Fjrg0309 |
| Optimización de Build del Frontend (Docker) | Fjrg0309 |
| Optimización de Imágenes Docker (Docker) | Fjrg0309, sdurutr436 |
| Implementación de Manejo de Errores | Fjrg0309, sdurutr436 |
| Ampliar idiomas disponibles de traducción | nolocardeno |
| Implementación de Health Checks (Docker) | Fjrg0309, sdurutr436 |
| Implementación de Logging en Backend (Docker) | sdurutr436 |
| Testing de Integración Completo | nolocardeno |
| Cambio de diseño de modal | nolocardeno |
| Corrección final de paleta de colores | nolocardeno |
| Añadir y creación de favicon | nolocardeno |
| Creación de .env.example | Fjrg0309 |

**Entregable esperado:** Proyecto listo para producción con Docker optimizado (multi-stage builds, health checks, logging), documentación completa del proyecto, testing de integración, manejo de errores robusto, favicon, paleta de colores corregida, modal rediseñado, idiomas de traducción ampliados.

#### **Criterio de priorización:** Production-Ready (DevOps First)

**Prioridad 1:** Dockerfile multi-stage + Optimizaciones Docker + Health checks + Logging + Manejo de errores  
**Prioridad 2:** Testing integración + Documentación + .env.example  
**Prioridad 3:** Ampliar idiomas + Diseño modal + Paleta colores + Favicon

*Razón: Infraestructura y estabilidad antes que detalles visuales*

---
