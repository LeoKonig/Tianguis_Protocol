# Tianguis Core v0.3 (borrador)

## Estado, alcance y principios

**Tianguis** es un protocolo para que estudios y tiendas independientes publiquen, vendan y verifiquen videojuegos y apps sin un servidor central. Como en un tianguis, no hay dueño de la plaza: cada instancia es un **puesto** con sus propias reglas, y todos comparten el mismo espacio. Cada tienda conserva su marca, por ejemplo “Zimapanio Games, un puesto del Tianguis”. La especificación se divide en tres partes, una por archivo:

| Parte | Cubre | Quién la implementa |
| --- | --- | --- |
| Tianguis Core (este archivo) | Identidades, objetos, firmas, manifiestos, recibos, concesiones y sellos | Todo cliente, puesto o herramienta |
| Tianguis Federation | Transporte ActivityPub, políticas entre puestos, migración y descubrimiento | Servidores que federan |
| Tianguis Extensions | Móvil, canales externos y futuras extensiones | Solo quien las necesite |

La app cliente de referencia también se llama Tianguis. Una herramienta CLI puede implementar solo Core: verificar firmas, manifiestos y recibos sin hablar ActivityPub. Pagos, gobernanza de la red y procedencia avanzada quedan fuera de v0.3.

Las palabras DEBE, NO DEBE, DEBERÍA y PUEDE tienen el sentido de [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

**Principios**

1. **El juego pertenece al estudio, no a la tienda.** Su identidad y sus releases los firma la llave del estudio. Cualquier tienda puede listarlo, y ninguna lo puede alterar.
2. **Verificable sin confiar en el servidor.** Todo objeto importante va firmado. Un cliente DEBE poder verificarlo aunque lo reciba de un mirror desconocido.
3. **DRM-free por defecto.** Un juego comprado DEBE seguir instalándose y ejecutándose aunque desaparezca la tienda donde se compró.
4. **Federación sin confianza automática.** Cada instancia decide con quién federa, qué muestra y qué bloquea.
5. **Protocolo antes que implementación.** Cualquiera PUEDE implementar una tienda o un launcher compatible en cualquier lenguaje.
6. **Reutilizar estándares.** JSON estricto con JCS, Ed25519, ActivityPub como transporte, HTTP Message Signatures y BitTorrent. No se crea criptomoneda ni blockchain.
7. **El usuario no es el producto.** Nada en el protocolo rastrea, perfila ni controla al jugador a distancia. Ver Libertad y privacidad del usuario.
8. **Ningún canal es obligatorio.** Un estudio o una tienda PUEDE distribuir también por Google Play, F-Droid, Uptodown o cualquier otro canal, sin depender de ninguno.

## Terminología y actores

| Término | Definición |
| --- | --- |
| Instancia | Servidor que implementa el protocolo. Puede alojar estudios, una tienda o ambos. |
| Estudio | Identidad que crea juegos y firma sus releases. Puede ser una persona o una organización. |
| Tienda | Instancia que lista juegos, procesa pagos y emite recibos. |
| Juego | Juego o app con identidad permanente, independiente de cualquier tienda. El campo kind los distingue. |
| Release | Versión concreta de un juego para una plataforma, con sus archivos. |
| Listing | Oferta de un juego en una tienda concreta: precio, moneda, regiones. |
| Recibo | Prueba firmada por una tienda de que una cuenta compró un juego. |
| Jugador | Cuenta en una instancia que compra, instala y reseña. |
| Cliente | Launcher de escritorio, app móvil, web o CLI que verifica e instala juegos y apps. |

Una misma instancia PUEDE cumplir varios papeles. Por ejemplo, `zimapanio.games` puede alojar el estudio y su propia tienda.

Una tienda PUEDE vender títulos de muchos estudios, alojados en la misma instancia o en otras. Cada estudio conserva sus llaves y autoriza a cada tienda con un `Grant` de capacidad `sell` (ver Concesiones).

## Actores

Jugadores, estudios y tiendas son el mismo tipo base: un actor con llaves Ed25519 y un documento de identidad firmado. Lo que cambia es su papel y lo que puede firmar. La identidad es la llave, no el servidor que la aloja. Dónde se alojan los actores, los tipos de instancia y cómo se mudan se definen en Tianguis Federation.

| Actor | Identificador | Lo que puede firmar |
| --- | --- | --- |
| Jugador | `player:<huella>` | Reseñas, desafíos de descarga, transferencias de recibos |
| Estudio | `studio:<huella>` | Títulos, releases, concesiones |
| Tienda | `store:<huella>` | Listings, recibos, concesiones |
| Instancia | `instance:<dominio>` | Solo peticiones HTTP; nunca objetos de contenido |

**Personas y estudios.** Una persona PUEDE ser jugador y, a la vez, miembro de uno o varios estudios. El documento `Studio` lista las llaves de sus miembros y qué puede firmar cada uno, por ejemplo publicar releases o solo responder reseñas. Se recomienda que un estudio de una sola persona no reutilice las llaves de su cuenta de jugador.

## Identidad, autoridad y réplicas

Tres conceptos distintos: la **identidad** la define la llave raíz del actor. La **autoridad** es el conjunto de llaves autorizadas para firmar cada tipo de objeto. Las **réplicas** son copias de objetos firmados que cualquier servidor puede alojar sin ganar autoridad sobre ellos. Así un anfitrión puede desaparecer sin que la identidad desaparezca, y una réplica maliciosa no puede inventar cambios válidos.

**Identificadores**

- Llave: `ed25519:<llave pública en base64url>`.
- Actor: `player:`, `studio:` o `store:` seguido de la huella: SHA-256 de la llave raíz, en base32, truncada a 26 caracteres.
- Título: `game:<huella del estudio>:<slug>`. Es permanente y NO DEBE reutilizarse.
- Alias legible: `@nombre@dominio`, resuelto con WebFinger. Es solo informativo: la identidad real es la huella.

**Jerarquía de llaves**

1. **Llave raíz.** Se guarda fuera de línea. Solo firma el documento de identidad, rotaciones y revocaciones.
2. **Llaves de operación.** Firman el día a día. Cada una declara qué tipos de objeto puede firmar (`scope`) y caduca (máximo recomendado: 12 meses).
3. **Llaves de recuperación.** Opcionales. Ver Recuperación.

**Documento de identidad.** Lo firma la llave raíz. Contiene: llave raíz, llaves de operación con su `scope` y vigencia, miembros (en estudios), llaves de recuperación, anfitriones (`hosts`), custodia (`custody`), número de secuencia (`seq`) y hash del documento anterior (`previous`).

- Un documento con `seq` mayor reemplaza al anterior. El cliente DEBE recordar el `seq` más alto que ha visto y rechazar uno menor, para que una réplica vieja no pueda reponer un documento obsoleto.
- `previous` encadena las versiones. Dos documentos con el mismo `seq` y contenido distinto son prueba de que la llave raíz fue comprometida, y el cliente DEBE dejar de confiar en ambos.
- El cliente DEBERÍA consultar al menos dos anfitriones antes de aceptar un documento nuevo.

**Réplicas.** Cualquier servidor PUEDE alojar copias de objetos firmados. Alojar no da autoridad. Replicar objetos no es lo mismo que replicar servicios: una reseña firmada se copia libremente, pero editarla, moderar una comunidad o vender requiere llaves o concesiones propias.

**Tiempo y revocación**

| Campo | Quién lo pone | Valor como prueba |
| --- | --- | --- |
| `signedAt` | El firmante | Declaración: un atacante con la llave puede poner cualquier fecha |
| `publishedAt` | El autor | Declaración |
| `observedAt` | Un testigo independiente: el propio cliente, una instancia o un registro de transparencia | Evidencia de que el objeto ya existía en esa fecha |
| `revokedAt` | La llave raíz, en el objeto `Revocation` | Desde cuándo deja de confiarse en la llave |

- Solo la llave raíz puede revocar una llave de operación. Una revocación falsa requiere la llave raíz.
- Tras revocar una llave, un objeto firmado con ella solo se acepta si existe un `observedAt` anterior a `revokedAt` de un testigo en el que el cliente confía. Nunca basta el `signedAt` del propio objeto.
- Cada cliente registra el `observedAt` de todo objeto la primera vez que lo ve. Una instancia PUEDE publicar objetos `Observation` firmados (hash del objeto y fecha) como testigo para otros.
- Un cliente sin conexión no puede conocer revocaciones que no ha recibido. Al reconectarse DEBE actualizar revocaciones antes de instalar o actualizar. Una revocación nunca desinstala ni desactiva lo ya instalado.

**Recuperación.** El documento de identidad PUEDE declarar llaves de recuperación con un umbral, por ejemplo 2 de 3. Juntas pueden firmar una nueva llave raíz, pero el cambio solo surte efecto tras 7 días, durante los cuales la raíz actual puede vetarlo. Sin llaves de recuperación declaradas, perder la raíz no tiene remedio.

**Identidad del comprador.** El jugador tiene una semilla de compras respaldada. De ella deriva una llave distinta por compra (derivación endurecida, como SLIP-0010 para Ed25519). Desde fuera las compras no se pueden enlazar entre sí, y con la semilla el jugador recupera todas sus llaves. La semilla PUEDE protegerse con las mismas llaves de recuperación de su identidad de jugador.

**Certificados y llaves: quién gestiona qué**

| Certificado o llave | Lo gestiona | Para qué sirve |
| --- | --- | --- |
| Certificado TLS (HTTPS) | Cada instancia, por ejemplo con ACME y Let’s Encrypt | Cifrar el tráfico con su dominio |
| Llave de instancia | Cada instancia | Firmar peticiones HTTP entre servidores |
| Llaves de la tienda | La tienda | Firmar listings, recibos y concesiones |
| Llaves del estudio | El estudio | Firmar su identidad, títulos, releases y concesiones |
| Semilla de compras | El jugador | Derivar las llaves de sus recibos |
| Certificado de firma de APK | El estudio, o el canal externo si vuelve a firmar | Que Android acepte instalar y actualizar (Extensions) |

- Una instancia que aloja estudios NO DEBE guardar la llave raíz de ninguno.
- PUEDE custodiar llaves de operación solo si el estudio se lo concede con un `Grant` de capacidad `custody`, y el documento del estudio DEBE declararlo.
- Perder el certificado TLS o la llave de instancia no afecta a títulos ni recibos. Solo interrumpe la federación hasta que la instancia publique llaves nuevas.

## Modelo de objetos

Los objetos de Core son JSON estricto, no JSON-LD. JCS ordena los bytes de un JSON, pero no unifica el significado de JSON-LD: dos documentos JSON-LD equivalentes pueden dar firmas distintas. ActivityPub solo transporta estos objetos (Federation).

**Reglas de formato**

- UTF-8, sin claves duplicadas, sin `@context`.
- Todo objeto lleva `"tianguis": "0.3"` y `"type"`.
- Números solo enteros. Precios como texto decimal con moneda ISO 4217: `"5.00 USD"`.
- Fechas en RFC 3339, siempre en UTC con `Z`.
- Los campos de extensiones van dentro de un objeto con su nombre y forman parte de lo firmado.

| Objeto | Lo firma | Campos obligatorios | Mutable |
| --- | --- | --- | --- |
| `Player`, `Studio`, `Store` | Llave raíz del actor | id, keys, seq, previous | Sí, por secuencia |
| `Game` | Estudio | id, studio, kind, formFactors, title, slug, license, antiFeatures, seq | Sí, por secuencia |
| `Release` | Estudio | id, game, version, platform, manifest, publishedAt | No |
| `Listing` | Tienda | id, game, store, price, regions, grant, validUntil | Sí, reemplazable |
| `Receipt` | Tienda | id, game, store, buyer, issuedAt, scope, licenseTerms, grant | No |
| `Grant` | Quien otorga | id, issuer, subject, capability, scope, delegable, validUntil | No; se revoca |
| `Revocation` | Llave raíz o emisor del objeto | id, target, revokedAt, reason | No |
| `Transfer` | Dueño del recibo | id, receipt, newBuyer | No |
| `Review` | Jugador | id, game, author, rating, content, receipt? | Sí, por el autor |
| `Observation` | Testigo | objectHash, observedAt | No |
| `Attestation` | Emisor del sello | id, issuer, subject, claim, disclosure, validUntil | No; se revoca |

**Ejemplo de `Game`**

```json
{
  "tianguis": "0.3",
  "type": "Game",
  "id": "game:k7x2…q9:quiz-generals",
  "studio": "studio:k7x2…q9",
  "kind": "game",
  "formFactors": ["desktop", "mobile"],
  "title": "Quiz Generals",
  "slug": "quiz-generals",
  "license": "proprietary",
  "antiFeatures": [],
  "tags": ["trivia", "multijugador"],
  "seq": 3
}
```

- Un `Release` es inmutable. Corregir un error = publicar una versión nueva.
- Un `Listing` NO DEBE cambiar datos del `Game`. Solo describe la oferta de esa tienda, y DEBE citar el `Grant` que la autoriza.

## Firmas

Cada objeto firmado viaja en un sobre que separa el contenido de sus firmas. La firma se calcula sobre el contenido canonicalizado con JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)). Como los objetos son JSON estricto, dos implementaciones producen exactamente los mismos bytes.

```json
{
  "payload": { "tianguis": "0.3", "type": "Release", "id": "…", "version": "1.2.0" },
  "signatures": [
    { "key": "ed25519:Mx3…", "alg": "Ed25519", "signedAt": "2026-12-21T06:00:00Z", "sig": "base64url…" }
  ]
}
```

**Mensaje firmado** = `"tianguis/0.3\n" + type + "\n" + JCS(payload)`. El prefijo impide reutilizar una firma de un tipo de objeto en otro.

**Verificación**

1. Obtener el documento de identidad del firmante con el `seq` más alto conocido y validarlo con su llave raíz.
2. Comprobar que la llave está en ese documento y que su `scope` incluye el `type` del objeto.
3. Si la llave fue revocada, exigir un `observedAt` anterior a `revokedAt` (ver Tiempo y revocación).
4. Recalcular JCS del payload y verificar la firma Ed25519.
5. Si falla cualquier paso, rechazar. Un cliente NO DEBE mostrar como auténtico un objeto sin verificar.

Un sobre PUEDE llevar varias firmas, por ejemplo la del estudio y la de un auditor. Cuántas exigir lo decide el cliente.

**Vectores de prueba.** La especificación DEBE publicar, para cada tipo de objeto, ejemplos con llaves de prueba, bytes canonicalizados y firmas esperadas. Una implementación solo es compatible si reproduce todos.

## Manifiesto de release y distribución

El manifiesto lista cada archivo con su tamaño y su hash. No importa de dónde se descargue: si los hashes coinciden con el manifiesto firmado, el archivo es auténtico. Pero un hash correcto no basta para instalar con seguridad, así que el manifiesto también tiene reglas de rutas y límites.

```json
{
  "tianguis": "0.3",
  "type": "Release",
  "game": "game:k7x2…q9:quiz-generals",
  "version": "1.2.0",
  "platform": "linux-x86_64",
  "publishedAt": "2026-12-21T06:00:00Z",
  "launch": { "exec": "bin/quizgenerals", "args": [] },
  "totals": { "files": 2, "bytes": 930734112 },
  "files": [
    { "path": "bin/quizgenerals", "size": 18350112, "sha256": "…", "exec": true },
    { "path": "data/assets.pak", "size": 912384000, "sha256": "…", "chunks": ["sha256:…", "sha256:…"] }
  ],
  "sources": [
    { "kind": "https", "url": "https://cdn.zimapanio.games/qg/1.2.0/" },
    { "kind": "bittorrent-v2", "infohash": "…" }
  ],
  "previous": "release:…1.1.0",
  "requires": { "os": "linux", "glibc": ">=2.31" }
}
```

**Plataformas de escritorio y web.** `windows-x86_64`, `windows-arm64`, `linux-x86_64`, `linux-arm64`, `macos-arm64`, `web-wasm`. Un título publica un `Release` por plataforma. Las plataformas móviles se definen en Tianguis Extensions.

**Rutas seguras.** El cliente DEBE rechazar el release completo si alguna ruta:

- es absoluta, empieza con letra de unidad o contiene `\`;
- tiene segmentos vacíos, `.` o `..`;
- contiene caracteres de control o no está en Unicode NFC;
- usa nombres reservados de Windows (`CON`, `NUL`, `COM1`…) o termina en punto o espacio;
- coincide con otra ruta al ignorar mayúsculas, para evitar choques en sistemas que no las distinguen.

**Tipos de archivo.** Solo archivos normales y carpetas implícitas. Enlaces simbólicos, enlaces duros y archivos especiales están prohibidos. El único permiso que se declara es `exec`, y solo aplica en sistemas que lo usan.

**Límites e instalación.** Antes de descargar, el cliente compara `totals` con la suma de `files` y con el espacio libre, y rechaza si no cuadra. Escribe en una carpeta temporal, verifica tamaño y hash de cada archivo, y solo al final mueve todo a su sitio. Un archivo que supera su `size` declarado se corta y se rechaza.

**Bloques (`chunks`).** Los archivos de más de 4 MiB se dividen en bloques fijos de 4 MiB (el último puede ser menor). Cada bloque se identifica por su SHA-256, y el archivo se reconstruye concatenando los bloques en orden. El cliente descarga solo los bloques que no tiene de `previous`. Los bloques fijos aprovechan mal los cambios que desplazan datos. La segmentación por contenido queda abierta para v0.4.

**Compresión.** Las fuentes PUEDEN servir cada bloque comprimido con zstd. El hash se verifica siempre sobre los datos descomprimidos, y el cliente DEBE abortar si un bloque se expande más allá de su tamaño declarado. El manifiesto nunca apunta a archivos comprimidos para extraer (zip, tar).

**Fuentes.** Toda release DEBE tener al menos una fuente HTTPS. BitTorrent v2 es opcional; usa SHA-256 por bloque, igual que el manifiesto. Los mirrors no necesitan la confianza del cliente: solo tienen que entregar bytes que coincidan.

**Archivos de pago.** Las fuentes de un título de pago PUEDEN exigir un recibo (ver Compras). El manifiesto sigue siendo público, así que cualquiera puede verificar los archivos sin comprar.

## Compras y recibos

Una compra produce un `Receipt` firmado por la tienda. El recibo es la prueba criptográfica de la transacción y de los derechos concedidos. No es por sí mismo toda la licencia legal: las condiciones jurídicas están en el documento que señala `licenseTerms`. La firma prueba que la tienda emitió esa declaración, no que sus condiciones sean válidas en cualquier país.

```json
{
  "tianguis": "0.3",
  "type": "Receipt",
  "id": "receipt:p4m1…:8f31…",
  "game": "game:k7x2…q9:quiz-generals",
  "store": "store:p4m1…",
  "buyer": "ed25519:Jg8…",
  "issuedAt": "2026-12-21T06:30:00Z",
  "scope": { "platforms": "all", "updates": "all", "dlc": [] },
  "licenseTerms": { "url": "https://zimapanio.games/eula/qg-1", "sha256": "…" },
  "grant": "grant:k7x2…:41a…"
}
```

- `buyer` es una llave derivada de la semilla de compras del jugador (ver Identidad del comprador), no una cuenta de la tienda.
- `licenseTerms` incluye el hash del texto, para que la tienda no pueda cambiar las condiciones después.
- `grant` apunta al `Grant` de capacidad `sell` que el estudio dio a la tienda. Un recibo sin esa concesión válida DEBE rechazarse.
- El pago ocurre fuera del protocolo, con la pasarela que elija cada tienda. Impuestos, facturas, reembolsos y contracargos son responsabilidad de la tienda.

**Descargar con recibo.** Para una fuente protegida, el cliente firma un desafío del servidor con la llave `buyer` y adjunta el recibo. El servidor verifica ambas firmas y entrega una URL temporal. Puede servir el título el servidor del estudio o cualquier instancia con un `Grant` `honor-receipts` o `mirror`.

**Revocación de recibos.** Un reembolso o una transferencia generan un `Revocation` del recibo, firmado por la tienda emisora. La revocación solo afecta a descargas y actualizaciones nuevas en servidores que la conocen. Nunca desinstala ni desactiva una copia ya instalada, y un cliente sin conexión sigue ejecutando lo que tiene.

**Si la tienda desaparece.** El recibo sigue siendo verificable con la llave pública archivada de la tienda. El estudio y cualquier mirror PUEDEN seguir aceptándolo.

**Reventa y transferencias.** Cada tienda decide si sus recibos se pueden transferir y lo declara en su documento `Store` (`resale: allowed | forbidden`). Si el `Grant` del estudio pone condiciones, la tienda DEBE respetarlas.

1. El dueño firma un `Transfer` que nombra la llave del nuevo dueño.
2. La tienda emisora revoca el recibo anterior y emite uno nuevo para el comprador.
3. Si el Grant del estudio fija una regalía de reventa (resaleRoyalty, un porcentaje), la tienda DEBE pagarla al estudio en cada reventa y registrarla en su SaleReport. Si no la fija, cualquier reparto se acuerda fuera del protocolo.

Como solo la tienda emisora puede reemitir, no hay recibos duplicados. Si esa tienda desapareció, el recibo ya no se puede transferir.

**Liquidación al estudio.** Se acuerda fuera del protocolo. Core define un objeto opcional `SaleReport`, firmado por la tienda, para que el estudio pueda auditar sus ventas.

## Concesiones

Cualquier actor PUEDE otorgar permisos a otro con un `Grant` firmado. Toda concesión es pública, caduca en `validUntil` y se revoca con `Revocation`.

```json
{
  "tianguis": "0.3",
  "type": "Grant",
  "id": "grant:k7x2…:41a…",
  "issuer": "studio:k7x2…q9",
  "subject": "store:p4m1…",
  "capability": "sell",
  "scope": { "games": ["game:k7x2…q9:quiz-generals"] },
  "conditions": { "minPrice": "5.00 USD", "regions": ["MX", "LATAM"], "resale": "allowed", "resaleRoyalty": "10%" },
  "delegable": false,
  "maxDelegationDepth": 0,
  "parent": null,
  "validUntil": "2027-12-31T23:59:59Z"
}
```

| Capacidad | Quien la otorga | Efecto |
| --- | --- | --- |
| `sell` | Estudio → tienda | Puede listar y vender los títulos indicados |
| `resell` | Estudio o tienda → tienda | Puede revender títulos o recibos de quien la otorga |
| `honor-receipts` | Tienda o estudio → tienda o mirror | Acepta los recibos de otra tienda para descargar y actualizar |
| `endorse-keys` | Cualquier actor → cualquier actor | Avala que esas llaves pertenecen a quien dicen. No permite firmar en su nombre |
| `mirror` | Estudio → instancia | Puede servir archivos de pago a compradores con recibo |
| `host` | Estudio o jugador → instancia | Puede alojar su cuenta y sus datos |
| `custody` | Estudio → instancia | Puede custodiar sus llaves de operación |
| `trust-reviews` | Tienda → instancia | Muestra sus reseñas como confiables |

**Reglas de delegación**

- Por defecto, una concesión no se puede volver a delegar (`delegable: false`).
- Si es delegable, cada delegación DEBE citar a su concesión madre en `parent` y no puede superar `maxDelegationDepth`.
- Una concesión delegada solo PUEDE reducir: los mismos títulos o menos, las mismas regiones o menos, un precio mínimo igual o mayor, una fecha de caducidad igual o anterior. Nunca da más poder del que tiene quien la otorga.
- Revocar una concesión revoca todas las que se delegaron a partir de ella. Los recibos emitidos antes de la revocación siguen siendo válidos.
- La lista de capacidades se puede ampliar con un espacio de nombres propio, por ejemplo `zimapanio:beta-access`.

## Sellos

Un sello no es un certificado emitido por una autoridad. Es una `Attestation`: una afirmación firmada por quien quiera emitirla, sobre otro actor. Cada puesto y cada jugador decide qué emisores le merecen confianza para cada tipo de sello. Así puede haber sellos de autenticidad sin nadie que los reparta.

```json
{
  "tianguis": "0.3",
  "type": "Attestation",
  "id": "att:notaria23.mx:7c1…",
  "issuer": "studio:n0t4…",
  "subject": "studio:k7x2…q9",
  "claim": "legal-holder",
  "disclosure": "committed",
  "value": { "commitment": "sha256:…" },
  "validUntil": "2027-12-31T23:59:59Z"
}
```

**Tipos de sello**

| Tipo | Ejemplos de `claim` | Quién lo verifica |
| --- | --- | --- |
| Autoverificable | `domain` (control del dominio por `.well-known`), `linked-account` (cuenta en Codeberg, Mastodon, un sitio web, enlazada en ambos sentidos), `key-age` (primer `observedAt` de la llave), `independent-stores` (cuántos puestos independientes lo venden) | Cualquier cliente, sin terceros |
| Atestado por terceros | `legal-holder` (titular legal), `tax-registered`, `malware-scan`, `reproducible-build`, `free-license-audit` | El emisor que cada puesto acepte: un notario, una cámara de comercio, otro puesto, un auditor |
| Comunitario | `community-endorsed` | Un umbral de puestos independientes, por ejemplo 3 de 5 |

Las cuentas enlazadas siguen el mismo principio que [Keyoxide](https://docs.keyoxide.org/wiki/identity-claims-proofs/): el actor publica en su identidad un enlace a la cuenta, y la cuenta publica un enlace de vuelta a la llave.

**Cuánta información se muestra.** El actor decide, sello por sello, con el campo `disclosure`:

| Nivel | Qué se publica | Ejemplo |
| --- | --- | --- |
| `public` | El dato completo | “Titular: Estudio Zimapanio S.C., RFC …” |
| `restricted` | Que el sello existe; el dato se entrega solo a quien el actor autorice | Un puesto que lo pide antes de aceptarlo como vendedor |
| `committed` | Un hash con sal del dato. Después se puede revelar el dato y la sal para demostrarlo | “Titular verificado por la Notaría 23”, sin publicar el nombre |

Así cada puesto puede pedir más o menos información oficial según sus políticas y valores, y cada estudio elige qué sellos obtener y cuánto mostrar.

**Política de confianza.** Cada puesto publica qué emisores acepta para cada `claim`, en su documento `Store` o en su `FederationPolicy`. El cliente del jugador PUEDE usar la de su puesto o la suya propia.

**Reglas para que los sellos no sirvan de censura**

- El cliente DEBE mostrar quién emitió cada sello. NO DEBE mostrar una palomita genérica de “verificado”.
- Ningún sello es obligatorio en el protocolo para publicar, comprar o instalar.
- Nunca se piden sellos a jugadores.
- Un puesto PUEDE exigir sellos a los estudios que vende. Es su política, y la publica.
- Por defecto, el cliente NO DEBE ocultar títulos sin sellos. Solo los muestra sin ellos.

## Seguridad y amenazas

El modelo asume que cualquier servidor, mirror o índice puede ser malicioso. Lo que protege al jugador son las firmas del estudio y de la tienda, no la red.

| Amenaza | Mitigación en v0.3 | Riesgo que queda |
| --- | --- | --- |
| Mirror sirve un archivo alterado | Hash del manifiesto firmado | Ninguno si el cliente verifica |
| Archivo que se escribe fuera de la carpeta del juego | Reglas de rutas seguras e instalación en carpeta temporal | Errores de implementación del cliente |
| Bomba de descompresión o archivo gigante | `totals`, tamaño por archivo y límite de expansión por bloque | Ninguno relevante |
| Suplantación de un estudio | Identidad por huella; el alias solo es informativo | Usuarios que se fían del nombre visible |
| Llave de operación robada | Caducidad corta, `scope` limitado, revocación con `observedAt` | Releases maliciosas hasta que se revoque |
| Firma con fecha falsa | `signedAt` no cuenta como prueba; se exige `observedAt` de un testigo | Clientes sin testigos confiables |
| Réplica sirve un documento de identidad viejo | `seq` creciente y cadena `previous` | Cliente que nunca vio la versión nueva |
| Llave raíz perdida | Llaves de recuperación con umbral y veto de 7 días | Sin recuperación si no se declararon |
| Estudio publica malware | `Flag`, políticas de federación, análisis opcional | Depende de la moderación de cada tienda |
| Tienda vende sin autorización | Recibo y listing exigen un `Grant` `sell` válido | Ninguno si el cliente verifica |
| Delegación abusiva de permisos | No delegable por defecto; solo puede reducir | Ninguno si el cliente verifica la cadena |
| Reseñas falsas | Campo `receipt` opcional en la reseña | Cuentas con compras reales pero coordinadas |
| Rastreo de compras | Una llave derivada por compra | Ninguno relevante sin la semilla |

**Privacidad.** Cada recibo usa una llave `buyer` distinta, derivada de la semilla del jugador, así que sus compras no se pueden enlazar entre sí desde fuera. El cliente gestiona la semilla y su respaldo.

**Ejecución.** El protocolo no aísla la ejecución de los juegos. Un cliente DEBERÍA ofrecer sandbox (por ejemplo Flatpak o bubblewrap en Linux), pero eso queda fuera de esta especificación.

## Libertad y privacidad del usuario

El protocolo y sus implementaciones de referencia son software libre, no rastrean al jugador y no le quitan el control de lo que instaló. Cada regla de esta sección es obligatoria para que una implementación se llame compatible.

**Sin vigilancia**

- NO DEBE haber telemetría, analítica ni identificadores de seguimiento por defecto. Cualquier reporte (errores, estadísticas) es opcional, desactivado al inicio y describe qué envía.
- Navegar, buscar y descargar títulos gratuitos NO DEBE requerir cuenta.
- La web de una instancia NO DEBE cargar rastreadores ni recursos de terceros (analítica, fuentes o scripts de CDN externos).
- Los recibos se guardan en el dispositivo del jugador y se ligan a una llave, no a nombre, correo ni teléfono.
- El cliente DEBE permitir usar cualquier índice, cambiarlo y conectarse por proxy o Tor.
- BitTorrent muestra la IP del jugador a otros pares. Por eso DEBE ser opcional, y el cliente DEBE explicarlo antes de activarlo.

**Sin dependencia ni control remoto**

- El protocolo NO DEBE incluir ninguna forma de desinstalar, desactivar o bloquear a distancia un juego ya instalado. Revocar un recibo solo impide descargas nuevas.
- Las actualizaciones NO DEBEN ser obligatorias. El jugador PUEDE quedarse en cualquier versión y volver a una anterior que tenga guardada.
- El cliente DEBE funcionar sin conexión para todo lo ya instalado.
- El cliente móvil NO DEBE depender de Google Play Services, Firebase ni otros servicios privativos.
- El jugador PUEDE exportar sus recibos, llaves, reseñas y lista de juegos en un formato abierto, y llevarlos a otra instancia.

**Licencias del software de la red**

- Servidor de referencia: AGPLv3, para que quien lo modifique y lo ofrezca como servicio tenga que publicar sus cambios.
- Cliente y bibliotecas de verificación: GPLv3 o posterior.
- La especificación: licencia libre que permita implementaciones independientes.

**Transparencia sobre el software que se vende**

La red puede distribuir juegos privativos. El protocolo no puede cambiar eso, pero sí DEBE dejar claro qué es cada título para que el jugador elija:

- El campo `license` del `Game` es obligatorio y usa identificadores SPDX, o `proprietary`.
- El estudio declara `antiFeatures`, siguiendo la idea de F-Droid: `tracking`, `ads`, `nonfree-network`, `nonfree-dependency`, `requires-account`, `drm`.
- El cliente DEBE ofrecer el filtro “solo software libre” y el de “sin anti-características”.
- Verifican lo declarado tanto las tiendas como auditores externos. Ambos publican el resultado como un sello (Attestation con claim antifeatures-audit), y el cliente muestra quién lo verificó. Una tienda PUEDE marcar o retirar un título cuya declaración no coincida.

## Compras anónimas y anticensura

El protocolo nunca exige que un jugador se identifique para comprar, descargar o conservar un título, y ningún tercero puede quitárselo después. Pagar y descargar de forma anónima es opcional para cada puesto, pero muy recomendado. Esta sección cierra los huecos que hacen de otras tiendas, como Kindle, un mecanismo de vigilancia y dependencia.

**Lo que ya garantiza el protocolo**

| Riesgo | Garantía |
| --- | --- |
| Identificarse para comprar | El recibo usa una llave derivada por compra, sin nombre, correo ni cuenta |
| Borrado o desactivación remota | Prohibidos (ver Libertad y privacidad) |
| Prestar o revender | Sin DRM; la reventa la decide cada puesto |
| Vigilar el uso | Sin telemetría por defecto |
| Perder lo comprado si la tienda cierra | El recibo se verifica sin la tienda, y el estudio o cualquier mirror lo pueden aceptar |

**Pago anónimo (opcional, muy recomendado).** El pago ocurre fuera del protocolo, y es donde un jugador suele quedar identificado. Cada puesto decide qué medios ofrece, según su ley y sus valores.

- Se recomienda firmemente que cada puesto ofrezca al menos un medio de pago que no identifique a quien paga, como [GNU Taler](https://taler.net/). GNU Taler mantiene identificado a quien cobra, así que la tienda sigue cumpliendo sus obligaciones fiscales.
- El puesto DEBERÍA guardar el registro del pago separado del recibo, y borrar el vínculo entre ambos cuando termine el plazo que exija su ley.
- El puesto NO DEBE pedir datos personales que no exijan la ley ni el medio de pago elegido.
- El cliente DEBE mostrar, antes de pagar, qué medios identifican al jugador y cuáles no.

**Descarga anónima (opcional, muy recomendada).** Se recomienda que el cliente permita descargar por Tor o por un proxy, y que los puestos no lo bloqueen. Como cada recibo usa una llave distinta, el servidor de descarga solo puede ligar esa descarga a esa compra.

**Recibos ciegos (opcional, por definir).** Con firmas ciegas, la tienda firma el recibo sin ver la llave del comprador, así que ni ella puede ligar el recibo con el pago. Implica que un reembolso requiere que el jugador revele su recibo. Se definirá como extensión.

**Formas de censura disfrazada y su defensa**

| Vector | Ejemplo | Defensa |
| --- | --- | --- |
| Procesadores de pago | En 2025, Steam e itch.io retiraron juegos por presión de Visa y Mastercard, y en itch.io ni siquiera los compradores previos podían descargarlos | Varios medios de pago, venta directa del estudio, recibos que funcionan sin la tienda, mirrors |
| Listas de bloqueo convertidas en estándar | Una lista recomendada que casi todos los puestos adoptan | El cliente DEBE avisar cuántos títulos ocultó su puesto y por qué, y DEBE permitir buscar en otros índices |
| Revocación retroactiva de llaves | Revocar con fecha pasada para invalidar versiones viejas | Nunca afecta lo instalado ni las copias que el jugador guardó; el cliente PUEDE reinstalar desde su copia local |
| Sellos usados como filtro | Ocultar todo lo que no tenga cierto sello | Ver reglas en Sellos |
| Requisitos de plataforma | Verificación de desarrolladores de Google | Fuera del protocolo; el cliente lo informa (Extensions) |

**La biblioteca local es del jugador.** El cliente NO DEBE borrar, ocultar ni modificar archivos o entradas de la biblioteca por ningún mensaje remoto: revocaciones, políticas, retiros de listing ni sellos. Puede mostrar avisos; la decisión de borrar es solo del jugador. El cliente DEBE poder guardar el instalador y el manifiesto firmado para reinstalar sin conexión.

## Preguntas abiertas y siguientes pasos

**Por decidir en Core**

- [ ] Segmentación de bloques por contenido en lugar de bloques fijos de 4 MiB.
- [ ] Registro de transparencia público para `observedAt`: ¿uno propio, o reutilizar Sigstore Rekor autoalojado?
- [ ] Regalos y claves canjeables: ¿un `Receipt` sin `buyer` que se reclama después?
- [ ] ¿Puede la app cliente de una tienda publicarse en Google Play? Revisar las políticas vigentes de Play.
- [ ] Espacio de nombres y dominio definitivos para la especificación.
- [ ] Recibos ciegos: elegir esquema de firma ciega y cómo manejar reembolsos.
- [ ] Integración con GNU Taler: ¿como extensión de pagos o como recomendación?
- [ ] Vocabulario inicial de `claim` para sellos y formato del compromiso con sal.
- [ ] Revisar el registro de la marca “Tianguis” ante el IMPI.

**Decidido en v0.3**

- Precios regionales: los decide cada puesto. El estudio solo puede poner condiciones en su `Grant` `sell` (`minPrice`, `regions`).
- Reventa: el estudio puede exigir una regalía por reventa con `resaleRoyalty`.
- `antiFeatures`: las verifican las tiendas y auditores externos, con sellos.

**Siguientes pasos**

1. Fijar los esquemas JSON de todos los objetos de Core y publicar vectores de prueba de firmas.
2. Escribir la biblioteca de verificación de referencia: canonicalización, firmas, identidad y revocación, manifiestos, recibos y concesiones.
3. Hacer un cliente CLI mínimo que verifique e instale con las reglas de rutas seguras.
4. Montar la primera instancia en `zimapanio.games` con estudio y tienda juntos.
5. Montar una segunda instancia independiente y probar concesión → listing → compra → descarga → migración entre ambas.
