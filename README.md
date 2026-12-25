# Voice files for Arcanum: Epic Voice Spells

The Vintage Story mod **Arcanum: Epic Voice Spells** lets players cast spells by reading them aloud. Speech is recognised on the player's own computer. The mod downloads the files from this repository once, after the player has agreed to the voice files, and checks them by SHA-256. No sound ever leaves the computer for recognition.

You do not need to download anything by hand.

| File in the [release](../../releases/tag/speech-1) | What it is | Download | On disk |
|---|---|---:|---:|
| `engine-win-x64.zip` | Vosk 0.3.45 for Windows | 14 MB | 54 MB |
| `engine-linux-x64.zip` | Vosk 0.3.45 for Linux | 7 MB | 26 MB |
| `model-en.zip` | English, `vosk-model-small-en-us-0.15` | 41 MB | 71 MB |
| `model-ru.zip` | Russian, `vosk-model-small-ru-0.22` | 46 MB | 91 MB |
| `model-uk.zip` | Ukrainian, `vosk-model-small-uk-v3-small` | 144 MB | 436 MB |

A more exact listener for version 0.27.0 and later, [release speech-2](../../releases/tag/speech-2):

| File | What it is | Download | On disk |
|---|---|---:|---:|
| `sharp-win-x64.zip` | sherpa-onnx 2.0.4 for Windows | 9 MB | 24 MB |
| `sharp-linux-x64.zip` | sherpa-onnx 2.0.4 for Linux | 12 MB | 35 MB |
| `sharp-many.zip` | NVIDIA NeMo FastConformer, 10 languages, int8 | 101 MB | 138 MB |
| `sharp-ru-en.zip` | GigaAM v4, Russian and English, int8, for stronger computers | 161 MB | 247 MB |

Files of a published release never change: released versions of the mod expect exactly these hashes. New files get a new release.

Vosk and the models are the work of their authors and use the Apache License 2.0, see [NOTICE](NOTICE) and [LICENSE](LICENSE). The files of speech-2 carry their own licences (Apache 2.0, MIT, CC BY 4.0), listed in NOTICE.txt inside every archive.
