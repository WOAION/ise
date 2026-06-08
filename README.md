# ISE — Índice de Simbiosis Ecológica

> Herramienta de diseño anticipado para objetos tecnológicos · WOAION · v0.3.0

El **Índice de Simbiosis Ecológica (ISE)** es un índice interno, abierto y no normativo de la comunidad WOAION. Se usa **antes** de construir un objeto, como compás para tomar decisiones de materiales, reparabilidad, planificación de fin de vida y trazabilidad.

El ISE no es una certificación, ni un sello comercial, ni un sustituto de análisis de huella de carbono. Es un acuerdo interno para hablar de objetos con un lenguaje compartido.

---

## Herramienta principal

👉 **[ISEv0_3_0.html](01-metodologia/ISEv0_3_0.html)** — Descargar y abrir en el navegador. No requiere servidor ni instalación.

Contiene los 7 documentos del sistema ISE integrados en una sola interfaz:

| Doc | Contenido |
|-----|-----------|
| Doc 01 | Declaración de intención |
| Doc 02 | Pasaporte ISE (plantilla interactiva) |
| Doc 03 | Ejemplo completo (sensor de humedad v3) |
| Doc 04 | Certificado de Defunción |
| Doc 05 | Ficha de Evaluación Rápida (imprimible A4) |
| Doc 06 | Glosario y fórmulas |
| Doc 07 | Eventos ISE y errores comunes |

---

## Las 4 dimensiones del ISE Core

```
ISE = D1 + D2 + D3 + D4   (rango: 0–100)
```

| Dimensión | Qué mide | Puntos |
|-----------|----------|--------|
| **D1 Materiales** | Origen circular (reciclado, reutilizado, biológico ≥50%), toxicidad, separabilidad | 0–25 |
| **D2 Reparabilidad** | Accesibilidad de componentes, uso de estándares, documentación | 0–25 |
| **D3 Muerte diseñada** | Plan explícito de fin de vida, componentes reutilizables tal cual | 0–25 |
| **D4 Trazabilidad** | Mapa de origen (D4-a, 0–18) + evolución de diseño (D4-b, 0–7) | 0–25 |

> ⚠ D4 mide calidad del mapa de origen y modificaciones de diseño. Registrar fallos o reparaciones **no** sube D4.

---

## Flujo de uso

```
1. Ficha de Evaluación Rápida (Doc 05)  → ISE estimado antes de construir
2. Pasaporte ISE (Doc 02)               → registro de materiales y dimensiones al construir
3. Eventos ISE (Doc 07)                 → modificaciones durante la vida del objeto
4. Certificado de Defunción (Doc 04)    → destino de cada componente al morir
```

---

## Arquitectura modular

```
ISE Core (D1–D4, 0–100)
    └── Índices satélite (opcionales, enlazados por URL desde el pasaporte)
            ├── ISE-Bio v1.0     → transición a biopolímeros (activa con 5+ pasaportes)
            ├── ISE-Proceso v0.1 → eficiencia del taller (borrador)
            └── ... futuros según necesidades de la comunidad
```

Los índices satélite no modifican el ISE Core. Las contradicciones entre índices son diagnóstico, no error.

---

## Estructura del repositorio

```
ise/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE                         (CC BY-SA 4.0)
├── LICENSE_STACK.md                (OIPLS v1.0)
├── CODE_OF_CONDUCT.md
├── 00-definicion/
│   ├── ISE_declaracion_de_intencion.md
│   └── ISE_glosario_y_formulas.md
├── 01-metodologia/
│   ├── ISEv0_3_0.html              ← herramienta principal
│   ├── ISE_pasaporte_plantilla.md
│   ├── ISE_certificado_defuncion_plantilla.md
│   ├── ISE_ficha_evaluacion_rapida.md
│   ├── ISE_fases_roadmap.md
│   └── ISE_errores_comunes.md
├── 02-aplicaciones/
│   └── j5-cargo/                   (se puebla cuando se registre el J5 Cargo)
└── 03-bitacora/
    └── 2026-06-06_inicio_repo.md
```

---

## Estado actual

- **Versión:** v0.3.0
- **Fase de roadmap:** Fase 1 completada — corrección de lógica (D4 separado, ISE Póstumo flexible)
- **Siguiente hito:** 5 pasaportes con columna "¿Biopolímero?" → activa Fase 2 (ISE-Bio)
- **Objetos registrados:** ver `02-aplicaciones/`

---

## Proyectos que usan el ISE

| Proyecto | Repo | Estado |
|----------|------|--------|
| J5 Cargo | [woaion/j5-cargo](https://github.com/WOAION/j5-cargo) | Próximamente |

---

## Licencia

Documentación y metodología: **CC BY-SA 4.0** — ver [LICENSE](LICENSE)  
Stack de licencias completo: ver [LICENSE_STACK.md](LICENSE_STACK.md)

---

## Contacto

- **Taller:** El Pinar, Canelones, Uruguay
- **Email:** woaionoficial@gmail.com
- **Diario del taller:** https://woaionoficial.blogspot.com
- **GitHub:** https://github.com/WOAION

---

*ISE es un índice interno, abierto y no normativo de la comunidad WOAION. No reemplaza certificaciones externas.*
