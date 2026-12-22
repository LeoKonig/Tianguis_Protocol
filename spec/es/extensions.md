# Tianguis Extensions v0.3

## Qué es una extensión

Una extensión agrega campos, plataformas o capacidades sin cambiar Tianguis Core ni Tianguis Federation. Una implementación puede ser compatible con Core sin implementar ninguna extensión. Una tienda especializada en Android solo necesita la extensión móvil.

- Cada extensión tiene un identificador y una versión, por ejemplo `tianguis-ext-mobile/0.3`.
- Sus campos van dentro de un objeto con su nombre (`"android": {…}`), y forman parte del contenido firmado.
- Un cliente que no conoce una extensión DEBE ignorar sus campos, pero sin descartar el objeto. La firma se sigue verificando sobre el objeto completo.
- Las instancias declaran qué extensiones admiten en su documento público (`extensions`).

## Móvil: plataformas y factor de forma

La extensión `tianguis-ext-mobile` permite distribuir apps y juegos para celular con el mismo modelo de firmas y hashes que en escritorio.

| Plataforma | Paquete | Distribución fuera de la tienda oficial |
| --- | --- | --- |
| `android-arm64` | APK o APK dividido (`.apks`) | Sí, sujeta a la verificación de desarrolladores de Google |
| `android-armv7` | APK | Igual que arm64 |
| `android-x86_64` | APK | Igual que arm64; útil en Chromebooks y emuladores |
| `ios-arm64`, `ipados-arm64` | IPA notarizada por Apple | Solo donde Apple lo permite, como la UE, con su autorización |
| `web-pwa` | App web instalable | Sí, en cualquier celular |

**Factor de forma.** Cada `Game` declara `formFactors`: `desktop`, `mobile`, `tablet`, `tv` o `web`. Un título solo cuenta como `mobile` si tiene al menos un release verificado `android-*`, `ios-*` o `web-pwa`. Los índices aplican este criterio en el filtro `device` (Federation).

**Cliente móvil.** El cliente para Android es una app de tienda, como F-Droid o Aptoide. Instala con el instalador de paquetes del sistema, verifica firmas y hashes, y muestra el catálogo de muchas tiendas a la vez. PUEDE fijar `device=mobile` por defecto. Las compras dentro de un juego las procesa la tienda que lo vendió, no Google Play.

## Android

**Extensión del manifiesto**

```json
"android": {
  "packageName": "games.zimapanio.quizgenerals",
  "versionCode": 120,
  "minSdk": 26,
  "targetSdk": 35,
  "abis": ["arm64-v8a"],
  "signingCertSha256": "…",
  "googleVerification": "registered"
}
```

- `signingCertSha256` DEBE aparecer también en el documento `Studio`. El cliente rechaza un APK cuyo certificado no coincida. Como Android solo actualiza una app con el mismo certificado, esto impide que otra tienda cuele una versión de otro firmante.
- `packageName` pertenece al estudio. Si dos estudios declaran el mismo, el cliente DEBE mostrar el conflicto y no instalar sin confirmación.
- La distribución propia de la red usa APK listos para instalar. AAB solo se usa en canales que lo requieren, como Google Play.

**Verificación de desarrolladores de Google.** Google exige que los desarrolladores registren su identidad y sus apps para instalarlas en Android certificado, también fuera de Play. Empieza el 30 de septiembre de 2026 en Brasil, Indonesia, Singapur y Tailandia, y se extiende a todo el mundo en 2027. Las apps sin registrar solo se instalan con un flujo avanzado o con ADB ([guía de Google](https://developer.android.com/developer-verification/guides)).

- El estudio DEBERÍA registrar sus apps en Android Developer Console y declararlo en `googleVerification`: `registered`, `limited` (distribución limitada para estudiantes y aficionados) o `unregistered`.
- El cliente DEBE avisar antes de instalar una app `unregistered`.
- La app cliente de la tienda también necesita estar registrada.

## Canales externos

Un estudio o una tienda PUEDE publicar la misma app en otros canales: Google Play, F-Droid, Uptodown, Aptoide, su propia web o cualquier otro. El protocolo no exige ni prefiere ninguno. Un `Release` o un `Listing` PUEDE declararlos en `channels`:

```json
"channels": [
  { "name": "google-play", "url": "https://play.google.com/store/apps/details?id=games.zimapanio.quizgenerals", "signingCertSha256": "…" },
  { "name": "f-droid", "url": "https://f-droid.org/packages/games.zimapanio.quizgenerals/", "signingCertSha256": "…" },
  { "name": "uptodown", "url": "https://…" }
]
```

El certificado puede cambiar según el canal, y eso afecta a las actualizaciones:

- Google Play suele volver a firmar las apps con su propia llave (Play App Signing).
- F-Droid compila desde el código fuente y normalmente firma con su llave. Solo conserva la firma del estudio si la compilación es reproducible.
- Los canales que publican el APK original conservan la firma del estudio.

Android no actualiza una app instalada con un APK firmado por otro certificado. Por eso el estudio DEBE declarar cada certificado en su documento `Studio`, indicando a qué canal pertenece. El cliente DEBE avisar que cambiar de canal requiere desinstalar y reinstalar. El recibo sigue valiendo en cualquier canal que lo acepte.

## iOS y web

Apple solo permite marketplaces alternativos donde la ley lo obliga, como en la UE. Allí exige autorización de Apple, una app con MarketplaceKit, notarizar cada app y revisar propiedad intelectual antes de distribuir ([requisitos de Apple](https://developer.apple.com/support/alternative-app-marketplace-in-the-eu)). Eso choca con la soberanía de cada instancia, así que v0.3 solo reserva los identificadores `ios-*` e `ipados-*`.

Para iPhone y cualquier otro dispositivo, la vía recomendada es `web-pwa`: una app web instalable que se publica con el mismo manifiesto. Sus archivos se verifican por hash como cualquier otro release, y el cliente web DEBE comprobar la firma del manifiesto antes de instalarla.

## Mecenazgo y reparto

La extensión `tianguis-ext-patronage` permite dos cosas inspiradas en las propuestas de Richard Stallman para financiar a creadores sin restringir a los usuarios: un botón de donación directa al estudio, y fondos que un puesto reparte de forma no lineal, por ejemplo con la raíz cúbica de la popularidad. Ningún puesto está obligado a usarla.

**Donación directa**

- El documento `Studio` PUEDE declarar sus medios para recibir donaciones en `donate`, incluido al menos uno anónimo para quien paga si es posible (como GNU Taler).
- El cliente PUEDE mostrar un botón de donar en cada título. El jugador decide cuánto, a quién y cada cuánto.
- El dinero va directo a los medios del estudio. Un puesto solo PUEDE recibir donaciones en nombre de un estudio si éste le otorgó un `Grant` `collect-donations`.
- Si un título tiene varios autores, el estudio declara en `credits` cómo se reparte cada donación.

**Fondos con reparto no lineal**

Un puesto PUEDE repartir un recurso entre los estudios que participen: donaciones a un fondo común, presupuesto propio, espacios destacados o visibilidad en su índice. Lo declara en una `DistributionPolicy` firmada:

```json
{
  "tianguis": "0.3",
  "type": "DistributionPolicy",
  "id": "policy:juegoslibres.mx:2027-q1",
  "issuer": "store:p4m1…",
  "resource": "donation-pool",
  "metric": "receipts",
  "function": "cbrt",
  "floor": "0.00 MXN",
  "cap": null,
  "period": { "start": "2027-01-01T00:00:00Z", "end": "2027-03-31T23:59:59Z" },
  "terms": { "url": "https://juegoslibres.mx/reparto", "sha256": "…" }
}
```

La parte de cada estudio *i* se calcula con la función elegida *f* sobre su métrica *m*:

```latex
\text{parte}_i = \frac{f(m_i)}{\sum_j f(m_j)}
```

| `function` | Efecto | Si A es 1000 veces más popular que B |
| --- | --- | --- |
| `linear` | Proporcional al éxito | A recibe 1000 veces más |
| `sqrt` | Raíz cuadrada | A recibe unas 32 veces más |
| `cbrt` | Raíz cúbica, la propuesta de Stallman | A recibe 10 veces más |
| `log` | Logaritmo | A recibe muchas menos veces más, según la base |
| `equal` | Partes iguales | A y B reciben lo mismo |

`floor` garantiza un mínimo por estudio y `cap` limita el máximo. Un puesto PUEDE definir funciones propias con su espacio de nombres, siempre que publique la fórmula.

**Métricas permitidas.** Solo cifras agregadas por título y por periodo, a partir de datos que el puesto ya tiene o que el jugador da voluntariamente:

- `receipts`: cuántos recibos emitió el puesto.
- `votes`: votos voluntarios de jugadores, anónimos y contados en total, a lo sumo uno por recibo o por cuenta.
- `downloads-aggregate`: total de descargas servidas, sin registro por jugador.
- `survey`: una encuesta voluntaria a una muestra de jugadores.

Una métrica NO DEBE basarse en telemetría, tiempo de juego, ni ningún registro de actividad por jugador.

**Reglas**

- **Reglas claras.** La política se publica antes de empezar el periodo y se enlaza desde las reglas y las políticas de uso del puesto. Un cambio solo aplica al periodo siguiente.
- **Consentimiento.** Solo participan los estudios que otorgaron un `Grant` `join-pool` para esa política. Pueden salirse al final de cualquier periodo.
- **Nadie vende ni recauda con trabajo ajeno.** Vender requiere `sell`, recibir donaciones en nombre de otro requiere `collect-donations`, y entrar en un reparto requiere `join-pool`. El cliente NO DEBE mostrar un botón de donar que no lleve al estudio o a un puesto con ese permiso.
- **Auditable.** Al cerrar el periodo, el puesto publica un `DistributionReport` firmado con la métrica y el monto de cada estudio. Cualquiera puede recalcular el reparto con la fórmula. El reporte no contiene datos de jugadores.
- **Jugadores como beneficiarios.** Un puesto PUEDE incluir a jugadores (moders, testers, traductores) solo si ellos aceptan, y con la identidad que elijan.

**Visibilidad.** Un índice PUEDE ordenar resultados con estas mismas funciones, por ejemplo dando visibilidad según la raíz cúbica de los recibos. Lo declara como su criterio de orden (Federation).

## Extensiones previstas

| Extensión | Qué cubriría | Estado |
| --- | --- | --- |
| `tianguis-ext-mobile` | Android, iOS, web-pwa y canales externos | Borrador en este archivo |
| `tianguis-ext-provenance` | Historial firmado del desarrollo, atestaciones in-toto, relaciones entre títulos (fork, port, mod), declaración de uso de IA | Por escribir |
| `tianguis-ext-achievements` | Logros y estadísticas firmados por el estudio | Por escribir |
| `tianguis-ext-saves` | Sincronización de partidas guardadas, cifradas por el jugador | Por escribir |
| `tianguis-ext-payments` | Reportes de venta y liquidación auditables entre tienda y estudio | Por escribir |
| `tianguis-ext-community` | Devlogs, foros, playtesting y votaciones federados | Por escribir |
| `tianguis-ext-patronage` | Donación directa al estudio y reparto no lineal de fondos o visibilidad | Borrador en este archivo |

**Pregunta abierta:** ¿vale la pena operar un marketplace iOS en la UE, o basta con `web-pwa`?
