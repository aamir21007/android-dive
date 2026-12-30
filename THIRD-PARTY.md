# Made with

The dolls, their voices, their lines and the meadow were made for this app. These parts were not:

| Part | Made by | Licence |
|---|---|---|
| [Onest](https://github.com/googlefonts/onest), typeface | © 2021 The Onest Project Authors | [SIL Open Font License 1.1](licenses/Onest-OFL.txt) |
| [Jersey 10](https://github.com/scfried/soft-type-jersey), typeface | © 2023 The Soft Type Project Authors | [SIL Open Font License 1.1](licenses/Jersey-10-OFL.txt) |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), speech library, the model that listens for names, and the word list | The sherpa-onnx authors | Apache License 2.0 |
| The English model that writes down what you say, from [icefall](https://github.com/k2-fsa/icefall), trained on GigaSpeech | The icefall authors | Apache License 2.0 |
| [KittenTTS](https://github.com/KittenML/KittenTTS), the voice that asks questions | KittenML | Apache License 2.0 |
| [Silero VAD](https://github.com/snakers4/silero-vad), notices when somebody speaks | © 2020-present Silero Team | MIT License |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | © Microsoft Corporation | MIT License |
| [Kotlin](https://github.com/JetBrains/kotlin), [Jetpack Compose and AndroidX](https://github.com/androidx/androidx) | JetBrains, Google and contributors | Apache License 2.0 |

Only the two typefaces are in this repository. Everything else is fetched when the app is built; [`doll-app/tools/parts.py`](doll-app/tools/parts.py) lists the speech files with their sources and fingerprints.

Answers come from Open-Meteo (CC BY 4.0), Wikipedia, Wiktionary and Wikidata (their texts under CC BY-SA 4.0), ExchangeRate-API, Google News, the BBC and MyMemory. They belong to those services, and the app says where each one comes from.
