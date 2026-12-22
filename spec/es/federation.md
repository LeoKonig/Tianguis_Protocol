# Tianguis Federation v0.3

## Alcance

Tianguis Federation define cómo las instancias intercambian los objetos de Tianguis Core: transporte, actividades, permisos entre instancias, aislamiento, migración y descubrimiento. Un cliente o una herramienta CLI puede implementar solo Core, sin Federation.

Regla de base: **el transporte nunca da autoridad.** La firma HTTP solo identifica al servidor que envió una petición. Lo que un objeto dice y quién lo aprobó lo prueba únicamente su firma de contenido, según Core. Reenviar un objeto no autoriza a modificarlo.

## Transporte

Las instancias se comunican con [ActivityPub](https://www.w3.org/TR/activitypub/). ActivityPub solo transporta: los objetos de Core viajan como JSON estricto dentro de la actividad, en el campo `tianguis:object`, sin reinterpretarse como JSON-LD.

**Firmas HTTP**

- Las instancias DEBEN aceptar HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)) firmadas con la llave de instancia.
- Para interoperar con Mastodon y la mayoría del fediverso actual, las instancias DEBERÍAN aceptar y enviar también el formato anterior basado en el borrador “cavage”. Una instancia indica cuáles admite en su documento público.
- La firma HTTP DEBE cubrir al menos el método, la ruta, el host, la fecha y el resumen del cuerpo.

**Lo que prueba cada firma**

| Firma | Prueba | No prueba |
| --- | --- | --- |
| Firma de contenido (Core) | Quién creó el objeto y qué aprobó | Cuándo existió realmente |
| Firma HTTP | Qué servidor envió la petición | Quién es el autor del objeto |
| Certificado TLS | Que el servidor controla su dominio | Nada sobre los objetos |

Una instancia que recibe un objeto DEBE verificar su firma de contenido aunque la firma HTTP sea válida.

## Actividades y autorización para vender

Una tienda solo puede vender un título si el estudio le otorgó un `Grant` con la capacidad `sell` (Core). El cliente puede descargar de cualquier mirror porque solo confía en dos firmas: la del estudio sobre el release y la de la tienda sobre el recibo.

```mermaid
flowchart LR
    E["Estudio<br/>firma juegos"] -- "Grant sell firmado" --> T["Tienda<br/>emite recibos"]
    T -- "Follow" --> E
    E -- "Release firmado + archivos" --> M["Mirror o torrent<br/>sin confianza: solo bytes"]
    T -- "Receipt firmado" --> C["Cliente del jugador<br/>verifica firmas e instala"]
    C -- "descarga con recibo;<br/>verifica hashes" --> M
```

*La tienda vende, pero solo el estudio firma lo que se instala.*

| Actividad | De → a | Efecto |
| --- | --- | --- |
| `Follow` | Tienda o jugador → estudio | Pide recibir sus títulos y novedades |
| `Accept` / `Reject` | Estudio → seguidor | Acepta o rechaza el seguimiento. Aceptar no autoriza a vender |
| `Create` (Game, Release) | Estudio → seguidores | Anuncia un título o una versión nueva |
| `Update` (Game, Studio, Store) | Autor → seguidores | Reemplaza por número de secuencia mayor |
| `Create` (Listing) | Tienda → seguidores | Publica una oferta |
| `Delete` (Listing) | Tienda o estudio | Retira una oferta. El estudio PUEDE pedir el retiro de cualquier listing de su título |
| `Create` (Grant) / `Revocation` | Quien otorga | Otorga o retira un permiso |
| `Create` (Review) | Instancia del jugador → estudio y tiendas | Comparte una reseña |
| `Flag` | Cualquier instancia | Reporta malware o abuso a otra instancia |
| `Move` | Actor → seguidores | Anuncia una mudanza (ver Migración) |

En v0.1, el `Accept` de un `Follow` servía como autorización para vender. En v0.2 se separan: seguir es una relación social, y vender requiere un `Grant`. Así un estudio puede aceptar que una tienda lo siga sin autorizarla a venderlo.

## Tipos de instancia

Una instancia, o puesto, es un servidor. Puede alojar varios actores (jugadores, estudios, tiendas) y cumplir uno o varios papeles, que declara en su documento público (`roles`).

| Papel | Qué hace | Parecido a |
| --- | --- | --- |
| `accounts` | Aloja cuentas de jugadores, perfiles, listas y reseñas | Un servidor de Mastodon |
| `studios` | Aloja estudios: páginas, devlogs, releases | Una forja como Codeberg |
| `store` | Opera una o varias tiendas: ventas, recibos y pagos | Una tienda en línea |
| `index` | Busca y ordena títulos de toda la red | Un buscador |
| `mirror` | Copia y sirve archivos verificables | Un mirror de distribución Linux |

Por ejemplo, `juegoslibres.mx` puede ser solo `accounts`, mientras que `zimapanio.games` es `studios` y `store` a la vez.

Una instancia y los actores que aloja son identidades distintas: `instance:zimapanio.games` no es lo mismo que `studio:k7x2…` ni que `store:p4m1…`. Una tienda puede vender títulos de muchos estudios alojados en otras instancias.

## Políticas de federación

Cada instancia decide, por su cuenta, qué acepta de otras. Lo expresa en una `FederationPolicy`: un conjunto de reglas, cada una con un sujeto, una capacidad y una acción. Reemplaza a los niveles silenciar, bloquear y desfederar de v0.1.

```json
{
  "type": "FederationPolicy",
  "issuer": "instance:indiegames.org",
  "rules": [
    { "subject": "instance:example.org", "capability": "social:reviews", "action": "reject" },
    { "subject": "instance:example.org", "capability": "market:receipts", "action": "allow" },
    { "subject": "studio:z9q1…", "capability": "*", "action": "filter", "reason": "malware" }
  ]
}
```

**Sujetos.** Una regla apunta a un solo tipo de sujeto, y no se extiende a los demás:

| Sujeto | Ejemplo | Qué se rechaza |
| --- | --- | --- |
| Instancia | `instance:example.org` | Un servidor |
| Tienda | `store:p4m1…` | Una identidad comercial |
| Estudio | `studio:k7x2…` | Un estudio, esté donde esté alojado |
| Jugador | `player:Jg8…` | Una cuenta |
| Título | `game:k7x2…:quiz-generals` | Un juego o app |

Bloquear una instancia no bloquea automáticamente a los actores que aloja. Bloquear un estudio no obliga a bloquear su servidor.

**Capacidades.** Vocabulario inicial: `social:reviews`, `social:follows`, `market:listings`, `market:receipts`, `distribution:artifacts`, `discovery:index`, `*` (todas).

**Acciones**

| Acción | Efecto |
| --- | --- |
| `allow` | Acepta (valor por defecto) |
| `filter` | Acepta, pero no muestra a sus usuarios |
| `reject` | No acepta objetos ni actividades nuevos de esa capacidad |
| `revoke-trust` | Deja de usar al sujeto como fuente confiable, por ejemplo para reseñas verificadas |
| `disconnect` | Corta toda comunicación con una instancia |

La regla más específica gana: título sobre estudio, estudio o tienda sobre instancia.

**Las políticas no cambian el pasado.** Una política NO DEBE alterar la validez criptográfica de objetos ya firmados. Una instancia puede rechazar reseñas nuevas de otra sin invalidar las que ya verificó, y dejar de aceptar listings de una tienda sin invalidar los recibos que esa tienda emitió.

**Sin bloqueo global y sin retrasos.** Ninguna instancia, índice ni coordinador PUEDE imponer una política a otra. Las listas recomendadas se publican como `FederationPolicy`, y cada instancia decide si se suscribe. Una política se aplica de inmediato, porque el malware y el fraude no pueden esperar. Publicarla, y publicar el motivo, es voluntario.

**Transparencia hacia el jugador.** Cuando un puesto oculta o rechaza contenido, el cliente DEBE decirle al jugador cuántos títulos quedaron fuera y por qué categoría de motivo, si el puesto la publicó. El jugador DEBE poder buscar esos títulos en otros índices. Las políticas de un puesto filtran lo que ese puesto muestra, no lo que el jugador puede encontrar.

## Migración y portabilidad

Mudarse de instancia no transfiere autoridad: esa sigue saliendo de las llaves y las concesiones del actor. Lo que se muda son datos y servicios, y cada parte tiene su propia regla.

**Pasos**

1. El actor publica un `MigrationManifest` firmado con su llave raíz. Lista la nueva instancia, los objetos que se mudan y el hash de cada uno.
2. La nueva instancia descarga los objetos (de la vieja o de réplicas) y comprueba los hashes.
3. El actor actualiza su documento de identidad: la nueva instancia aparece como anfitrión y la vieja se retira.
4. El actor envía `Move` a sus seguidores. Cada seguidor decide si lo sigue en la nueva ubicación. Un cliente PUEDE hacerlo automáticamente si el jugador lo permitió.

La instancia vieja NO DEBE impedir la mudanza, y DEBE ofrecer la exportación de los datos del actor durante al menos 30 días después de que éste la pida, aunque deje de alojarlo.

**Qué pasa con cada cosa**

| Dato | Al mudarse |
| --- | --- |
| Recibos | No cambian: están ligados a la llave del comprador, no a la instancia |
| Reseñas y releases firmados | Siguen válidos. Se copian como réplicas |
| Seguidores | Cada seguidor confirma la nueva ubicación con `Move` |
| Concesiones otorgadas y recibidas | Siguen válidas porque nombran llaves, no dominios |
| Listings que mencionan al actor | La tienda actualiza la referencia al recibir el `Move` |
| Releases antiguas en mirrors | Siguen verificables con las llaves históricas del estudio |

**Formato de exportación.** Un archivo `.tar` con un índice JSON y un archivo por objeto firmado: identidad, recibos, reseñas, listas y preferencias, suscripciones, seguidores y seguidos, concesiones y referencias a comunidades. Los objetos van tal cual se firmaron, para que cualquier instancia los verifique sin confiar en la que exportó.

## Descubrimiento e índices

Los datos (títulos, releases, listings) son públicos y verificables. Cómo ordenarlos lo decide cada índice, y el cliente elige qué índices usar.

- Cualquier instancia PUEDE operar un índice. Un cliente DEBERÍA permitir configurar varios y combinar sus resultados.
- Un índice DEBE devolver los objetos firmados originales, no copias reescritas. El cliente los verifica como si vinieran del autor.
- Un índice DEBE declarar en su documento público qué criterio de orden usa.
- Todo índice DEBERÍA ofrecer un volcado descargable de los objetos que conoce, para que cualquiera pueda auditarlo o montar uno competidor.

**API de búsqueda (mínima)**

`GET /tianguis/v0/search?q=<texto>&platform=<plataforma>&tag=<etiqueta>&kind=<game|app>&device=<desktop|mobile|tablet|tv|web>&license=<free|any>&cursor=<cursor>`

Devuelve sobres `Game` con sus listings conocidos. Con `device`, el índice DEBE devolver solo títulos con al menos un release verificado para ese tipo de dispositivo. No basta con lo que el estudio declare. Con `license=free` devuelve solo títulos con licencia libre.

**Fuera de v0.3:** recomendaciones personalizadas, publicidad pagada y búsqueda totalmente P2P sin índices.

## Concentración: ninguna instancia demasiado grande para bloquear

El protocolo busca que el tamaño de una instancia no se vuelva una barrera técnica para aislarla o abandonarla. No limita usuarios, estudios ni ventas. En cambio, reduce las dependencias que hacen costoso irse o rechazar sus servicios.

Hay cuatro tipos de dependencia, y el protocolo no las resuelve todas por igual:

| Dependencia | Ejemplo | Lo que hace el protocolo | Estado |
| --- | --- | --- | --- |
| Técnica | Los archivos solo están en un servidor | Mirrors y descarga multifuente verificable | Resuelta |
| Identidad | La cuenta solo existe en una instancia | Identidad por llave, réplicas y migración | Resuelta |
| Social | La comunidad está concentrada en un servidor | Seguidores y reseñas exportables; bloqueo granular | Reducida |
| Económica | La mayoría de las ventas ocurre en una tienda | Multitienda, recibos portables, liquidación auditable | No resuelta |

**Mecanismos**

| Mecanismo | Regla |
| --- | --- |
| Identidad portable | La identidad se conserva al cambiar de anfitrión (Core) |
| Réplicas verificables | Cualquier servidor puede alojar copias de objetos firmados sin ganar autoridad sobre ellos (Core) |
| Recibos independientes | Un recibo se verifica sin consultar a la tienda, y la descarga se autoriza con la llave del jugador, no con su instancia |
| Aislamiento granular | Las políticas actúan sobre instancias, actores, títulos o capacidades por separado |
| Migración garantizada | La instancia vieja no puede impedir una mudanza y debe exportar los datos |
| Sin instancia por defecto | El cliente de referencia NO DEBE preseleccionar una instancia de cuentas, una tienda ni un índice. Al registrarse propone varias abiertas, en orden aleatorio |
| Descubrimiento plural | El cliente combina varios índices y NO DEBE ordenar resultados por el tamaño de la instancia de origen |
| Gobernanza no ponderada | Si algún día hay votaciones entre instancias, cada instancia cuenta lo mismo |
| Transparencia de concentración | Los índices PUEDEN publicar qué parte de las cuentas, estudios, títulos y ventas concentra cada instancia |
| Compromiso voluntario de tamaño | Una instancia PUEDE declarar un límite de cuentas y cerrar registros al alcanzarlo |

**Criterio de éxito.** La descentralización funciona cuando una instancia se puede abandonar, sustituir o aislar sin perder las identidades, objetos, derechos y archivos que se pueden verificar y obtener de otras fuentes.

**Límite.** El protocolo iguala el poder técnico y de gobernanza, no el de mercado. Una tienda con la mayoría de los compradores seguirá negociando con ventaja. La defensa es que vender en varias tiendas sea fácil y barato.

## Preguntas abiertas de Federation

- [ ] ¿Cómo se registra en ActivityPub un objeto `tianguis:object` para que Mastodon lo muestre de forma legible sin romper la firma?
- [ ] Vocabulario completo de capacidades para `FederationPolicy` y cómo se extiende sin conflictos de nombres.
- [ ] ¿La exportación de 30 días es suficiente, o debe ser indefinida para recibos y reseñas?
- [ ] Si algún día hay gobernanza entre instancias: ¿quién admite a una instancia como votante, sin crear una autoridad central?
