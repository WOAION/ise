# ISE — Glosario y fórmulas

> Doc 06 · ISE v0.3.0 · WOAION

---

## Fórmula del ISE Core

```
ISE = D1 + D2 + D3 + D4    (rango: 0–100)
```

Cada dimensión vale 0–25 puntos. Los criterios son por **umbral** (sí/no), no proporcionales.

---

### D1 — Materiales (0–25)

| Criterio | Puntos |
|---|---|
| Masa reciclada + reutilizada + biológica ≥ 50% del total | 10 pts |
| Sin materiales tóxicos difíciles de manejar sin equipo especial | 10 pts |
| Los materiales permiten separación manual al fin de vida | 5 pts |

> ⚠ D1 no es proporcional: tener el 60% de masa circular no da más puntos que tener el 50%. Cruzar cada umbral otorga los puntos fijos o cero.

---

### D2 — Reparabilidad (0–25)

| Criterio | Puntos |
|---|---|
| Todos los componentes accesibles sin destruir el objeto | 10 pts |
| Conexiones estándar (tornillos comunes, conectores USB, etc.) | 8 pts |
| Documentación de reparación incluida en el pasaporte | 7 pts |

---

### D3 — Muerte diseñada (0–25)

| Criterio | Puntos |
|---|---|
| Plan explícito de fin de vida (qué se desmonta, reutiliza, recicla) | 12 pts |
| Al menos un componente diseñado para reutilizarse tal cual | 8 pts |
| Ningún componente irrecuperable por diseño | 5 pts |

---

### D4 — Trazabilidad (0–25)

D4 se divide en dos sub-dimensiones que no se suman hasta tener ambas:

**D4-a · Mapa de origen (0–18) — se evalúa una vez, al nacer**

| Criterio | Puntos |
|---|---|
| Origen de cada componente identificado (no hay materiales "misterio") | 10 pts |
| Componentes reutilizados enlazan al pasaporte ISE del objeto anterior | 8 pts |

**D4-b · Evolución de diseño (0–7) — solo modificaciones conscientes**

| Criterio | Puntos |
|---|---|
| QR o enlace público al pasaporte ISE | 5 pts |
| Modificaciones de diseño documentadas con descripción y motivo | 2 pts |

> ⚠ Registrar fallos o reparaciones por rotura **no sube D4**. Solo cuentan cambios de diseño intencionales. Los fallos se registran como historial pero no afectan la puntuación.

---

## ISE Póstumo

Mide la circularidad real ejecutada al morir el objeto. El diseñador elige el método según la naturaleza del objeto.

**Método A — Por masa** *(objetos estructurales, mecánicos, mobiliario)*
```
ISE_Póstumo = (Masa reutilizada / Masa total) × 100
```

**Método B — Por unidades clave** *(electrónica, robótica, IoT)*
```
ISE_Póstumo = (Unidades clave reutilizadas / Total unidades clave) × 100
```

Las "unidades clave" se definen al nacer el objeto y se registran en el pasaporte. No pueden cambiar después del nacimiento.

---

## Glosario

| Término | Definición |
|---|---|
| **ISE** | Índice de Simbiosis Ecológica. Medida interna de la comunidad WOAION para evaluar objetos tecnológicos en 4 dimensiones. |
| **ISE Core** | El índice central de 4 dimensiones (D1–D4), rango 0–100. No incluye métricas de proceso ni taller. |
| **Índice satélite** | Módulo de medición independiente (ISE-Bio, ISE-Proceso, etc.) enlazable desde el pasaporte. No modifica el ISE Core. |
| **Pasaporte ISE** | Documento que acompaña a un objeto desde su nacimiento hasta su muerte, registrando materiales, decisiones y eventos. |
| **Certificado de Defunción** | Registro del fin de vida de un objeto: causa, destino de cada componente, ISE Póstumo. |
| **ISE Póstumo** | Métrica de circularidad real: porcentaje de masa (o unidades clave) que fue reutilizado al morir el objeto. |
| **Biopolímero** | Polímero de origen biológico (maíz, caña, almidón, PHA, etc.). Se registra en el inventario para el futuro índice satélite ISE-Bio. No afecta el ISE Core. |
| **Trazabilidad bidireccional** | Enlace mutuo entre pasaportes: cuando un componente pasa de un objeto a otro, ambos documentos se enlazan entre sí. |
| **Mapa de origen** | Descripción del árbol de procedencia de cada componente: de qué objeto anterior vino, o si es material virgen. |
| **Componente huérfano** | Componente reutilizado que no tiene enlace de retorno en el pasaporte del objeto receptor. Es un error de trazabilidad. |
| **D4-a** | Sub-dimensión de trazabilidad que mide la calidad del mapa de origen. Se evalúa una sola vez, al nacer el objeto. Máximo 18 pts. |
| **D4-b** | Sub-dimensión de trazabilidad que mide la evolución de diseño documentada. Crece con modificaciones conscientes, no con fallos. Máximo 7 pts. |
| **Brecha de simbiosis (B_s)** | Diferencia entre ISE real e ISE estimado en la ficha de evaluación rápida. Es un dato de aprendizaje. |
| **Unidades clave** | Componentes definidos al nacer el objeto que concentran el impacto ecológico o económico real. Usados en el método B del ISE Póstumo. |

---

*Doc 06 · ISE v0.3.0 · WOAION*
