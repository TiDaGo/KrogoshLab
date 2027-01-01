# Third-party components / Компоненты третьих лиц

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
KrogosLab uses the following components. Each is the property of its authors and is distributed under its own license; the KrogosLab license does not change those licenses.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
KrogosLab использует перечисленные ниже компоненты. Каждый принадлежит своим авторам и распространяется на собственной лицензии; лицензия KrogosLab эти лицензии не меняет.

## Included libraries / Встроенные библиотеки

| Component / Компонент | Used for / Для чего | License / Лицензия |
|---|---|---|
| .NET runtime, ASP.NET Core — Microsoft | program runtime, local web server / среда выполнения, локальный веб-сервер | MIT |
| NAudio — Mark Heath and contributors | audio capture (Live subtitles and Talking avatar modules) / захват звука (модули «Субтитры» и «Говорящий персонаж») | MIT |
| Whisper.net — Sandro Hanea; whisper.cpp, ggml — Georgi Gerganov and contributors | local Whisper engine / локальный движок Whisper | MIT |
| Vosk API — Alpha Cephei Inc. (based on Kaldi) | local light engine / локальный лёгкий движок | Apache-2.0 |
| ONNX Runtime — Microsoft | local translation / локальный перевод | MIT |
| Microsoft.ML.Tokenizers — Microsoft | local translation / локальный перевод | MIT |
| MinGW runtime (libstdc++, libgcc, libwinpthread), shipped with Vosk / поставляется с Vosk | Vosk runtime / работа Vosk | GPL-3.0 with GCC Runtime Library Exception; libwinpthread — MIT/BSD |
| three.js 0.187.0 — © 2010–2026 three.js authors, github.com/mrdoob/three.js | 3D models (Talking avatar module) / 3D-модели (модуль «Говорящий персонаж») | MIT |
| @pixiv/three-vrm 3.6.1 — © 2019–2026 pixiv Inc., github.com/pixiv/three-vrm | VRM models (Talking avatar module) / VRM-модели (модуль «Говорящий персонаж») | MIT |

## Included 3D models (Talking avatar module) / Встроенные 3D-модели (модуль «Говорящий персонаж»)

| Model / Модель | Author, source / Автор, источник | License / Лицензия |
|---|---|---|
| **Seed-san** | © VirtualCast, Inc. — [vrm-c/vrm-specification](https://github.com/vrm-c/vrm-specification/tree/master/samples/Seed-san) | [VRM Public License 1.0](https://vrm.dev/licenses/1.0/) |
| **Goblin Simple** | © marianofer1996 — [Sketchfab](https://sketchfab.com/3d-models/goblin-simple-b4916554ec4441d6bd363c2176a6bb6c). Modified by KrogosLab: converted to VRM, added eye bones, eyelids, a mouth cavity and face shapes, removed the background and animations / Изменено KrogosLab: переделано в VRM, добавлены кости глаз, веки, полость рта и формы лица, удалены фон и анимации | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| VRM1 Constraint Twist Sample | © 2022 pixiv Inc. — [pixiv/three-vrm](https://github.com/pixiv/three-vrm/tree/release/packages/three-vrm/examples/models) | [VRM Public License 1.0](https://vrm.dev/licenses/1.0/) |
| Sendagaya Shibu, Darkness Shibu, Sakurada Fumiriya | VRoid samples, pixiv Inc. — [madjin/vrm-samples](https://github.com/madjin/vrm-samples) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Yeti Dude, Buffedwolf, Megan The Fox, Two-Tails, Kiba | 100Avatars Round 3, Polygonal Mind — [toxsam/open-source-avatars](https://github.com/toxsam/open-source-avatars) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

## Models downloaded on request / Модели, скачиваемые по кнопке

| Model / Модель | Source / Источник | License / Лицензия |
|---|---|---|
| Whisper (tiny, base, small, large-v3-turbo) — OpenAI, converted to ggml by the whisper.cpp project | huggingface.co/ggerganov/whisper.cpp | MIT |
| Vosk small models ru-0.22, en-us-0.15 — Alpha Cephei Inc. | alphacephei.com/vosk/models | Apache-2.0 |
| Opus-MT ru-en, en-ru — Language Technology Research Group at the University of Helsinki (Helsinki-NLP); ONNX conversion by Xenova | huggingface.co/Xenova/opus-mt-ru-en, opus-mt-en-ru | CC BY 4.0 |
| MediaPipe Tasks Vision 1.4.0 and Face Landmarker — Google (face tracking, Talking avatar module / слежение за лицом, модуль «Говорящий персонаж») | npm @mediapipe/tasks-vision (cdn.jsdelivr.net), storage.googleapis.com/mediapipe-models | Apache-2.0 |

## Fonts (loaded from Google Fonts) / Шрифты (загружаются с Google Fonts)

Orbitron, Exo 2, Cinzel, Cormorant SC, Cormorant Garamond — SIL Open Font License 1.1.

## Online services (optional, your own account) / Онлайн-сервисы (по желанию, ваш аккаунт)

Twitch, YouTube Data API, Groq, Spotify (window title only, no API). Their terms of service apply / действуют их правила.

The full license texts are available at the sources above / полные тексты лицензий — по ссылкам источников.
