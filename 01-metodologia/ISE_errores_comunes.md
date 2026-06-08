# ISE — Errores comunes

> Doc 07 (extracto) · ISE v0.3.0 · WOAION

Los cinco errores más frecuentes al usar el ISE, con la respuesta correcta para cada uno.

---

## Error 1 — Usar el ISE como etiqueta a posteriori

**Qué pasa:** Se llena el pasaporte después de construir, sin haberlo usado como guía de diseño.

**Por qué es un error:** El ISE pierde su propósito principal. Si el objeto ya está terminado, el pasaporte es un registro histórico útil, pero no aprovecha el ISE como compás durante el diseño.

**Respuesta correcta:** El ISE se completa antes de construir. La Ficha de Evaluación Rápida (Doc 05) es el punto de entrada obligatorio. Si ya construiste, documentá igual — pero anotá que se aplicó a posteriori.

---

## Error 2 — No registrar el ID de origen de componentes reutilizados

**Qué pasa:** Se marca un material como "Reutilizado" en el inventario pero no se anota de qué objeto provino. El campo "ID objeto de origen" queda vacío.

**Por qué es un error:** Se rompe la cadena de trazabilidad. El valor de D4 depende de poder seguir la procedencia de cada componente.

**Respuesta correcta:** Si sabés de qué objeto vino, registrá el ID. Si no sabés exactamente, escribí `"origen desconocido"` con una nota explicando por qué. Es mejor ser honesto que dejar el campo vacío.

---

## Error 3 — Comparar el ISE con otros estándares externos

**Qué pasa:** Se pregunta "¿por qué no usamos ISO 14040?" o "¿cómo se compara esto con la huella de carbono?".

**Por qué es un error:** Son herramientas diferentes para propósitos diferentes. El ISE no compite con ISO 14040, RoHS ni con el cálculo de huella de carbono.

**Respuesta correcta:** El ISE mide la simbiosis ecológica de un objeto dentro del ecosistema WOAION. Si necesitás medir emisiones de CO₂, usá una herramienta de huella de carbono. Podés usar ambas en paralelo — no se contradicen, se complementan.

---

## Error 4 — Inflar D4 con eventos de fallo o reparación

**Qué pasa:** Se registran reparaciones por rotura, fallos de componentes o mantenimiento correctivo y se asume que eso sube D4.

**Por qué es un error:** Un objeto que se rompe constantemente no debería tener mejor trazabilidad que uno que funciona sin intervención. Registrar fallos como mérito de evolución pervierte el incentivo de diseñar bien desde el inicio.

**Respuesta correcta:** D4-b solo sube con modificaciones de **diseño** intencionales — cambios que mejoran el objeto. Los fallos y las reparaciones se registran como historial (es información valiosa) pero no incrementan el puntaje de D4.

---

## Error 5 — Romper la trazabilidad bidireccional al reutilizar componentes

**Qué pasa:** Se marca un componente como "Reutilizado" en el Certificado de Defunción, se anota el ID del objeto receptor, pero no se crea el enlace de vuelta en el pasaporte del objeto que lo recibe.

**Por qué es un error:** La cadena queda rota. El componente queda "huérfano" desde la perspectiva del objeto receptor — no hay forma de llegar a su historia anterior desde ese pasaporte.

**Respuesta correcta:** Todo componente reutilizado necesita dos enlaces:
- El enlace de **ida**: en el Certificado de Defunción del objeto padre (campo "Reutilizado en ID").
- El enlace de **vuelta**: en el inventario del objeto hijo (campo "ID objeto de origen").

Sin ambos enlaces, el componente es un huérfano de trazabilidad. El checkbox "Enlace inverso confirmado" en el Certificado de Defunción solo se marca cuando se verificó que el enlace de vuelta existe.

---

*Doc 07 · ISE v0.3.0 · WOAION*
