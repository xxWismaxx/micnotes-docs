# Third-party components

MicNotes ships with these components and models, unmodified. Each one keeps its own license, and those licenses
give you rights that the MicNotes license does not limit.

## Models

| Model | What it does in MicNotes | License |
|---|---|---|
| **Whisper** `base.en`, `small.en` and `large-v3-turbo` (8-bit), OpenAI, converted by the whisper.cpp project | Turns speech into text: the first two live, the third in the second pass | MIT, © 2022 OpenAI · [openai/whisper](https://github.com/openai/whisper), [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| **Qwen3-4B** (4-bit), Alibaba Cloud | Writes the summaries, «Me perdí», «Proponer» and the answers about your history, on your Mac | Apache-2.0 · [Qwen/Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) |
| **Nemotron 3 Diarization**, NVIDIA; ONNX export by sherpa-onnx | Tells apart who is speaking | OpenMDW 1.1 · [nvidia/Nemotron-3-Diarization](https://huggingface.co/nvidia/Nemotron-3-Diarization) |
| **WeSpeaker ResNet34-LM**, trained on VoxCeleb2; ONNX export by sherpa-onnx | The voice print that recognises a person you named before | CC BY 4.0 · [Wespeaker/wespeaker-voxceleb-resnet34-LM](https://huggingface.co/Wespeaker/wespeaker-voxceleb-resnet34-LM) |
| **Granite Embedding 97M multilingual** (8-bit), IBM | Finds the right meetings when you ask your history a question | Apache-2.0 · [ibm-granite](https://huggingface.co/ibm-granite) |

## Libraries

| Component | What it does in MicNotes | License |
|---|---|---|
| **whisper.cpp** and **ggml** | Run Whisper on the Mac's GPU, with Metal | MIT · [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| **llama.cpp** and **ggml** | Run Qwen and the search model, in a helper process of their own | MIT · [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| **whisper-rs**, **llama-cpp-2** | Reach those two from Rust | MIT (whisper-rs), MIT or Apache-2.0 (llama-cpp-2) |
| **sherpa-onnx** and **ONNX Runtime** | Run the two voice models | Apache-2.0 · [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) |
| **Tauri** and **WRY** | The window and the menu bar panel, drawn by macOS's own WebKit | MIT or Apache-2.0 · [tauri-apps/tauri](https://github.com/tauri-apps/tauri) |
| **SQLite**, through **rusqlite** | The history on your disk | Public domain (SQLite), MIT (rusqlite) · [sqlite.org](https://sqlite.org) |
| **ring** | Encrypts the automatic draft with a key kept in your Keychain | ISC-style and OpenSSL licenses · [briansmith/ring](https://github.com/briansmith/ring) |
| **rustls** and **reqwest** | The connection to an external engine, when you authorize one | MIT or Apache-2.0 |
| **rfd**, **hound**, **ctrlc**, **serde_json** | The save panel, reading a WAV in the command line tool, Ctrl+C, and JSON | MIT or Apache-2.0 |
| **Apple frameworks**: Core Audio, AVFoundation, AppKit, EventKit, Security, Translation | Taking an app's audio and the microphone, the window and the menu bar, Reminders, the Keychain, and the Spanish subtitles | Apple's licenses, part of macOS |
| **Rust** and its standard library | The language MicNotes is written in | MIT or Apache-2.0 |

The full license texts of the models travel inside the app, next to each model.

Codex and Claude, when you choose them as engines, are run by their own official programs, installed and signed in
by you; MicNotes neither ships them nor reads their credentials. OpenAI and Anthropic, when you choose them with an
API key, are their companies' services under their own terms.

---

# Componentes de terceros

MicNotes incluye estos componentes y modelos, sin modificar. Cada uno conserva su licencia, y esas licencias te dan
derechos que la licencia de MicNotes no limita.

## Modelos

| Modelo | Qué hace en MicNotes | Licencia |
|---|---|---|
| **Whisper** `base.en`, `small.en` y `large-v3-turbo` (8 bits), de OpenAI, convertidos por whisper.cpp | Pasan la voz a texto: los dos primeros en vivo, el tercero en la segunda pasada | MIT, © 2022 OpenAI |
| **Qwen3-4B** (4 bits), de Alibaba Cloud | Escribe los resúmenes, «Me perdí», «Proponer» y las respuestas sobre tu historial, en tu Mac | Apache-2.0 |
| **Nemotron 3 Diarization**, de NVIDIA; conversión a ONNX de sherpa-onnx | Distingue quién habla | OpenMDW 1.1 |
| **WeSpeaker ResNet34-LM**, entrenado con VoxCeleb2; conversión a ONNX de sherpa-onnx | La huella de voz que reconoce a alguien que ya nombraste | CC BY 4.0 |
| **Granite Embedding 97M multilingüe** (8 bits), de IBM | Encuentra las reuniones que corresponden cuando le preguntás al historial | Apache-2.0 |

## Bibliotecas

| Componente | Qué hace en MicNotes | Licencia |
|---|---|---|
| **whisper.cpp** y **ggml** | Ejecutan Whisper en el GPU de la Mac, con Metal | MIT |
| **llama.cpp** y **ggml** | Ejecutan Qwen y el modelo de búsqueda, en un proceso auxiliar aparte | MIT |
| **whisper-rs**, **llama-cpp-2** | Los conectan con Rust | MIT; MIT o Apache-2.0 |
| **sherpa-onnx** y **ONNX Runtime** | Ejecutan los dos modelos de voces | Apache-2.0 |
| **Tauri** y **WRY** | La ventana y el panel de la barra de menús, dibujados por el WebKit de macOS | MIT o Apache-2.0 |
| **SQLite**, con **rusqlite** | El historial en tu disco | Dominio público (SQLite), MIT (rusqlite) |
| **ring** | Cifra el borrador automático con una clave guardada en tu llavero | Licencias tipo ISC y OpenSSL |
| **rustls** y **reqwest** | La conexión con un motor externo, cuando autorizás uno | MIT o Apache-2.0 |
| **rfd**, **hound**, **ctrlc**, **serde_json** | El panel de guardar, leer un WAV desde la terminal, Ctrl+C y JSON | MIT o Apache-2.0 |
| **Frameworks de Apple**: Core Audio, AVFoundation, AppKit, EventKit, Security, Translation | Tomar el audio de una app y el micrófono, la ventana y la barra de menús, Recordatorios, el llavero y los subtítulos en español | Licencias de Apple, parte de macOS |
| **Rust** y su biblioteca estándar | El lenguaje en el que está escrito MicNotes | MIT o Apache-2.0 |

Los textos completos de las licencias de los modelos viajan dentro de la app, junto a cada modelo.

Codex y Claude, si los elegís como motores, los ejecuta su propio programa oficial, instalado y con la sesión
iniciada por vos; MicNotes no los incluye ni lee sus credenciales. OpenAI y Anthropic, si los elegís con una clave
de API, son servicios de sus empresas y se rigen por sus términos.
