# ISE — Declaración de intención

> Doc 01 · ISE v0.3.0 · WOAION

---

## Para qué existe el ISE

El Índice de Simbiosis Ecológica (ISE) es una herramienta de **diseño anticipado**. Se utiliza **antes** de construir un objeto, como brújula para tomar decisiones de materiales, reparabilidad, planificación de fin de vida y trazabilidad.

El ISE no es una certificación, ni un sello comercial, ni un sustituto de análisis de huella de carbono. Es un acuerdo interno de la comunidad WOAION para hablar de objetos con un lenguaje compartido.

---

## Cómo se usa en el flujo de diseño

**1. Estimar el ISE objetivo**  
Antes de cortar, imprimir o soldar, el diseñador completa la Ficha de Evaluación Rápida y estima un ISE objetivo. Ese número guía las decisiones de materiales y geometría.

**2. Construir con el compás activo**  
Durante la fabricación, el pasaporte ISE se va llenando con datos reales: materiales efectivamente usados, decisiones de diseño tomadas, mapa de origen de cada componente.

**3. Registrar el ISE real**  
Al finalizar, se compara el ISE estimado con el ISE real. La brecha es un dato de aprendizaje, no un castigo.

**4. Cerrar el ciclo**  
Cuando el objeto llega a su fin de vida, el Certificado de Defunción registra qué se reutiliza, qué se recicla y qué se pierde. El ISE Póstumo mide la circularidad real.

---

## Límites conscientes del ISE

El ISE mide **objetos**, no procesos. Es honesto sobre lo que no cubre:

- ✗ No mide proceso de fabricación (energía del taller, eficiencia de máquinas)
- ✗ No es huella de carbono (no calcula emisiones de CO₂ en kg)
- ✗ No es una certificación oficial (no hay auditoría externa)
- ✗ No sustituye normativas legales (RoHS, REACH, etc.)
- ✗ No mide toxicidad específica de materiales (solo origen y reciclabilidad)
- ✗ No compara objetos de categorías diferentes (un sensor vs. una silla)

Los ámbitos no cubiertos pueden abordarse mediante **índices satélite** independientes (ISE-Proceso, ISE-Bio, ISE-Energético) que se enlazan desde el pasaporte sin modificar el ISE Core.

---

## Arquitectura modular

```
ISE Core
  → 4 dimensiones (D1–D4), rango 0–100
  → Mide el objeto en sí mismo

Índices satélite (opcionales, enlazados por URL)
  → ISE-Bio      — transición a biopolímeros
  → ISE-Proceso  — eficiencia del taller
  → ISE-Energético — consumo en uso
  → ... futuros según necesidades de la comunidad

Regla clave: las contradicciones entre índices son diagnóstico, no error.
Ejemplo: ISE Core 70 + ISE-Proceso 45 → el objeto está bien diseñado
pero se fabricó de forma ineficiente. Ambos datos son útiles.
```

---

*ISE es un índice interno, abierto y no normativo de la comunidad WOAION. No reemplaza certificaciones externas.*
