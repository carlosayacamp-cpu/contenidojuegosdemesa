# contenidojuegosdemesa

Contenido (preguntas y temas) de los juegos de mesa para la tele. Las apps lo leen desde aquí, así que se puede agregar o corregir preguntas sin reinstalar el juego.

> Este repositorio es **público**: cualquiera con el enlace puede ver las preguntas. Así la tele lo puede leer sin contraseña. No pongas aquí nada privado.

## Carrera del Saber

| Archivo | Tablero | Preguntas |
|---|---|---|
| `carrera-del-saber/preguntas.json` | Carrera del Saber (cultura general) | 1000 (unas 167 por tema) · versión 2 |
| `carrera-del-saber/preguntas-biblia.json` | Lecciones de la Biblia | 1000 (Egipto 140; Profetas, Jesús, Reyes y Cristianos unas 173) · versión 5 · basadas en el libro *Lecciones que aprendo de la Biblia* |
| `carrera-del-saber/preguntas-personajes.json` | Personajes de la Biblia (un tema: `per`) | 142 · versión 1 · necesita la app 1.7.0 |
| `carrera-del-saber/preguntas-general.json` | General de la Biblia (un tema: `gen`: lugares, objetos, fechas, cualidades cristianas, mandamientos, milagros) | 155 · versión 1 · necesita la app 1.7.0 |

### Cómo está hecho cada archivo

```json
{
  "version": 1,
  "temas": {
    "geo": {
      "nombre": "Geografía",
      "corto": "Geografía",
      "preguntas": [
        ["¿Pregunta?", "Respuesta correcta", "Incorrecta", "Incorrecta", "Incorrecta"]
      ]
    }
  }
}
```

- Cada pregunta va en un renglón: **primero el texto, luego la respuesta correcta y después 3 incorrectas**. El juego revuelve las respuestas.
- Cada tablero tiene **6 temas** con claves fijas (Carrera del Saber: `geo`, `his`, `cie`, `dep`, `art`, `ent`; Biblia: `com`, `egi`, `rey`, `pro`, `jes`, `cri`). Se les puede cambiar el `nombre` y el `corto` (el que sale en la casilla), pero no la clave.
- **Al cambiar algo, sube `version` en 1.** La tele solo descarga si la versión es más nueva que la que ya tiene.
- Cuidado con las comas: entre preguntas va una coma, después de la última no. Si el archivo queda mal escrito, la tele lo ignora y sigue usando las preguntas que ya tenía.
- Tablero de la Biblia: cada pregunta sale de lo que publica el libro *Lecciones que aprendo de la Biblia* (la historia de cada lección y los pasajes que esa lección indica). No hace falta poner la cita.
- Temas del tablero general: sin religión, supersticiones, astrología, magia ni juegos de azar. Las preguntas de cultura general y de nivel familiar.
- Para agregar, pon las preguntas nuevas **junto a las que ya están** (no las borres): la tele usa exactamente lo que trae el archivo.
- Las cuentas de matemáticas de Ciencia las inventa el juego al momento; no van aquí.

### Cómo llega a la tele
1. Edita el archivo aquí en GitHub (botón del lápiz), sube `version` en 1 y guarda («Commit changes»).
2. Espera unos 5 minutos (GitHub tarda en mostrar el cambio).
3. En la tele, en el menú de inicio de Carrera del Saber: **Preguntas → Actualizar**. Dice qué versión bajó y cuántas preguntas tiene.

Se necesita la app 1.6.0 o más nueva.
