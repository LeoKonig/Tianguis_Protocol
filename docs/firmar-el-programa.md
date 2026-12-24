# Firmar una versión del programa

Quien descarga `tianguis` necesita comprobar que su copia es la tuya. Esta guía es para quien mantiene el proyecto. Quien solo quiere comprobar su descarga puede leer [comprobar-el-programa.md](comprobar-el-programa.md).

## Una sola vez: crea la llave

En tu equipo, fuera de la carpeta del proyecto:

```
ssh-keygen -t ed25519 -C "firma de versiones de Tianguis" -f ~/tianguis-firma
```

- Elige una contraseña larga. Sin ella, quien copie el archivo puede firmar por ti.
- `tianguis-firma` es privada. No la subas, no la envíes y no se la des a ninguna herramienta en línea.
- `tianguis-firma.pub` es pública.
- Guarda una copia de la privada en una memoria USB desconectada.
- **No uses para esto la llave raíz de tu estudio.** Son cosas distintas: si te roban una, la otra sigue a salvo.

Anota la huella, que empieza con `SHA256:`

```
ssh-keygen -lf ~/tianguis-firma.pub
```

Publícala en al menos dos sitios que no dependan del repositorio, por ejemplo tu página y tu perfil del fediverso. Si alguien entra al repositorio y cambia la llave, esa segunda copia es lo que permite notarlo.

## En cada versión

1. Sube el número en `tianguis.cabal`, `src/tianguis/__init__.py` y `pyproject.toml`, y anota los cambios en `CHANGELOG.md`.
2. Pasa las pruebas:
   ```
   cabal test
   cabal run tianguis-verify -- conformance test-vectors/core-0.5.json
   TIANGUIS_PROGRAMA="$(cabal list-bin tianguis)" python -m unittest discover -s tests
   ```
3. Sube la etiqueta de la versión (`git push origin vX.Y.Z`). GitHub construye el programa para Linux, Windows y macOS, y lo prueba en cada uno. Tarda; míralo en la pestaña **Actions**, en `programas`.
4. Si todo salió en verde, baja los archivos `programa-…` del final de esa página a una carpeta, por ejemplo `./descargas`. **No publiques uno que diga `CON-FALLOS`.**
5. Empaqueta y firma en tu equipo:
   ```
   python tools/publicar_version.py --key ~/tianguis-firma --programas ./descargas
   ```
   La primera vez crea el archivo `FIRMANTES` con tu llave pública. Agrégalo al repositorio.
6. Publica todos los archivos de `dist/`.

Tu llave nunca pasa por GitHub. Lo que firmas dice "estos son los archivos que publiqué". Quien quiera no depender de GitHub puede compilar el código, que va en el mismo lugar.

Sin `--programas` se empaqueta y firma solo el código.

Si el programa encuentra algo que parece una llave privada dentro del proyecto, se detiene y no empaqueta.

## También puedes firmar los cambios en git

```
git config gpg.format ssh
git config user.signingkey ~/tianguis-firma.pub
git tag -s v0.5.9 -m "0.5.9"
```

## Si pierdes la llave o te la roban

1. Avísalo en los mismos sitios donde publicaste la huella.
2. Crea otra, quita la anterior de `FIRMANTES` y publica una versión nueva.
3. Si te la robaron, di desde qué fecha no hay que confiar en ella.
