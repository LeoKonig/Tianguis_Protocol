# Cómo contribuir

Gracias por tu interés en Tianguis. Mientras la especificación sea borrador, se aceptan contribuciones así:

1. **Dudas y discusiones:** abre un *issue* con la etiqueta `pregunta` o `propuesta`.
2. **Erratas y redacción:** envía un *pull request* directo.
3. **Cambios al protocolo** (objetos nuevos, campos, reglas DEBE/NO DEBE): primero abre una propuesta, siguiendo [GOVERNANCE.md](GOVERNANCE.md). No se aceptan cambios normativos sin propuesta aprobada.

## Reglas de redacción

- Las palabras DEBE, NO DEBE, DEBERÍA y PUEDE siguen el sentido de [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).
- Frases cortas, ejemplos concretos y JSON válido.
- Todo cambio normativo debe actualizar, cuando existan, los esquemas en `schemas/` y los vectores en `test-vectors/`.
- Un cambio en `spec/es/` debe reflejarse en `spec/en/` (o abrir un *issue* para traducirlo).

## Licencia de las contribuciones

Al contribuir aceptas que tu aporte se publique bajo CC BY-SA 4.0 (especificación) o bajo la licencia del software correspondiente, y que cualquiera pueda implementar el protocolo sin regalías.
