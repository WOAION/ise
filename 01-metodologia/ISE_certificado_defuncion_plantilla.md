# Certificado de Defunción ISE — [ID Objeto]

> ISE v0.3.0 · WOAION · Plantilla Markdown

---

## Datos del evento de muerte

| Campo | Valor |
|---|---|
| **ID Objeto** | `WOAION-XXXX-XXXX` |
| **Nombre del objeto** | |
| **Fecha de nacimiento** | AAAA-MM-DD |
| **Fecha de defunción** | AAAA-MM-DD |
| **Vida útil real** | meses |
| **ISE al momento de morir** | / 100 |
| **Causa de muerte** | |

*Causas: `Impacto físico` · `Desgaste por uso` · `Obsolescencia funcional` · `Reemplazado por mejora` · `Error de fabricación` · `Otro`*

**Narrativa de la muerte:**
<!-- ¿Qué pasó? ¿Se podría haber evitado? -->

---

## Destino de componentes

> ⚠ **Trazabilidad bidireccional obligatoria:** cuando un componente se marca como Reutilizado, el campo "Reutilizado en ID" no puede quedar vacío Y el pasaporte del objeto receptor debe enlazar de vuelta a este certificado.

| # | Componente | Material | Masa (g) | Destino | Reutilizado en ID | Enlace inverso confirmado |
|---|---|---|---|---|---|---|
| 1 | | | | | | ☐ |
| 2 | | | | | | ☐ |
| 3 | | | | | | ☐ |

*Valores de Destino: `Reutilizado` · `Reciclado` · `Vertedero` · `Almacenado`*  
*Marcar ☑ en "Enlace inverso" solo cuando se haya verificado que el pasaporte receptor tiene el enlace de retorno.*

---

## ISE Póstumo

**Método elegido:**
- [ ] Por masa (g) — para objetos mecánicos/estructurales
- [ ] Por unidades clave — para electrónica/robótica/IoT

**Si se eligió "Por masa":**

```
Masa total del objeto:          ___ g
Masa efectivamente reutilizada: ___ g

ISE_Póstumo = (___ / ___) × 100 = ___
```

**Si se eligió "Por unidades clave":**

```
Unidades clave definidas al nacer:
  1. ___
  2. ___
  3. ___

Total de unidades clave:      ___
Unidades clave reutilizadas:  ___

ISE_Póstumo = (___ / ___) × 100 = ___
```

**ISE Póstumo final:** `___ / 100`

| Rango | Interpretación |
|---|---|
| ≥ 70 | 🟢 Alta circularidad — la mayor parte del objeto sobrevivió |
| 40–69 | 🟡 Circularidad media — parte del objeto se recuperó |
| < 40 | 🔴 Circularidad baja — la mayor parte se perdió o se recicló industrialmente |

---

## Checklist de trazabilidad bidireccional

Antes de cerrar este certificado, verificar:

- [ ] Cada componente "Reutilizado" tiene un ID de destino en la tabla
- [ ] Cada pasaporte receptor enlaza de vuelta a este certificado
- [ ] Los checkboxes "Enlace inverso" están marcados y verificados
- [ ] No hay componentes huérfanos (sin enlace confirmado)

---

## Notas del cierre

<!-- Observaciones finales, lecciones aprendidas, decisiones tomadas al desmantelar. -->

---

*Certificado de Defunción ISE v0.3.0 · WOAION · índice interno, abierto, no normativo.*
