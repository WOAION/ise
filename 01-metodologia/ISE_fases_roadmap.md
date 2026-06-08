# Plan de fases para el ISE

**Roadmap WOAION** — Desde la corrección de lógica interna hasta la red distribuida de trazabilidad. Cada fase se activa cuando se cumple su criterio de entrada, no por cronología fija.

- **Estado actual:** v0.3.0 *(HTML completo, pendiente subir a GitHub)*
- **Fases planificadas:** 7
- **Items de trabajo:** 15
- **Horizonte:** 12–18 meses
- **Última revisión:** 2026-06-06

## Leyenda de colores

- 🔴 Corrección de lógica
- 🟣 Índices satélite
- 🟠 Ciclo de vida
- 🔵 Red de trazabilidad
- 🔷 Ecosistema distribuido
- 🟢 Señales y matices
- 🟡 Integración digital

## Leyenda de estado

- ✅ Implementado en HTML v0.3.0
- 🔄 En progreso
- ⏳ Pendiente de criterio de activación
- 📝 Solo especificación (no implementable aún)

## Cadena de dependencias

```
v0.3 Lógica ✅ → v0.4 Satélites → v0.5 Ciclo vida → v0.6 Red → v0.7 Ecosistema → v0.8 Señales → v0.9 Digital
```

---

## Fase 1 — Corrección de lógica (v0.3) ✅ COMPLETADA

**Cerrar problemas detectados en el modelo actual**

Dos problemas de fondo identificados durante el uso real: la paradoja de trazabilidad dinámica (D4 se infla con fallos) y la rigidez del ISE Póstumo para objetos electrónicos. Ambos resueltos e implementados en el HTML v0.3.0.

- **Activación:** ✅ Ejecutada. Implementada en HTML como parte del trabajo v0.3.0.

### FB-05 — Resolver la paradoja de trazabilidad dinámica (D4) ✅

*Tags: `Core`, `Fórmula`*

**Estado:** Implementado en HTML v0.3.0 (tarea B2 del ISE_reparaciones.md).

**Decisión implementada:** D4 separado en dos sub-puntuaciones:

- **D4-a — Calidad del mapa de origen (0–18 pts):** Se evalúa una sola vez al nacer. Mide si cada componente tiene origen identificado, si los reutilizados enlazan a pasaportes previos, y si hay QR público. No cambia con el tiempo.
- **D4-b — Registro de evolución (0–7 pts):** Solo cuentan los eventos de *modificación de diseño* (evolución intencional), no los de mantenimiento por fallo. Los fallos se registran como historial pero no suman puntos.
- **D4 total = D4-a + D4-b** (máx. 25 pts).

**Entregables completados:** D4 separado en Doc 02, Doc 05 y Doc 06 del HTML. Errores comunes actualizados (Doc 07).

### FB-04 — Flexibilidad del ISE Póstumo: masa vs. unidades ✅

*Tags: `Core`, `Fórmula`*

**Estado:** Implementado en HTML v0.3.0 (tarea B4 del ISE_reparaciones.md).

**Decisión implementada:** El diseñador elige el método al emitir el Certificado de Defunción:

- **Método Masa (por defecto):** `ISE_P = (Masa reutilizada / Masa total) × 100`. Para objetos mecánicos, estructurales, mobiliario.
- **Método Unidades Clave:** `ISE_P = (Unidades clave reutilizadas / Total unidades clave) × 100`. Para electrónica, robótica, IoT. El diseñador define qué cuenta como "unidad clave" al nacer.

**Entregables completados:** Selector de método en Doc 04, con paneles condicionales y cálculo en tiempo real.

**Pendiente de Fase 1:** La discusión comunitaria sobre quién define "unidad clave" y si puede cambiar después del nacimiento sigue abierta. No bloquea el uso, pero debe resolverse antes de v1.0.

---

## Fase 2 — Primer índice satélite (v0.4) ⏳

**Infraestructura de satélites + ISE-Bio**

La arquitectura modular (ISE Core + satélites) ya está decidida y documentada en el HTML (Doc 01 y Doc 06). Esta fase construye la especificación formal y lanza el primer satélite real.

- **Criterio de activación:** Al menos 5 objetos con la columna "¿Biopolímero?" poblada en sus pasaportes. Sin datos reales, el ISE-Bio no tiene sentido.
- **Estado actual:** La columna "¿Biopolímero?" existe en el HTML v0.3.0 (tarea B3 del ISE_reparaciones.md) y recolecta datos. Falta alcanzar 5 objetos registrados.

### DISC-01 — Especificar nomenclatura y versionado de índices satélite ⏳

*Tags: `Infra`, `Especulativo`*

**Decisión propuesta:**

- **Formato de nombre:** `ISE-[Dominio] v[X.Y]` (ej: ISE-Bio v1.0, ISE-Proceso v1.0)
- **Versionado semántico:** X = cambios breaking (nuevas dimensiones), Y = ajustes menores.
- **Enlace desde pasaporte:** Sección "Índices satélite" en el pasaporte — campo de URL, sin resúmenes numéricos en el Core. *La infraestructura de UI existe en el HTML (tarea D2, pendiente de implementar).*
- **Sin recursividad por ahora.** Un satélite no puede enlazar a otro satélite.

**Entregable pendiente:** Documento "Especificación de índices satélite ISE" (nuevo Doc 08). ~1.5h redacción.

### FB-06 — Diseñar y lanzar el índice satélite ISE-Bio v1.0 ⏳

*Tags: `Datos`, `Fórmula`*

**Especificación ISE-Bio v1.0:**

- **Fórmula:** `ISE-Bio = (Masa de biopolímeros / Masa total de polímeros) × 100`
- **Rango:** 0–100
- **Campo de entrada:** Ya existe en el HTML v0.3.0 (columna "¿Biopolímero?")

**Entregable pendiente:** Documento ISE-Bio v1.0 (nuevo Doc 09) + campo de enlace activo en pasaporte.  
**Depende de:** DISC-01 + al menos 5 pasaportes con datos de biopolímero.

### ID-13 — Esbozar ISE-Proceso como segundo satélite (no implementar) ⏳

*Tags: `Infra`, `Especulativo`*

Borrador de 1 página con dimensiones tentativas. No implementable hasta demanda concreta.  
**Depende de:** DISC-01.

---

## Fase 3 — Ciclo de vida ampliado (v0.5) ⏳

**Del nacimiento a la muerte: métricas de aprendizaje**

- **Criterio de activación:** Al menos 3 objetos que hayan completado ciclo completo (nacieron, vivieron, murieron con certificado de defunción).

### ID-07 — Métrica "Brecha de simbiosis" (ISE_diseño vs ISE_real) ⏳

*Tags: `Fórmula`, `Datos`*

```
B_s = ISE_real - ISE_diseño
  B_s > 0  → Mejor de lo planeado
  B_s = 0  → Precisión perfecta
  B_s < 0  → Peor de lo planeado
```

**Nota:** La ficha de evaluación rápida (Doc 05) ya genera el ISE_diseño. Al terminar el objeto, el pasaporte (Doc 02) genera el ISE_real. La infraestructura de datos existe; falta el campo de registro y la fórmula en el glosario.

**Depende de:** Fase 1 ✅ + al menos 3 ciclos completos.

### ID-10 — Campos "Vida útil estimada" y "Vida útil real" ⏳

*Tags: `Datos`, `Core`*

Campo en pasaporte (estimación al nacer) + campo en certificado de defunción (vida real auto-calculada).

```
P_e = Vida útil real / Vida útil estimada
```

**Depende de:** Fase 1 ✅ + al menos 3 certificados de defunción emitidos.

### ID-11 — Herencia de ISE para componentes con pasaporte propio ⏳

*Tags: `Fórmula`, `Core`*

**Decisión:** No se heredan puntos al ISE Core. Se muestra como metadato informativo en el inventario:
`ISE_heredado: 70 (de WOAION-SENS-0031)`

**Depende de:** Fase 1 ✅ + al menos 1 componente que haya vivido 2 vidas con pasaporte en cada una.

---

## Fase 4 — Red de trazabilidad (v0.6) ⏳

**Visualizar la cadena de vidas como grafo**

- **Criterio de activación:** Al menos 10 objetos activos con al menos 15 enlaces de "ID objeto de origen" entre ellos.

### ID-08 — Script de visualización del grafo de objetos ISE ⏳

*Tags: `Visualización`, `Datos`*

Herramienta que lee pasaportes públicos y genera un grafo interactivo (D3.js o similar). Nodos por estado, aristas por componente transferido, filtros por diseñador/ISE/estado.

**Dependencia técnica:** El formato de pasaporte Markdown del repo `woaion/ise` debe ser parseable (frontmatter estructurado).  
**Esfuerzo:** Alto (~8–12h).  
**Depende de:** Fase 3 + 10+ objetos con enlaces bidireccionales.

### ID-09 — Métrica de "Profundidad de reutilización" ⏳

*Tags: `Fórmula`, `Datos`*

```
P_r = longitud de la cadena de pasaportes que contienen un componente específico
```

Se calcula automáticamente en el script del grafo. No tiene sentido sin él.  
**Depende de:** Item 4.1 + cadena de al menos 3 vidas para algún componente.

---

## Fase 5 — Ecosistema distribuido (v0.7) ⏳

**De objetos aislados a red de donación de componentes**

- **Criterio de activación:** Al menos 20 objetos activos Y al menos 3 diseñadores distintos registrando objetos ISE.

### ID-D — Repositorio de "componentes disponibles" para adopción ⏳

*Tags: `Visualización`, `Infra`, `Especulativo`*

Archivo JSON compartido (Gist o repo) con componentes disponibles post-defunción. Flujo de adopción bidireccional.

**Depende de:** Fase 4 + 20+ objetos + 3+ diseñadores activos.

### ID-B — Certificado de "donación de órganos" entre objetos ⏳

*Tags: `Narrativa`, `Especulativo`*

Campo narrativo opcional en el certificado de defunción. Función cultural, no métrica.  
Evaluar tras 6 meses: si >50% lo usan, mantener. Si <10%, retirar.

**Depende de:** Fase 3 + al menos 5 certificados de defunción emitidos.

### ID-14 — Métricas de ecosistema avanzadas ⏳

*Tags: `Fórmula`, `Datos`*

```
T_cc   = Tasa de cierre del ciclo (masa que vuelve vs. masa perdida)
MTBF_ise = Tiempo medio entre fallos documentados
ICR    = Índice de complejidad de reparación (promedio D2 de activos)
V_bio  = Velocidad de adopción biopolímero (pendiente ISE-Bio temporal)
```

ICR y V_bio se pueden calcular antes que T_cc y MTBF (requieren menos datos).  
**Depende de:** Fase 4 + Fase 2 (para V_bio) + 15+ objetos muertos (para T_cc y MTBF).

---

## Fase 6 — Señales y matices (v0.8) ⏳

**Alertas rojas y bonos de confianza simbiótica**

- **Criterio de activación:** Al menos 30 objetos activos + discusión comunitaria explícita sobre uso de las señales. Riesgo de efecto punitivo si se lanza antes de madurez comunitaria.

### ID-C — "Alerta roja" para objetos de alto riesgo ecológico ⏳

*Tags: `Visualización`, `Especulativo`*

Overlay cualitativo (no valor numérico). Se activa si: D1 ≤ 2 con tóxicos conocidos, D3 = 0, o D4 ≤ 2.  
Incluye campo obligatorio de justificación por parte del diseñador.  
**Principio:** la alerta es honestidad, no castigo.

### ID-A — ISE póstumo como "bono de confianza simbiótica" ⏳

*Tags: `Fórmula`, `Especulativo`*

```
Bono_simbiosis = promedio(ISE_póstumo de componentes reutilizados con pasaporte previo)
```

Métrica informativa separada, no modifica el ISE Core. Revisión en v1.0 si la comunidad pide integración.

---

## Fase 7 — Integración digital (v0.9) ⏳

**El QR como hub físico-digital**

- **Criterio de activación:** Al menos 5 objetos ISE fabricados por impresión 3D + infraestructura de pasaportes digitales estable (hosting, URLs permanentes).

### ID-12 — Integración con archivos STL/3D: grabado de ID en pieza ⏳

*Tags: `Infra`, `Visualización`*

**Decisión:** Guía de mejores prácticas (no script automático por ahora).

- Texto en relieve: 0.4mm de altura, fuente monoespaciada, 2.5mm de carácter, superficie plana no funcional.
- Contenido: solo el ID (`WOAION-XXXX-XXXX`), no QR completo — un QR en relieve es ilegible.
- Campo nuevo en pasaporte: "ID grabado en pieza: Sí/No, ubicación".
- Futuro v1.0+: script que tome un STL y genere el texto en relieve automáticamente (~6–8h de desarrollo).

**Depende de:** URLs de pasaportes permanentes + 5+ objetos impresos en 3D con ISE.

---

## Resumen estadístico

| Tipo de item | Cantidad |
|---|---|
| Fases | 7 |
| Items totales | 15 |
| Feedback | 5 |
| Ideas | 7 |
| Discusiones | 2 |
| Inmediata | 1 |

| Estado | Items |
|---|---|
| ✅ Completado (en HTML v0.3.0) | FB-05, FB-04 |
| ⏳ Pendiente de criterio | todos los demás |

---

## Principio rector

Ninguna fase se ejecuta por cronología. Cada una tiene un criterio de activación basado en datos reales de la comunidad. El ISE crece a la velocidad de sus objetos, no de su roadmap. Si en 6 meses solo hay 3 objetos, solo llegamos a Fase 3 como máximo, y eso está bien.

**Nota sobre la Fase 1:** FB-05 y FB-04 están implementados en el HTML, pero la resolución formal (Doc 01, 02, 05, 06 actualizados como documentos separados en el repo) se completa al subir el contenido a `woaion/ise`. La implementación existe; la documentación canónica viene con el repo.

---

_ISE Roadmap v2 · WOAION · 2026-06-06_
