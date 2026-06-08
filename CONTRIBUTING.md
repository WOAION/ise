# Cómo contribuir al ISE

El ISE es un proyecto de la comunidad WOAION. Este documento explica cómo participar, proponer cambios y reportar problemas.

---

## Principios antes de contribuir

1. **El ISE mide objetos, no personas.** Las contribuciones se evalúan por su utilidad para el sistema, no por quién las propone.
2. **Los cambios al Core son conservadores.** Modificar D1–D4 afecta todos los pasaportes existentes. La barra para cambios de fórmula es alta.
3. **Los satélites son el lugar para experimentar.** Si querés probar algo nuevo, un índice satélite es el camino correcto antes de proponer cambios al Core.
4. **La documentación es parte del código.** Un cambio sin documentación no está terminado.

---

## Tipos de contribución

### Reportar un problema o inconsistencia

Abrí un Issue con la etiqueta `error` y describí:
- Qué dimensión o documento está afectado
- Cuál es el comportamiento actual
- Cuál debería ser el comportamiento correcto
- Si tenés un ejemplo concreto (un pasaporte real o hipotético), incluilo

### Proponer una mejora al Core (D1–D4)

Abrí un Issue con la etiqueta `mejora` antes de hacer cualquier cambio. Describí:
- Qué problema resuelve la mejora
- Qué objetos reales motivan la propuesta
- Si afecta pasaportes ya creados (requiere recálculo)
- Cuál es el impacto en la fórmula

Los cambios al Core requieren discusión comunitaria antes de implementarse.

### Proponer un índice satélite nuevo

Abrí un Issue con la etiqueta `satélite` con:
- Nombre propuesto (`ISE-[Dominio]`)
- Qué mide y por qué no lo cubre el Core
- Datos mínimos necesarios para calcularlo
- Al menos 3 objetos reales donde tendría sentido aplicarlo

### Agregar un pasaporte de aplicación

Los pasaportes de objetos reales van en `02-aplicaciones/{proyecto}/`. Para agregar uno:
1. Creá un fork del repo
2. Agregá tu pasaporte en la carpeta correcta usando la plantilla de `01-metodologia/ISE_pasaporte_plantilla.md`
3. Abrí un Pull Request con el título `aplicacion: [nombre del objeto] ([ID])`

### Mejorar la documentación

Cualquier corrección de redacción, aclaración de criterios o mejora de ejemplos es bienvenida. Usá la etiqueta `documentación` en el Issue o PR correspondiente.

---

## Proceso de Pull Request

1. Hacé fork del repo y trabajá en una rama con nombre descriptivo (`fix/d4-criterio-fallos`, `feat/ise-bio-v1`)
2. Cada PR debe tener un propósito único — no mezclar correcciones con nuevas features
3. Actualizá el `CHANGELOG.md` en la sección `[Unreleased]` con tu cambio
4. Si el cambio afecta la fórmula o los criterios, actualizá también `00-definicion/ISE_glosario_y_formulas.md`

---

## Discusiones

Para preguntas abiertas, ideas especulativas o debates sobre el rumbo del proyecto, usá **Discussions** en lugar de Issues. Los Issues son para cosas concretas (bugs, propuestas con especificación). Las Discussions son para explorar.

---

## Idioma

El proyecto es en español. Las contribuciones en otros idiomas son bienvenidas en Discussions, pero los documentos del repo se mantienen en español.

---

*¿Primera vez contribuyendo a un proyecto open source? No hay problema — abrí un Issue con tu pregunta y te ayudamos a orientarte.*
