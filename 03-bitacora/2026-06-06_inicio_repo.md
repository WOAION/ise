# Bitácora — Inicio del repositorio woaion/ise

> 2026-06-06 · WOAION · El Pinar, Canelones, Uruguay

---

## Estado al abrir el repositorio

**Versión del ISE:** v0.3.0  
**Herramienta HTML:** completa, probada localmente  
**Fase de roadmap activa:** Fase 1 completada (corrección de lógica)

### Qué existe hoy

- ISE Core con 4 dimensiones (D1–D4), rango 0–100
- D4 separado en D4-a (mapa de origen) y D4-b (evolución de diseño) — resuelve la paradoja de trazabilidad dinámica
- ISE Póstumo con método por masa y por unidades clave — resuelve la rigidez para objetos electrónicos
- Herramienta HTML interactiva con 7 secciones (Doc 01–07): pasaporte, certificado de defunción, ficha de evaluación rápida, glosario, eventos y errores comunes
- Generador de ID, generador de QR, exportación a Markdown y CSV
- Persistencia de formularios en sessionStorage
- Sección de índices satélite en el pasaporte (infraestructura de UI lista)
- Columna "¿Biopolímero?" en el inventario (recolección de datos para ISE-Bio)

### Qué no existe todavía

- Objetos registrados con el ISE (primer objeto será el J5 Cargo)
- ISE-Bio v1.0 (se activa cuando haya 5 pasaportes con datos de biopolímero)
- Índices satélite implementados (solo infraestructura de UI)
- Red de trazabilidad (necesita 10+ objetos con 15+ enlaces)

---

## Decisiones tomadas al estructurar el repo

**¿Por qué `00-definicion/` separado de `01-metodologia/`?**  
La declaración de intención y el glosario son documentos conceptuales estables. Las plantillas y la herramienta HTML son artefactos que cambian con cada versión. Mantenerlos separados facilita la búsqueda y reduce ruido en los diffs.

**¿Por qué no usar GitHub Pages desde el inicio?**  
El HTML funciona perfectamente como archivo local descargado. GitHub Pages se activa cuando el repo `woaion/docs` esté listo y haya suficiente contenido para justificar una URL pública permanente. Apresurarlo crea URLs que apuntan a nada.

**¿Por qué `02-aplicaciones/j5-cargo/` vacío?**  
El ISE debe existir antes que el J5 Cargo en GitHub porque el J5 Cargo lo referencia. La carpeta reservada deja clara la intención sin forzar contenido antes de que esté listo.

**¿Por qué CC BY-SA 4.0 y no otra licencia?**  
La metodología ISE es documentación y conocimiento, no hardware ni software. CC BY-SA 4.0 garantiza que cualquier derivado permanezca abierto (copyleft) sin imponer restricciones incompatibles con el resto del stack de licencias WOAION (OIPLS v1.0).

---

## Próximo hito

Registrar el J5 Cargo como primer objeto ISE → poblar `02-aplicaciones/j5-cargo/` con su pasaporte.  
Esto también arranca el contador hacia los 5 pasaportes necesarios para activar la Fase 2 (ISE-Bio).

---

*Primera entrada de bitácora · woaion/ise · 2026-06-06*
