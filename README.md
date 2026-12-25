<div align="center">

# 🎙️ MicNotes

**Tus reuniones, escritas y resumidas en tu Mac. Nada sale de ella.**
**Your meetings, written and summarised on your Mac. Nothing leaves it.**

[English](#english) · [Español](#español)

<a href="https://github.com/xxWismaxx/micnotes-docs/releases/tag/v0.1.0"><img src="images/download-macos.svg" alt="Download for macOS" height="64"></a>

<sub>Version 0.1.0 · macOS 14.2+ · Apple Silicon · Free · 4 GB in three parts ([how to join them](#-download) · [cómo unirlas](#-descarga)) ·
<a href="https://github.com/xxWismaxx/micnotes-docs/releases">All releases</a></sub>

<img src="images/reunion.png" alt="MicNotes during a meeting: the live summary, the points and the transcript" width="900">

</div>

---

## English

MicNotes listens to **one app you pick** — the browser with your call, Teams, Zoom, Meet — turns what is said into
text and writes the notes while the meeting runs: the topic, the decisions, the tasks and the open questions, each
one with the minute it was said. It transcribes English and writes the notes in Spanish.

Speech recognition and the summaries run **on your Mac**, with models that travel inside the app. There is no
account, no server of ours, and no sign-up. **Audio is never written to disk**, and the text of a meeting only
leaves your Mac if you choose an external engine and authorize it, meeting by meeting, with the text of what is
sent in front of you.

> MicNotes writes a draft for you to check, not a record of the meeting. It tells nobody anything on your behalf,
> it makes no sound, and it never announces itself in your call.

### ✨ What it does

| | |
|---|---|
| 🎧 **It hears one app, not your whole Mac** | You pick the app that has the call. The microphone is off unless you turn it on; then your own voice is told apart from the rest. |
| ✍️ **Live transcript** | Text appears about half a second behind, with the minute of each phrase, the pauses marked, and no audio ever saved. |
| 🧠 **A summary that grows with the meeting** | Every half minute it rewrites the topic, the decisions, the tasks and the questions. If something is decided and then changed, you see both, with their times: the last one counts. |
| 🤷 **«Me perdí»** | One click and you get the last two minutes, summarised: what they are talking about now and what you missed. |
| 💡 **«Proponer»** | Up to three ideas to contribute: a question, a risk or a next step, each with the English phrase ready to say. It proposes; it never invents facts, numbers or commitments. |
| 💬 **Help to answer** | When someone says your name, it shows you the question in Spanish and up to two answers in English, with the phrases that led there. |
| 🗣️ **Who said what** | It tells voices apart and lets you name them; a voice you named before is recognised in the next meetings. |
| 🔁 **A second, slower pass** | When the meeting ends, a bigger model goes over the audio again and corrects the text, with the summary kept. |
| 📚 **Your vocabulary** | The names, products and terms of your work, so they come out written as they should. |
| 🔎 **A history you can ask** | Everything you save stays in a database on your disk: search without accents, by project, with the full transcript, and questions answered with the meetings as sources. |
| ✅ **Tasks where you work** | The open tasks of a meeting go to Reminders, Linear or Jira, one by one and only if you send them. |
| 🇪🇸 **Subtitles in Spanish** | What the others say, translated live on your Mac (macOS 26). |
| 💾 **Automatic draft** | While the meeting runs, an encrypted draft is kept with a key from your Keychain: if the Mac restarts, you get the meeting back. |
| 👂 **«Escuchar siempre»** | An app you mark in Settings — Teams, Zoom, Meet — makes MicNotes start listening by itself when a call begins. **It never ends or saves a meeting by itself: you do.** |
| 🪟 **Where you want it** | A window, a compact bar, a small panel in the menu bar or a side drawer with the summary and the live text. |
| 🔌 **Local, or the engine you choose** | The summaries run on your Mac by default. You can give each action — the live summary, «Me perdí», «Proponer», the full recap — its own engine: local, Codex, Claude, OpenAI or Anthropic. |

### 🔒 What stays on your Mac

- **The audio is never written to disk.** It is read, turned into text and dropped. With the second pass or voices
  on it stays in memory while the meeting lasts, and is erased when you save or discard it.
- **The text and the summaries stay on your disk**, in a database only your user can read.
- **Nothing goes to a provider without a visible authorization**, meeting by meeting, naming the engine, the model
  and exactly what is sent. An engine that fails is never replaced by another one behind your back.
- **API keys are never saved.** They live in the main window's memory while the app is open.
- **The automatic draft is encrypted** with a key kept in your Keychain.
- **MicNotes connects to the internet only** when you authorize an external engine for that meeting. With
  everything local, it never does.
- **It never notifies anyone**, makes no sound and adds no notice you did not ask for.

### 📊 Measured

On a Mac with Apple Silicon, with public recordings: meetings from the AMI corpus and a class from MIT. Word error
rate counts every word, including the fillers and crosstalk of a real meeting.

| | Headset | Far-field microphone |
|---|---|---|
| Live text, `base.en` (default) | 21.9% word error | 34.0% |
| Live text, `small.en` | 20.8% | 29.6% |
| Second pass, `large-v3-turbo` | 17.6% | 24.2% |

| | |
|---|---|
| **Who speaks** | 98.5% to 100% of the phrases attributed correctly in nine of ten meetings; in the tenth it merged two people (91.7%) |
| **Subtitles** | 289 ms median, 406 ms at the 95th percentile |
| **«Me perdí» and help to answer** | 2.0 to 4.2 s with the local model |
| **«Proponer»** | 3.8 to 5.8 s. Of 24 ideas read: 9 useful, 7 generic, 6 repeating what was said, 2 contradicting it. None invented numbers, dates or names |
| **Questions to your history** | Of 80: 67 right, 9 unanswered when they should have been, 3 wrong or incomplete, 1 invented |
| **The second pass of one hour** | 3 to 4.5 minutes |
| **With no meeting running** | 36 MB of memory and under 1% of one processor core |
| **During a meeting** | The live text keeps the GPU busy about 17% of the time with `base.en` and 43% with `small.en`, and uses about 4% of a core. The summary helper holds about 900 MB while it is loaded |
| **A history of 300 meetings** | The project list in 8 ms, the recents in 0.2 ms |

### 🖼️ Screenshots

<table>
  <tr>
    <td><img src="images/inicio.png" alt="Start screen: pick the app to listen to"></td>
    <td><img src="images/historial.png" alt="History with the saved meetings"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pick the app that has the call and start</sub></td>
    <td align="center"><sub>The history, with search and projects</sub></td>
  </tr>
  <tr>
    <td><img src="images/configuracion.png" alt="Settings with the switches of each feature"></td>
    <td><img src="images/bandeja.png" alt="Side panel in the menu bar"></td>
  </tr>
  <tr>
    <td align="center"><sub>Every feature has its own switch</sub></td>
    <td align="center"><sub>The side panel: summary and live text without the window</sub></td>
  </tr>
</table>

<div align="center"><img src="images/barra.png" alt="Compact bar" width="440"><br><sub>The compact bar, for when the meeting takes the screen</sub></div>

<sub>The screenshots have made-up data and are older than some of the newest features.</sub>

### 📥 Download

Needs a Mac with **Apple Silicon** and **macOS 14.2 or later** (the Spanish subtitles need macOS 26), and about
**9 GB** free while you install: 4 GB for the download and 4.5 GB for the app.

The models travel inside the app, so the disk image weighs 4 GB. GitHub takes at most 2 GB per file, so it comes in
three parts that you join once.

1. From the [0.1.0 release](https://github.com/xxWismaxx/micnotes-docs/releases/tag/v0.1.0), download `MicNotes-0.1.0.dmg.part1`, `.part2` and `.part3`.
2. Join them. Open **Terminal** and run:
   ```sh
   cd ~/Downloads && cat MicNotes-0.1.0.dmg.part* > MicNotes-0.1.0.dmg
   ```
3. Optional, to check that nothing broke on the way: `shasum -a 256 MicNotes-0.1.0.dmg` must print
   `5cfd6bbe4530df877176f3d07de11cdfe639097aa6bae6469b5c31c31eea8293`.
4. Open `MicNotes-0.1.0.dmg` and drag **MicNotes** onto **Applications**. You can delete the three parts.
5. Open MicNotes. The app is not notarized by Apple, so the first time go to **System Settings › Privacy &
   Security** and click **Open Anyway**.
6. Pick the app that has your call and allow the audio capture when macOS asks.

### 💬 Problems and ideas

[Open an issue](https://github.com/xxWismaxx/micnotes-docs/issues): what you did, what you expected and what
happened. Do not paste the text of a meeting that is not yours to share.

### ☕ Support

[Ko-fi](https://ko-fi.com/juancarlosvillarivera) ·
[PayPal](https://www.paypal.com/donate/?business=jcarlos.villa.rivera%40gmail.com).

### 📄 License

MicNotes is free to use, also for paid work, but it is **not open source** and its source code is not public.
**Selling it, redistributing it (re-uploading it or bundling it with other software, even for free), modifying it,
or reverse engineering it needs the author's written consent.** Share the link to this page instead. Full terms:
[LICENSE](LICENSE). The components and models made by others, with their own licenses, are in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## Español

MicNotes escucha **una sola app que vos elegís** — el navegador con tu llamada, Teams, Zoom, Meet —, pasa a texto lo
que se dice y escribe las notas mientras la reunión pasa: el tema, las decisiones, los pendientes y las preguntas
abiertas, cada uno con el minuto en que se dijo. Transcribe en inglés y escribe las notas en español.

El reconocimiento de voz y los resúmenes corren **en tu Mac**, con modelos que viajan dentro de la app. No hay
cuenta, ni servidor nuestro, ni registro. **El audio nunca se escribe en el disco**, y el texto de una reunión solo
sale de tu Mac si elegís un motor externo y lo autorizás, reunión por reunión, con el texto de lo que se envía a la
vista.

> MicNotes escribe un borrador para que lo revises, no un acta. No le comunica nada a nadie en tu nombre, no emite
> sonidos y nunca se anuncia en tu llamada.

### ✨ Qué hace

| | |
|---|---|
| 🎧 **Escucha una app, no toda tu Mac** | Elegís la app que tiene la llamada. El micrófono está apagado salvo que lo prendas; ahí tu propia voz se distingue del resto. |
| ✍️ **Transcripción en vivo** | El texto aparece medio segundo después, con el minuto de cada frase, las pausas marcadas y sin guardar audio. |
| 🧠 **Un resumen que crece con la reunión** | Cada medio minuto reescribe el tema, las decisiones, los pendientes y las preguntas. Si algo se decide y después se corrige, ves las dos cosas con su hora: vale la última. |
| 🤷 **«Me perdí»** | Un clic y tenés los últimos dos minutos resumidos: de qué están hablando y qué te perdiste. |
| 💡 **«Proponer»** | Hasta tres ideas para aportar: una pregunta, un riesgo o un paso a seguir, cada una con la frase en inglés lista para decir. Propone; nunca inventa hechos, cifras ni compromisos. |
| 💬 **Ayuda para responder** | Cuando alguien te nombra, te muestra la pregunta en español y hasta dos respuestas en inglés, con las frases que llevaron ahí. |
| 🗣️ **Quién dijo qué** | Distingue las voces y te deja ponerles nombre; una voz que ya nombraste se reconoce en las próximas reuniones. |
| 🔁 **Una segunda pasada, más lenta** | Al terminar, un modelo más grande vuelve sobre el audio y corrige el texto, conservando el resumen. |
| 📚 **Tu vocabulario** | Los nombres, productos y términos de tu trabajo, para que salgan escritos como corresponde. |
| 🔎 **Un historial al que le podés preguntar** | Todo lo que guardás queda en una base en tu disco: búsqueda sin acentos, por proyecto, con la transcripción completa, y preguntas respondidas con las reuniones como fuente. |
| ✅ **Pendientes donde trabajás** | Los pendientes de una reunión van a Recordatorios, Linear o Jira, de a uno y solo si los mandás. |
| 🇪🇸 **Subtítulos en español** | Lo que dicen los demás, traducido en vivo en tu Mac (macOS 26). |
| 💾 **Borrador automático** | Mientras la reunión corre se guarda un borrador cifrado con una clave de tu llavero: si la Mac se reinicia, recuperás la reunión. |
| 👂 **«Escuchar siempre»** | Una app que marcás en Configuración — Teams, Zoom, Meet — hace que MicNotes empiece a escuchar sola cuando arranca una llamada. **Nunca finaliza ni guarda una reunión sola: eso lo hacés vos.** |
| 🪟 **Donde la quieras** | Una ventana, una barra compacta, un panel chico en la barra de menús o un panel lateral con el resumen y el texto en vivo. |
| 🔌 **Local, o el motor que elijas** | Los resúmenes corren en tu Mac por defecto. Podés darle a cada acción — el resumen en vivo, «Me perdí», «Proponer», el resumen completo — su propio motor: local, Codex, Claude, OpenAI o Anthropic. |

### 🔒 Qué se queda en tu Mac

- **El audio nunca se escribe en el disco.** Se lee, se pasa a texto y se descarta. Con la segunda pasada o las
  voces prendidas queda en memoria mientras dura la reunión, y se borra al guardarla o descartarla.
- **El texto y los resúmenes quedan en tu disco**, en una base que solo puede leer tu usuario.
- **Nada sale a un proveedor sin una autorización visible**, reunión por reunión, que nombra el motor, el modelo y
  exactamente qué se envía. Un motor que falla nunca se reemplaza por otro a tus espaldas.
- **Las claves de API no se guardan.** Viven en la memoria de la ventana principal mientras la app está abierta.
- **El borrador automático está cifrado** con una clave guardada en tu llavero.
- **MicNotes se conecta a internet solo** cuando autorizás un motor externo para esa reunión. Con todo local, nunca.
- **No le avisa a nadie**, no emite sonidos y no agrega avisos que no pediste.

### 📊 Medido

En una Mac con Apple Silicon, con grabaciones públicas: reuniones del corpus AMI y una clase del MIT. El error de
palabras cuenta todas, incluidas las muletillas y los cruces de una reunión real.

| | Auriculares | Micrófono lejano |
|---|---|---|
| Texto en vivo, `base.en` (por defecto) | 21,9% de error de palabras | 34,0% |
| Texto en vivo, `small.en` | 20,8% | 29,6% |
| Segunda pasada, `large-v3-turbo` | 17,6% | 24,2% |

| | |
|---|---|
| **Quién habla** | De 98,5% a 100% de las frases bien atribuidas en nueve de diez reuniones; en la décima fundió dos personas (91,7%) |
| **Subtítulos** | Mediana de 289 ms, percentil 95 de 406 ms |
| **«Me perdí» y ayuda para responder** | De 2,0 a 4,2 s con el modelo local |
| **«Proponer»** | De 3,8 a 5,8 s. De 24 ideas leídas: 9 útiles, 7 genéricas, 6 repiten lo dicho y 2 lo contradicen. Ninguna inventó cifras, fechas ni nombres |
| **Preguntas al historial** | De 80: 67 bien, 9 sin responder debiendo, 3 mal o incompletas y 1 inventada |
| **La segunda pasada de una hora** | De 3 a 4,5 minutos |
| **Sin reunión** | 36 MB de memoria y menos del 1% de un núcleo |
| **Durante una reunión** | El texto en vivo ocupa el GPU un 17% del tiempo con `base.en` y un 43% con `small.en`, y usa un 4% de un núcleo. El auxiliar de resúmenes ocupa unos 900 MB mientras está cargado |
| **Un historial de 300 reuniones** | La lista de proyectos en 8 ms, las recientes en 0,2 ms |

### 🖼️ Capturas

<table>
  <tr>
    <td><img src="images/inicio.png" alt="Pantalla de inicio: elegir la app que se va a escuchar"></td>
    <td><img src="images/historial.png" alt="Historial con las reuniones guardadas"></td>
  </tr>
  <tr>
    <td align="center"><sub>Elegís la app que tiene la llamada y empezás</sub></td>
    <td align="center"><sub>El historial, con búsqueda y proyectos</sub></td>
  </tr>
  <tr>
    <td><img src="images/configuracion.png" alt="Configuración con el interruptor de cada función"></td>
    <td><img src="images/bandeja.png" alt="Panel lateral en la barra de menús"></td>
  </tr>
  <tr>
    <td align="center"><sub>Cada función tiene su interruptor</sub></td>
    <td align="center"><sub>El panel lateral: resumen y texto en vivo sin la ventana</sub></td>
  </tr>
</table>

<div align="center"><img src="images/barra.png" alt="Barra compacta" width="440"><br><sub>La barra compacta, para cuando la reunión se lleva la pantalla</sub></div>

<sub>Las capturas tienen datos ficticios y son anteriores a algunas de las funciones más nuevas.</sub>

### 📥 Descarga

Necesita una Mac con **Apple Silicon** y **macOS 14.2 o posterior** (los subtítulos en español piden macOS 26), y
unos **9 GB** libres mientras instalás: 4 GB de la descarga y 4,5 GB de la app.

Los modelos viajan dentro de la app, así que la imagen de disco pesa 4 GB. GitHub acepta como máximo 2 GB por
archivo, así que viene en tres partes que se unen una sola vez.

1. Desde la [versión 0.1.0](https://github.com/xxWismaxx/micnotes-docs/releases/tag/v0.1.0), descargá `MicNotes-0.1.0.dmg.part1`, `.part2` y `.part3`.
2. Unilas. Abrí **Terminal** y ejecutá:
   ```sh
   cd ~/Downloads && cat MicNotes-0.1.0.dmg.part* > MicNotes-0.1.0.dmg
   ```
3. Opcional, para comprobar que nada se rompió en el camino: `shasum -a 256 MicNotes-0.1.0.dmg` tiene que mostrar
   `5cfd6bbe4530df877176f3d07de11cdfe639097aa6bae6469b5c31c31eea8293`.
4. Abrí `MicNotes-0.1.0.dmg` y arrastrá **MicNotes** a **Aplicaciones**. Ya podés borrar las tres partes.
5. Abrí MicNotes. La app no está notarizada por Apple, así que la primera vez andá a **Ajustes del Sistema ›
   Privacidad y seguridad** y tocá **Abrir igualmente**.
6. Elegí la app que tiene tu llamada y permití la captura de audio cuando macOS lo pida.

### 💬 Problemas e ideas

[Abrí un issue](https://github.com/xxWismaxx/micnotes-docs/issues): qué hiciste, qué esperabas y qué pasó. No pegues
el texto de una reunión que no te corresponde compartir.

### ☕ Apoyo

[Ko-fi](https://ko-fi.com/juancarlosvillarivera) ·
[PayPal](https://www.paypal.com/donate/?business=jcarlos.villa.rivera%40gmail.com).

### 📄 Licencia

MicNotes es de uso gratuito, también para trabajos pagos, pero **no es de código abierto** y su código fuente no es
público. **Venderlo, redistribuirlo (resubirlo o incluirlo en otro software, aunque sea gratis), modificarlo o
aplicarle ingeniería inversa requiere el consentimiento por escrito del autor.** En su lugar, compartí el enlace a
esta página. Condiciones completas: [LICENSE](LICENSE). Los componentes y modelos hechos por otros, con sus propias
licencias, están en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center"><sub>

This repository holds only the documentation and the releases of MicNotes; the source code is not public. ·
Este repositorio solo contiene la documentación y las versiones publicadas de MicNotes; el código fuente no es
público.

© 2026 Juan Carlos Villa. All rights reserved. [LICENSE](LICENSE) · Third-party components and their licenses:
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

</sub></div>
