# Un puesto llevado por un grupo

Para un puesto de voluntarios, una asociación o una cooperativa. Ninguna persona puede cambiar sola quién lleva el puesto, y cada decisión queda publicada.

## Antes de empezar

- **Cuántas firmas.** Más de la mitad del grupo. Con 5 personas, 3 es buen número: soporta que falten dos y que una actúe mal.
- **Quiénes.** Personas que no vivan ni trabajen en el mismo lugar.
- **A nombre de quién están el dominio y el servidor.** El programa no lo resuelve. Que al menos dos personas tengan acceso, y escríbanlo en su primera decisión.

## 1. Cada persona crea sus llaves

En su propio equipo, con [el programa instalado](publicar.md):

```
tianguis group member --name Ana --out ./mis-llaves
```

Comparte solo `miembro.json`. Los archivos `.pem` no se comparten con nadie, tampoco con el grupo.

## 2. Alguien propone el grupo

```
tianguis group create --name "Plaza Común" --threshold 3 --domain juegos.ejemplo.org \
  --member ana.json --member beto.json --member caro.json --member dani.json --member eli.json --out grupo.json
```

`grupo.json` pasa de persona en persona, por correo o mensaje. Cada quien lo revisa y firma:

```
tianguis group sign grupo.json --key ./mis-llaves/raiz.pem
```

Con 3 firmas, todas las personas ejecutan `tianguis group accept plaza grupo.json` para guardar su copia. "plaza" es el nombre corto que usará cada quien en su equipo.

## 3. Publicar el puesto

```
tianguis stall create ./puesto --name "Plaza Común" --url https://juegos.ejemplo.org
tianguis group publish plaza --to ./puesto
```

La página dirá quién lleva el puesto y cuántas firmas necesita cada cambio.

## 4. Registrar decisiones

```
tianguis group decide plaza --title "Entra Fer, sale Caro" --text "Caro se mudó y lo pidió." --votes 9,1,2 --out decision.json
```

La firman con `operacion.pem`, la aceptan con `group accept` y se publica con `group publish`.

- **No escribas nombres completos ni datos de personas.** El registro es público y no se borra.
- El programa guarda el resultado de la votación, no la organiza. Cómo se vota lo decide el grupo.
- Una decisión equivocada se corrige con otra decisión, no se edita.

## 5. Cambiar a las personas

```
tianguis group change plaza --add fer.json --remove caro.json --decision 1 --out cambio.json
```

Firman con `raiz.pem` quienes ya estaban, hasta alcanzar el umbral. Si el umbral sube, también tiene que alcanzarse con el grupo nuevo.

Las llaves de operación caducan al año. Para renovar la tuya, crea otras llaves con `group member` y pide un cambio que agregue las nuevas y quite las anteriores.

## Si algo sale mal

| Problema | Qué pasa |
| --- | --- |
| Alguien pierde su llave | El resto la quita con un cambio |
| A alguien le roban su llave | Con una sola no se puede hacer nada. Quítenla pronto |
| Se pierden más llaves de las que sobran | El grupo no puede cambiar nada más. Los juegos publicados siguen funcionando, pero hay que crear otro grupo |
| Quien tiene el servidor se va | Cualquiera copia el puesto con `stall mirror`. El grupo cambia su `--domain` al nuevo |
| Alguien publica un registro recortado | El programa de quien ya lo había visto lo avisa |

## Límites

- El grupo firma su identidad, sus decisiones y su relación con el puesto. **Todavía no firma juegos ni alertas en grupo**: eso lo sigue haciendo cada estudio.
- La lista de títulos del puesto no va firmada. Quien controla el servidor puede quitar uno, aunque no puede alterar ningún juego.
- Quien visita el puesto por primera vez no tiene con qué comparar el registro.
