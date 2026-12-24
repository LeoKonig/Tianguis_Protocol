# Comprueba tu copia de Tianguis

Sirve para saber que el programa que descargaste es el que publicó el proyecto y que nadie lo cambió. Usa `ssh-keygen`, que ya viene con Linux, macOS y Windows 10 o posterior.

Descarga en una misma carpeta: el archivo para tu sistema, `SHA256SUMS`, `SHA256SUMS.sig` y `FIRMANTES`.

## 1. Comprueba la firma

En Linux y macOS:

```
ssh-keygen -Y verify -f FIRMANTES -I leo-konig@proton.me -n tianguis-release -s SHA256SUMS.sig < SHA256SUMS
```

En Windows, abre **Símbolo del sistema** (`cmd`, no PowerShell) y usa la misma línea.

Debe decir `Good "tianguis-release" signature` y, al final, una huella que empieza con `SHA256:`.

## 2. Comprueba de quién es la llave

Esa huella debe ser igual a la que el proyecto publica **en otro sitio**, no solo junto a la descarga. Quien pudiera cambiar los archivos también podría cambiar `FIRMANTES`, y la firma saldría bien. Este paso es el que da sentido a los demás.

Solo hace falta la primera vez: guarda ese `FIRMANTES` y úsalo con las versiones siguientes.

## 3. Comprueba el archivo

| Sistema | Orden |
| --- | --- |
| Linux | `sha256sum -c --ignore-missing SHA256SUMS` |
| macOS | `shasum -a 256 -c --ignore-missing SHA256SUMS` |
| Windows (cmd) | `certutil -hashfile tianguis-0.5.9-windows-x86_64.zip SHA256` y compáralo con `SHA256SUMS` |

Si algo no coincide, no lo instales y avisa a leo-konig@proton.me.

## 4. La primera vez que lo abras

Los ejecutables no llevan la firma comercial que piden Windows y macOS, así que el sistema puede avisar o bloquearlos. Si ya comprobaste la firma con los pasos anteriores:

- **Windows:** elige "Más información" y después "Ejecutar de todas formas".
- **macOS:** ejecuta `xattr -d com.apple.quarantine tianguis` en la carpeta del programa.
- **Linux:** necesita un sistema de 2022 o posterior (glibc 2.35).

## Para desconfiados: ¿el zip del código sale del código público?

El zip del código es reproducible. Los ejecutables no: si prefieres no confiar en ellos, compílalos. Con el código de esa versión:

```
python tools/publicar_version.py --comparar ruta/al/tianguis-0.5.9.zip
```

## Lo que esto no prueba

La firma dice quién publicó el programa, no que no tenga errores. Tianguis todavía no ha pasado una auditoría externa.
