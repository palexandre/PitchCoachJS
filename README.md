# PitchCoachJS ♪

**Practica a cantar como en un karaoke… pero con alguien que te escucha.**

PitchCoach es una librería JavaScript **vanilla, sin dependencias y sin build**. Carga una melodía con letra (MIDI, KAR, UltraStar o JSON), la dibuja como barras que avanzan, escucha tu voz por el micrófono y te puntúa en tiempo real: la letra se pone verde cuando das la nota, salen estrellas cuando mantienes la afinación y al final recibes nota (S/A/B/C/D) y de 0 a 5 estrellas.

![PitchCoach en acción](docs/screenshot.png)

## Probar el ejemplo

**Demo online:** https://palexandre.github.io/PitchCoachJS/example/

```bash
npm run dev          # sirve el repo en http://localhost:5173
# abre http://localhost:5173/example/
```

(Cualquier servidor estático vale; los módulos ES no funcionan abriendo el HTML con `file://`.)

La página de ejemplo es una app completa y responsive (móvil primero):

- **Inicio**: un botón para **practicar una canción**, acceso rápido a la última que practicaste, **crear** e **importar**.
- **Selector de canciones**: buscador por título, artista o letra (sin importar tildes ni mayúsculas), filtros (Todas, Mías, Importadas, Incluidas, Con récord, Sin practicar; el color de cada portada indica lo mismo: incluida, importada o tuya) y orden por título, artista, duración, fecha añadida, última vez practicada o récord. Pensado para cientos de canciones.
- **Ficha de canción** (hoja inferior en móvil): duración, notas, tesitura, récord y un resumen de ajustes. **Cantar** pide el micrófono; **Escuchar** (demo) se canta sola enviando la guía al detector; **Compartir** manda la canción en un enlace corto de is.gd (sin cuenta): la canción va cifrada y la clave solo en el `#` del enlace corto, así que is.gd guarda texto ilegible. Si is.gd no responde, se comparte el enlace largo con la canción comprimida tras el `#`.
- **Paquetes de canciones**: importa un ZIP con varias canciones (MIDI, KAR, UltraStar o JSON, en carpetas o no) de una vez. Salta las que ya vienen en la app y, si alguna ya la tenías, pregunta una vez si reemplazarlas (conservando récords y tono).
- **Prueba de voz** (en Ajustes; es obligatoria antes de cantar la primera vez): cantas de lo más grave a lo más agudo mientras una bolita sobre una regla sigue tu voz y marca el rango alcanzado. Dice tu tipo de voz orientativo y tu zona cómoda, y cada canción se pone sola en tu tono. Si al terminar fallas sobre todo las notas agudas o las graves, propone mover esa canción un semitono.
- **Cancelación de eco siempre activa** al cantar. Al empezar se comprueba que el micrófono no capta el altavoz; si aun así lo capta (móviles donde la cancelación no funciona), propone auriculares o cantar sin guía. Durante la partida, si la app se oye a sí misma, se detiene y vuelve a comprobar.
- **Partida a pantalla completa**: solo el escenario, la pausa, la nota que estás cantando y la puntuación. Respeta el notch, mantiene la pantalla encendida y se pausa al cambiar de app.
- **Pausa**: continuar, repetir la frase actual en bucle, empezar de nuevo, ajustes o salir. Espacio/Esc también pausan; el botón atrás del móvil sale.
- **Ajustes** (dificultad, velocidad, tono por canción, octava, volúmenes, retraso del micro, Do-Re-Mi/C-D-E, pista de la voz en MIDI) guardados entre sesiones.
- **Resultados** con estrellas animadas, nota, desglose y aviso de nuevo récord.
- **Editor de canciones** («Crear canción», o «Editar» en cualquier canción):
  - **Grabar desde un piano de verdad**: deja el móvil cerca del piano, cuenta atrás de un compás y toca la melodía nota a nota. PitchCoach separa cada nota por el golpe de tecla (así distingue dos notas iguales seguidas) y la ajusta al tempo. No transcribe acordes.
  - Grabar **cantando**, o tocando el **piano de la pantalla** / el teclado del ordenador (`A W S E D F T G Y H U J K`, `Z`/`X` cambian de octava).
  - Escribir nota a nota: elige la duración (semicorchea… redonda), toca una tecla y la nota se añade en el cursor. Toca una nota para seleccionarla, arrástrala para moverla o estira su borde para alargarla.
  - **Letra** como texto normal (`can-ción`, salto de línea = frase nueva) que se reparte sola entre las notas, con contador de sílabas/notas.
  - Escuchar con órgano y metrónomo, tempo y compás, deshacer/rehacer, autoguardado del borrador y **Probar cantando**. Las canciones se guardan en tu biblioteca, dentro del dispositivo; para pasarlas a otros, **Compartir** desde su ficha.
- Arrastra un `.mid`, `.kar`, `.txt` (UltraStar) o `.json` sobre la página para importarlo.

## Instalar como app (PWA)

La demo es una PWA: desde https://palexandre.github.io/PitchCoachJS/example/ puedes instalarla y funciona **sin conexión**.

- **Android / Chrome / Edge:** botón **Instalar** arriba a la derecha (o el menú del navegador → *Instalar app*).
- **iPhone / iPad:** botón **Instalar** → instrucciones para *Compartir → Añadir a pantalla de inicio* en Safari.
- Mantén pulsado el icono para ir directo a **Crear canción**. En ordenador, la app instalada puede **abrir archivos** `.mid`, `.kar`, `.txt` y `.json`.
- Cuando publiques cambios, la app avisa con **«Hay una versión nueva»** y se actualiza al pulsar *Actualizar*.

Si cambias archivos de `example/` o `src/`, ejecuta `npm run pwa` antes de publicar: actualiza la lista de archivos y la versión del service worker (`example/sw.js`). Los tests fallan si se te olvida. En `localhost` el service worker no se registra, para que veas siempre tus cambios; añade `?sw` a la URL para probarlo.

## Uso básico

```html
<canvas id="stage" style="width:100%;height:480px"></canvas>
<button id="go">Cantar</button>

<script type="module">
  import { PitchCoach, loadSong } from './src/index.js';

  const game = new PitchCoach(document.getElementById('stage'), { difficulty: 'normal' });
  game.load(await loadSong('songs/mi-cancion.mid'));

  document.getElementById('go').onclick = () => game.start(); // pide el micrófono

  game.on('note', (e) => console.log(e.note.lyric, e.rating, e.points));
  game.on('streak', (e) => console.log('¡racha!', e.level));
  game.on('end', (r) => console.log(r.grade, r.stars, r.score));
</script>
```

> `start()` debe llamarse desde un clic (los navegadores solo permiten audio y micrófono tras un gesto del usuario).

## API

### `loadSong(source, opts?) → Promise<Song>`

`source` puede ser un `File`/`Blob`, `ArrayBuffer`/`Uint8Array`, una URL, texto UltraStar/JSON o un objeto JSON. El formato se detecta solo.

| opción | |
|---|---|
| `format` | `'midi' \| 'ultrastar' \| 'json'` para forzarlo |
| `melody` | MIDI: pista de la voz como `"pista:canal"` (ver `song.meta.candidates`) |
| `title` | sobrescribe el título |

### `new PitchCoach(canvas, options?)`

| opción | por defecto | |
|---|---|---|
| `difficulty` | `'normal'` | `'facil'` (±100 cents), `'normal'` (±55), `'dificil'` (±30) |
| `tolerance` | – | cents permitidos; anula `difficulty` |
| `octaveTolerant` | `true` | la nota correcta en otra octava cuenta (voces graves/agudas) |
| `transpose` | `0` | semitonos, para adaptar la canción a tu tesitura |
| `speed` | `1` | `0.6` = practicar más despacio |
| `guideVolume` | `0.35` | volumen de la melodía guía (0 = sin guía) |
| `accompanimentVolume` | `0.18` | resto de pistas del MIDI |
| `latency` | `0.06` | s de retraso del micrófono a compensar |
| `leadIn` | `3` | s de cuenta atrás antes de la primera nota |
| `streakStep` | `2` | s seguidos afinando para subir un nivel de racha |
| `notation` | `'solfege'` | nombres de la rejilla: `'solfege'` (Do4) o `'english'` (C4) |
| `pixelsPerSecond` | `'auto'` | zoom horizontal (px por segundo); `'auto'` se adapta al ancho |
| `insets` | `{}` | `{ top, bottom }` en px reservados para tus barras o el notch |
| `hud`, `lyricsLine`, `results` | `true` | dibujar marcador, frase karaoke y resultados en el canvas |
| `theme`, `labels` | | colores y textos (ver `DEFAULT_THEME`, `DEFAULT_LABELS`) |
| `audioContext` | | comparte el `AudioContext` de tu app |

Pasa `canvas = null` para usar el motor sin gráficos.

**Métodos:** `load(song)`, `start({ input: 'mic' | 'demo' | MediaStream | AudioNode, from })`, `pause()`, `resume()`, `togglePause()`, `stop()`, `seek(seg)`, `setLoop(inicio, fin)` / `setLoop(null)`, `set({ ...opciones })` en caliente, `currentTime`, `state`, `result`, `destroy()`.

**Eventos:**

| evento | datos |
|---|---|
| `note` | `{ note, rating: 'perfect'\|'great'\|'good'\|'miss', accuracy, points, combo, multiplier }` |
| `streak` | `{ seconds, level }` |
| `score` | `{ score, combo, multiplier, percent }` |
| `frame` | `{ time, pitch: { freq, midi, name, cents, hit, note } }` cada fotograma |
| `end` | `{ score, percent, grade, stars, maxCombo, counts }` |
| `load`, `start`, `pause`, `resume`, `seek`, `stop` | |

### Puntuación

La app de ejemplo lo explica también dentro de la propia app: **Ajustes → ¿Cómo se puntúa?**, o **¿Cómo se calcula?** en la pantalla de resultados.

**1. Dar la nota.** Mientras suena cada barra se escucha la voz unas 60 veces por segundo. Estás *afinado* si te desvías de la nota menos que el margen de la dificultad: ±1 semitono en Fácil, ±½ en Normal y ±30 cents en Difícil. Con `octaveTolerant` (activado por defecto) vale la misma nota en otra octava.

**2. Calificación de cada nota.** Se mide qué parte de la nota estuviste afinado; con el 80 % ya cuenta como 100 %, para perdonar el retraso al empezar.

| Calificación | Precisión |
|---|---|
| `perfect` (¡Perfecto!) | ≥ 85 % |
| `great` (¡Genial!) | ≥ 60 % |
| `good` (Bien) | ≥ 30 % |
| `miss` (fallo) | < 30 % |

**3. Puntos.** `puntos = precisión × 100 × peso × multiplicador`, y ×2 si la nota es dorada.
- *Peso*: duración de la nota entre la duración media de la canción, limitado entre 0,5 y 3 (las notas largas valen más).
- *Multiplicador de combo*: cada nota que no es `miss` suma 1 al combo y un `miss` lo reinicia. ×1 hasta 4 notas, ×2 desde 5, ×3 desde 15 y ×4 desde 30.
- Ejemplo: una nota de duración media al 90 % con combo 12 → 90 × 2 = 180 puntos.

**4. Rachas.** Cada 2 s seguidos afinado (`streakStep`) sube un nivel de racha y se emite el evento `streak`. Hasta 0,2 s de silencio no la corta (respirar, consonantes); desafinar sí. No suma puntos: es solo para animar.

**5. Nota final y estrellas.** La *afinación media* es la precisión de todas las notas ponderada por su duración; las no cantadas cuentan como 0 %.

| Afinación media | Nota | Estrellas |
|---|---|---|
| ≥ 90 % | S | 5 |
| ≥ 80 % | A | 4½ |
| ≥ 65 % | B | 3½ |
| ≥ 50 % | C | 3 |
| < 50 % | D | 0 a 2½ |

Las estrellas van de media en media (`min(5, redondeo(media / 0,9 × 10) / 2)`): cada 9 % de afinación media es media estrella.

**6. Récords.** En la app de ejemplo el récord de cada canción es la mejor puntuación cantando con micrófono (la demo no cuenta), guardada solo en el dispositivo.

## Piezas sueltas (para otros juegos)

Todo está exportado por separado, así puedes montar otros juegos, por ejemplo **tarjetas de solfeo** del tipo «canta esta nota»:

```js
import { PitchDetector, parsePitch, midiToName } from 'pitchcoach';

const objetivo = parsePitch('Sol4');            // 67
const det = new PitchDetector({ notation: 'solfege' });

det.on('pitch', (p) => {
  if (!p) return;                               // silencio
  const cents = (p.midi - objetivo) * 100;
  tarjeta.textContent = `${p.name} (${Math.round(cents)}¢)`;
  if (Math.abs(cents) < 40) acierto();
});
await det.start();                              // micrófono; det.stop() para soltarlo
```

| export | para qué |
|---|---|
| `PitchDetector` | micrófono → `{ freq, midi, note, name, cents, clarity, volume }`. `start({ loop:false })` + `read()` si prefieres tu propio bucle |
| `yin(buffer, sampleRate)` | el algoritmo de detección, puro |
| `Scorer` | puntuación/combos/rachas sobre cualquier `Song`, sin audio ni canvas |
| `Renderer` | solo el dibujo |
| `Synth` | reproduce la guía y el acompañamiento con Web Audio |
| `parsePitch`, `midiToName`, `midiToFreq`, `freqToMidi` | utilidades de notas (`'Do#4'`, `'Mib3'`, `'C4'`, `'Bb2'`…) |
| `parseMidi`, `midiToSong`, `ultrastarToSong`, `jsonToSong`, `finalizeSong` | lectores de formatos |
| `readZip` | lee un ZIP (sin comprimir o deflate) sin dependencias: `[{ name, bytes }]` |
| `addBreaths` | copia de la canción con un hueco para respirar al final de cada frase (opción `breaths` del juego) |
| `classifyVoice`, `fitKey`, `comfortZone` | tipo de voz (bajo, barítono, tenor, contralto, mezzo, soprano) a partir de un rango, y tono automático de una canción para ese rango |
| `Organ` | sonido de órgano sintetizado que mantiene cada nota hasta el final: `play(midi, { duration })`, `noteOn/noteOff` |
| `Piano` | sonido de piano sintetizado (sin muestras), con la misma interfaz |
| `PianoKeyboard` | teclado de piano en pantalla (táctil, glissando, teclado del ordenador) con eventos `noteon`/`noteoff` |
| `Metronome` | metrónomo preciso con acentos por compás |
| `NoteRecorder` | convierte en notas cuantizadas lo que llega de teclas (`noteOn/noteOff`), voz (`pitch`) o un instrumento real por micrófono (`instrument`) |
| `splitLyrics`, `joinLyrics` | letra en texto ⇄ una sílaba por nota |
| `draftToJSON`, `draftToMidi`, `songToDraft`, `writeMidi` | exportar canciones a JSON de PitchCoach o MIDI con letra |

## Formatos de canción

Un MIDI normal no trae letra, así que PitchCoach acepta varios formatos:

### MIDI / KAR con letra
- Letra en eventos **Lyric** (`FF 05`) en el mismo tick que cada nota, o eventos **Text** (`FF 01`) estilo `.kar` (`/` = nueva línea, `\` = párrafo, `@T` = título).
- Elige sola la pista de la voz (la que mejor encaja con la letra) y la deja monofónica; el resto suena como acompañamiento (la batería, canal 10, se ignora). Puedes elegir otra con `{ melody: '2:0' }`.

### UltraStar (`.txt`)
El formato de UltraStar/Vocaluxe/Performous; hay muchas canciones disponibles. `:` normal, `*` dorada, `F` libre, `-` salto de línea, `#RELATIVE` soportado.

```
#TITLE:Estrellita
#BPM:200
#GAP:2000
: 0 7 0 Es
: 8 7 0 tre
: 16 7 7 lli
- 56
```

### JSON de PitchCoach (pensado para escribir a mano)

```json
{
  "title": "Escala de Do",
  "bpm": 80,
  "notes": [
    ["r", 2],
    ["Do4", 1, "/Can-"], ["Re4", 1, "ción"],
    ["Mi4", 2, "bo-"], ["Fa4", 1, "ni-"], ["Sol4", 1, "ta"]
  ]
}
```

Cada nota es `[altura, duración en pulsos, sílaba]`; `"r"` es silencio. Una sílaba que acaba en `-` se une a la siguiente y `/` al inicio empieza línea nueva. También vale la forma explícita `{ "time": 1.5, "duration": 0.5, "pitch": "A4", "lyric": "la" }` en segundos.

## Estructura

```
src/             la librería (importa src/index.js)
  game.js        clase PitchCoach: orquesta todo
  pitch-detector.js, scorer.js, renderer.js, synth.js
  formats/       midi, ultrastar, json
example/         página de ejemplo + canciones tradicionales de muestra
tools/           generador de MIDI de ejemplo (no forma parte de la librería)
test/            node --test
```

```bash
npm test
```

## Licencia

MIT. Las canciones de ejemplo son tradicionales (dominio público).
