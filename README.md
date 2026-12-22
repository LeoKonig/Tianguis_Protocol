# Tianguis

> **Estado: borrador v0.3.** No es estable. No lo implementes en producción todavía.
> **Status: draft v0.3.** Not stable. Do not ship production implementations yet.

**Tianguis** es un protocolo abierto y federado para que estudios y tiendas independientes publiquen, vendan y verifiquen videojuegos y apps sin un servidor central. Como en un tianguis, nadie es dueño de la plaza: cada instancia es un **puesto** con sus propias reglas, y todos comparten el mismo espacio.

*Tianguis is an open, federated protocol that lets independent studios and stores publish, sell and verify games and apps with no central server. Like a Mexican open-air market, nobody owns the square: each instance is a stall with its own rules.*

## Principios

- El juego pertenece al estudio, no a la tienda.
- Todo se verifica con firmas, sin confiar en el servidor.
- Sin DRM, sin borrado remoto y sin telemetría por defecto.
- El protocolo nunca exige identificar al jugador; el pago y la descarga anónimos son opcionales y muy recomendados (por ejemplo, con GNU Taler).
- Ninguna instancia puede bloquear a otra en toda la red.
- Ningún canal de distribución es obligatorio.

## Especificación

| Parte | Archivo | Cubre |
| --- | --- | --- |
| Tianguis Core | [spec/es/core.md](spec/es/core.md) | Identidades, objetos, firmas, manifiestos, recibos, concesiones, sellos |
| Tianguis Federation | [spec/es/federation.md](spec/es/federation.md) | ActivityPub, políticas entre puestos, migración, descubrimiento |
| Tianguis Extensions | [spec/es/extensions.md](spec/es/extensions.md) | Móvil, Android, canales externos, iOS/PWA, mecenazgo y reparto |

La traducción al inglés está en [spec/en/](spec/en/). Mientras el proyecto no decida otra cosa, la versión en español es la normativa.

*English translation: [spec/en/](spec/en/). The Spanish version is normative for now.*

## Estructura del repositorio

```
spec/es/        Especificación en español
spec/en/        Traducción al inglés
schemas/        Esquemas JSON de los objetos (pendiente)
test-vectors/   Vectores de prueba de firmas (pendiente)
```

## Licencias

- **Especificación:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es).
- **Implementación:** cualquiera puede implementar Tianguis, con cualquier licencia, sin pagar regalías ni pedir permiso. Los autores se comprometen a no hacer valer patentes contra implementaciones del protocolo.
- **Software de referencia** (cuando exista): servidor bajo AGPLv3, cliente y bibliotecas bajo GPLv3 o posterior.

## Participar

Lee [CONTRIBUTING.md](CONTRIBUTING.md) y [GOVERNANCE.md](GOVERNANCE.md). Para reportar fallos de seguridad del protocolo, sigue [SECURITY.md](SECURITY.md).
