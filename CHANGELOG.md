# Changelog — ISE

Todos los cambios notables se documentan en este archivo.  
Formato: [Versionado semántico](https://semver.org/lang/es/) · Estilo: [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/)

---

## [0.3.0] — 2026-06-06

### Agregado
- **C1 · Generador de ID único** — botón "Generar ID" en Doc 02. Formato `WOAION-XXXX-XXXX` con caracteres sin ambigüedad.
- **C2 · Generador de QR** — aparece automáticamente al ingresar un ID en Doc 02. Apunta a `woaion.org/pasaporte/{ID}`. Descargable como PNG.
- **C3 · Exportar inventario CSV** — botón en Doc 02 para exportar la tabla de materiales como `.csv`.
- **C4 · Confirmación visual de enlace inverso** — al marcar el checkbox de trazabilidad bidireccional en Doc 04, la fila se ilumina en verde + toast de confirmación.
- **D1 · Persistencia en sessionStorage** — todos los campos del pasaporte y la ficha de evaluación se guardan automáticamente durante la sesión de navegación.
- **D2 · Sección "Índices satélite"** — sección en Doc 02 para agregar y gestionar URLs de índices satélite enlazados al pasaporte.
- Versión actualizada a v0.3.0 en título y sidebar.

---

## [0.2.1] — 2025-12-01

### Agregado
- **A1 · Exportar pasaporte a Markdown** — botón "Exportar pasaporte .md" en Doc 02.
- **A2 · Exportar ficha de evaluación a Markdown** — botón "Exportar ficha .md" en Doc 05.
- **A3 · Validación de rango en campos numéricos** — error visual (borde rojo + tooltip) si D1–D4 superan 25 o son negativos.
- **A4 · ISE total en tiempo real** — display con arco SVG que se actualiza al cambiar D1–D4 en Doc 02.
- **B1 · Descripción de D1 por umbral** — aclarado en Doc 02, Doc 05 y Doc 06 que el criterio es binario (sí/no), no proporcional.
- **B2 · D4 separado en D4-a y D4-b** — implementación de FB-05: D4-a (mapa de origen, 0–18) y D4-b (evolución de diseño, 0–7) en Doc 02 y Doc 05.
- **B3 · Nota explicativa columna Biopolímero** — aclaración en cabecera del inventario: "¿Biopolímero?" no afecta el ISE Core, es recolección de datos para ISE-Bio.
- **B4 · Selector de método ISE Póstumo** — implementación de FB-04: selector Masa / Unidades clave en Doc 04, con cálculo en tiempo real.
- Columna "¿Biopolímero?" en tabla de inventario (Doc 02 y Doc 03).
- Trazabilidad bidireccional obligatoria en Doc 04 con checklist de verificación.
- Reglas CSS de impresión A4 para Doc 05 (Ctrl+P).

---

## [0.2.0] — 2025-06-01

### Agregado
- Interfaz HTML completa con 7 secciones (Doc 01–07).
- ISE Core con 4 dimensiones: D1 Materiales, D2 Reparabilidad, D3 Muerte diseñada, D4 Trazabilidad.
- Pasaporte ISE interactivo (Doc 02) con inventario de materiales.
- Certificado de Defunción con ISE Póstumo por masa (Doc 04).
- Ficha de Evaluación Rápida con cálculo en tiempo real y pregunta reflexiva (Doc 05).
- Ejemplo completo: sensor de humedad WOAION-SENS-0042 (Doc 03).
- Glosario y fórmulas (Doc 06).
- Sidebar de navegación con responsive móvil.
- Sistema de toasts para feedback de acciones.

---

## [0.1.0] — 2025-01-01

### Agregado
- Definición inicial del ISE Core: 4 dimensiones, rango 0–100.
- Decisión de arquitectura modular (Core + satélites).
- Primeras discusiones sobre D4 y el ISE Póstumo.
- Documento de declaración de intención (precursor de Doc 01).

---

*El ISE no usa numeración de parche (X.Y.Z) porque es metodología, no software. Los cambios breaking (nuevas dimensiones o cambios de fórmula) suben el número menor (X.Y). Los ajustes de criterios dentro de una dimensión existente también suben el número menor.*
