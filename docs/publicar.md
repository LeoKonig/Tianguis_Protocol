# Publicar tu primer juego

Esta guía va de cero a un puesto en línea con un juego gratuito. Pruébala primero en tu computadora.

## 1. Instala el programa

La forma fácil es descargar el programa para tu sistema de la página de versiones del proyecto y [comprobar que es el verdadero](comprobar-el-programa.md).

Para compilarlo necesitas GHC 9.4 o posterior y cabal. En Linux, macOS y Windows se instalan con [GHCup](https://www.haskell.org/ghcup/). Después, en la carpeta del repositorio:

```
cabal update
cabal install exe:tianguis
tianguis --help
```

Si la terminal no encuentra `tianguis`, agrega al `PATH` la carpeta que indicó `cabal install`.

¿Vienes de una versión anterior a la 0.5.6? Refuerza tus llaves con `tianguis identity protect LLAVE.pem` y borra las copias viejas.

## 2. Crea tu identidad

Usa la dirección definitiva de tu puesto. Queda escrita en cada versión que firmes.

```
tianguis identity init --name "Mi Estudio" --url https://juegos.ejemplo.mx --offline ./llaves
```

En `./llaves` quedan la llave raíz y tres de recuperación. **Hazlo en tu propio equipo y antes de publicar:**

1. Copia `root.pem` a una memoria USB que guardes desconectada.
2. Guarda cada `recovery-N.pem` en un lugar distinto. Con dos de ellas recuperas tu identidad.
3. Guarda la contraseña por separado.
4. Comprueba que las copias se leen y borra `./llaves`.

Si pierdes la raíz y dos llaves de recuperación, nadie puede devolverte la identidad.

Respalda también la carpeta `~/.local/share/tianguis/studio` (en Windows, `%APPDATA%\tianguis\studio`).

## 3. Crea la ficha

```
tianguis game create mi-juego --title "Mi Juego" --summary "De qué trata, en una frase" \
  --license proprietary --rights author --min-age 7
```

Declara lo que el jugador debe saber con `--anti`, por ejemplo `--anti requires-network`. Para cambiar la ficha, repite la orden solo con lo que cambia.

Después agrega lo que hace atractiva la página. Cada imagen lleva su descripción, para quien no la ve:

```
tianguis game create mi-juego --lang es --description-file descripcion.txt \
  --icon "icono.png=Un maguey" --cover "portada.png=La plaza al anochecer" \
  --screenshot "captura1.png=El menú principal" --screenshot "captura2.png=Una partida" \
  --link trailer=https://ejemplo.mx/video --link website=https://ejemplo.mx
tianguis game translate mi-juego --lang en --title "My Game" --summary "In one sentence"
```

Se admiten PNG, JPEG y WebP de hasta 5 MB. El programa les quita los metadatos, como la ubicación. El tráiler queda como enlace, para que ningún sitio de video rastree a tus visitantes.

## 4. Prepara y firma una versión

La carpeta debe tener el juego listo para ejecutarse, sin comprimir.

```
tianguis release build mi-juego --version 1.0.0 --platform linux-x86_64 --from ./exportado/linux --exec mi-juego.x86_64
tianguis release build mi-juego --version 1.0.0 --platform windows-x86_64 --from ./exportado/windows --exec MiJuego.exe
tianguis release sign mi-juego
```

Una versión firmada no se puede cambiar. Para corregir algo, publica la 1.0.1.

**Si tu juego es una página web**, usa `--platform web-pwa --exec index.html`. Se abre en el navegador del jugador, funciona en cualquier sistema y no puede conectarse a otros sitios, salvo que la ficha declare `--anti requires-network`. En la carpeta deja solo lo que el juego usa: nada de código fuente de Android, herramientas ni llaves. El programa se detiene si encuentra una llave privada, pero no reconoce todo lo que quieras mantener en secreto.

## 5. Crea y prueba el puesto

```
tianguis stall create ./mi-puesto --name "Mi Estudio" --url https://juegos.ejemplo.mx --contact avisos@ejemplo.mx
tianguis release publish mi-juego --to ./mi-puesto
tianguis stall serve ./mi-puesto
```

Si omites las opciones de `stall create`, te las pregunta. Hay tres temas: `tianguis`, `sobrio` y `noche`. Para cambiar textos o colores, edita `puesto.json` o `estilo.css` y ejecuta `tianguis stall build ./mi-puesto`.

En otra terminal, como si fueras un jugador:

```
tianguis --local stall add http://127.0.0.1:8000
tianguis --local show mi-juego
tianguis --local install mi-juego
tianguis run mi-juego
```

## 6. Súbelo

Copia todo el contenido de `./mi-puesto/publico` a la raíz de tu sitio, incluida la carpeta oculta `.well-known`. Por ejemplo:

```
rsync -av ./mi-puesto/publico/ usuario@servidor:/var/www/puesto/
```

El servidor debe tener HTTPS. Con [Caddy](https://caddyserver.com/) basta el `Caddyfile` que quedó en `./mi-puesto`, y obtiene el certificado solo.

Los jugadores agregan tu puesto con `tianguis stall add https://juegos.ejemplo.mx`. Publica tu identificador (`tianguis identity show`) en tus otros sitios, para que puedan compararlo.

## 7. Pide a alguien que te copie

Si tu servidor se apaga, otro puesto puede seguir entregando tu juego. Quien quiera ayudarte ejecuta en su equipo:

```
tianguis stall create ./copia --name "Copia de Mi Estudio"
tianguis stall mirror https://juegos.ejemplo.mx ./copia
```

El programa comprueba cada firma y cada archivo antes de guardarlos. Conviene repetir `mirror` cada semana: solo descarga lo nuevo y lo que se haya dañado. Da permiso por escrito a quien copie un título privativo.

## Alertas de seguridad

**Si descubres un fallo en tu propio juego**, publica una versión corregida y una alerta sobre la anterior:

```
tianguis alert issue mi-juego --version 1.0.0 --status confirmed --category vulnerability \
  --summary "Actualiza a la 1.0.1: la 1.0.0 permite leer archivos ajenos." --evidence "analysis=Lo encontramos nosotros"
tianguis release publish mi-juego --to ./mi-puesto
```

**Si alguien te avisa de otro título de tu puesto**, revísalo antes de firmar nada:

- Con dudas, usa `--status suspected`. Caduca en 90 días.
- `confirmed` exige una prueba de tipo `analysis` o `reproduction`. Un antivirus solo no basta.
- Publica con `tianguis alert publish --to ./mi-puesto`.
- Para retirarla: `tianguis alert change ID --status withdrawn`, y publica otra vez.
- `tianguis stall hide ./mi-puesto TITULO --reason malware` deja de mostrarlo. Quien ya lo tiene lo conserva.

Acusar en público puede tener consecuencias legales. Escribe solo lo que puedas demostrar.

**Si la alerta es sobre un juego tuyo**, respóndela con `tianguis alert reply ID --text "…"` y publica el juego de nuevo. Quien emitió la alerta recoge tu respuesta la próxima vez que use `alert publish`.

**Como jugador**, `tianguis alert check` revisa lo que tienes instalado, y `tianguis alert report` prepara un aviso para mandarlo a tu puesto. El programa no lo envía por ti.

## Mantenimiento

| Cuándo | Qué hacer |
| --- | --- |
| Cada mes | `tianguis release refresh`, y después `publish` y subir. Si no, los jugadores ven un aviso de lista caducada |
| De vez en cuando | `tianguis stall verify ./mi-puesto`. Si algo se dañó, `tianguis stall repair ./mi-puesto` lo repone con las copias de tu equipo; después vuelve a subir la carpeta |
| Cada año | `tianguis identity rotate --offline CARPETA`, con la raíz conectada |
| Si pierdes la raíz | `tianguis identity recover --key recovery-1.pem --key recovery-2.pem --new-root root-nueva.pem` |
| Si te roban las llaves | Lo mismo, con `--stolen-since` y la fecha del robo |

Después de rotar o recuperar, vuelve a publicar todos tus títulos.

## Límites de esta versión

- No hay buzón: los avisos llegan por correo o por la página de contacto.
- Solo títulos gratuitos. No hay pagos, recibos ni federación entre puestos.
- Está probado en Linux. En Windows y macOS todavía no.
- ¿Quieres un diseño propio para tu puesto? Hay una [plantilla de Astro](../plantillas/astro/LEEME.md).
- Al actualizar se reaprovechan los archivos que no cambiaron, pero un archivo grande que cambió se descarga completo. Si se corta, continúa donde iba.
- El programa no aísla los juegos del resto del equipo.
- Las llaves de recuperación usan la misma contraseña que las demás.
