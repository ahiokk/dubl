# Dubl

[Read in Russian](README_RU.md)

Dubl transcribes calls as you speak and helps you rehearse job interviews on Windows. The desktop app, sample questions and speech feedback are in Russian. The control names below are English translations.

[Download Dubl for Windows](https://github.com/ahiokk/dubl/releases/latest/download/Dubl.zip) | [Install](#installation) | [Try a five-minute interview](#your-first-practice-interview) | [Record a call](#record-a-call)

During a call, Dubl listens to your microphone and the audio playing through your headphones. It appends each turn to a Markdown file. You can give a local assistant the path while the meeting is still in progress.

For practice, pick one of eight question sets and answer out loud. Dubl times the answer, counts filler words and looks for key points. If you miss a point, it can ask a follow-up question. You can run the entire session locally with Whisper on a CPU, without an API key.

[Recording window, light theme](docs/record-light.png) | [Dark theme](docs/record-dark.png) | [Practice review](docs/trainer-review.png)

## Requirements

- 64-bit Windows 10 or 11, internet access for setup and about 1 GB of storage for a basic installation. Allow around 4 GB with NVIDIA acceleration.
- A microphone for interviews. For calls, use headphones so that the microphone picks up only your voice.
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) for the interface and the [Visual C++ x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe). Some Windows installations already include them.
- An optional NVIDIA GPU. On a CPU, Dubl defaults to the smaller model, which sometimes misses technical terms. You can also use a [speech recognition service](#remote-recognition).

The installer sets up its own copy of Python.

## Installation

1. Download [Dubl.zip](https://github.com/ahiokk/dubl/releases/latest/download/Dubl.zip) and extract the entire archive to a permanent folder such as `C:\Dubl`. Moving the folder later can break the shortcut and environment. A cloud-synced folder can also upload your transcripts and model files.
2. Run the [installation batch file](%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0.bat) in the extracted folder. The console shows four stages. Press a key when setup finishes.
3. Launch Dubl from the new desktop shortcut.

The installer downloads a pinned release of [uv](https://docs.astral.sh/uv/), checks its checksum and places it in `.uv`. It installs Python 3.12 in `.python` and about 250 MB of packages in `.venv`. Your system Python and `PATH` stay unchanged. It also tries to fetch the `small` model. If the connection drops, the app retries on first launch.

The optional NVIDIA libraries add about 2 GB. Install them later from the recording screen or settings.

### Install from source

```bash
git clone https://github.com/ahiokk/dubl
```

Change into the `dubl` folder and run the same installer. If you already have uv, you can set up the environment yourself.

```powershell
uv venv --python 3.12 --managed-python .venv
uv pip install -r requirements.txt
```

For NVIDIA acceleration, also run `uv pip install -r requirements-gpu.txt`. Start the interface with the [launcher batch file](%D0%94%D1%83%D0%B1%D0%BB%D1%8C.bat).

## Your first practice interview

1. On the [welcome screen](docs/welcome.png), choose interview practice. The microphone stays off until you choose a mode.
2. Start with the three-question trial and the standard difficulty. Select the microphone test, say a few words and finish the check.
3. Start the session. If the model is still downloading, watch the progress indicator. The record button becomes available when the model is ready.
4. Press Space or the red record button. Answer aloud and press Space again. Dubl hides the transcript while you speak.
5. Review your time, filler words and key points. Answer any follow-up, press `R` for another take or go to the next question. After the third question, review the whole session.

## Record a call

The green track represents your microphone. The blue one represents the audio sent to your headphones. Dubl groups everyone on the remote side together. Any music or video playing in the background can appear in the transcript as a remote speaker.

1. Check both device names and level meters. Dubl remembers your device choices. Before recording, it uses the inputs only to show their levels.
2. Let participants know you intend to record and get their agreement. Press Space or choose Start recording.
3. Watch the transcript appear below the tracks with timestamps and speaker labels. Copy the file path if you want to open it in another tool. The red timer brings you back to the recording screen from the archive or settings.

With `large-v3` on an RTX 5060 Ti, I measured about **1.5 seconds** between the end of an utterance and its appearance in the file.

If recognition fails, a gray entry marks the missing turn and the file records the reason. Dubl warns you when an audio device disconnects. Closing the window during a recording flushes the remaining turns before exit. At the end, Dubl adds a summary of your pace, filler words and hedging expressions, using only the microphone track.

## Speech recognition

Open Settings with the sliders icon or Ctrl + comma. Choose Speech recognition.

### Local models

The audio stays on your machine. I measured the following speeds on an RTX 5060 Ti.

| Whisper model | Throughput |
| --- | ---: |
| `large-v3` | 10 times real time |
| `large-v3-turbo` | 38 times real time |

I saw similar transcription quality on my samples. On a CPU-only laptop, a five-second utterance took around five seconds with `small` and 13 seconds with `large-v3-turbo`.

Dubl uses an appropriate model already on disk when possible. A fresh CPU installation downloads `small` (0.5 GB). After installing NVIDIA acceleration, restart the app to download `large-v3-turbo` (1.6 GB). A manual selection in the model field takes precedence, even after you enable acceleration.

[Model download and GPU settings](docs/model.png)

Models go in `models` under the app directory unless you set `HF_HOME`. If Hugging Face fails to respond within 20 seconds, Dubl tries a [GitHub release mirror](https://github.com/ahiokk/dubl/releases/tag/models-v1) for `small` and `large-v3-turbo`. It checks the download and stores it in `models\mirror`. For `medium` and `large-v3`, the app waits about 90 seconds before offering one of the mirrored alternatives.

### Remote recognition

Remote mode sends both audio tracks to the selected service. Providers that support prompts also receive glossary entries, including personal entries. Use local recognition for conversations you need to keep on your machine.

| Service | Configuration |
| --- | --- |
| Yandex SpeechKit | Supply a service account API key with the `ai.speechkit-stt.user` role. The app skips the glossary for this provider. |
| Groq | Dubl defaults to `whisper-large-v3-turbo`. You can select `whisper-large-v3`. Check how the provider bills short audio clips because Dubl sends individual turns. |
| OpenAI | Enter your API key and check that the service is available for your account and location. |
| Your own server | Use an OpenAI-compatible `/v1/audio/transcriptions` endpoint such as [speaches](https://github.com/speaches-ai/speaches). Include `/v1` in the base URL, for example `http://localhost:8000/v1`, and supply the model name. Dubl warns about plain HTTP for remote hosts. |

The app stores service keys in Windows Credential Manager. Other programs running as the same user may be able to read them. Test connection sends one second of quiet noise to check the configuration.

## Interview practice

Choose a question set, subjects and difficulty. Each recorded answer is a *take*. The [question screen](docs/trainer-question.png) shows a timer and a growing waveform. The gray band marks the target length, for example 30 to 60 seconds. Audio beyond that band appears in red. Expand the hint under the question if you need it.

Dubl transcribes while you speak. On slower hardware you may need to wait for the remaining audio. The [review](docs/trainer-review.png) shows which points it detected. A follow-up can earn credit for a missed point, and the review records that you needed a prompt.

A take passes when it fits the target time, stays within the filler-word limit and covers every key point. Try repeating a question and checking what changed.

| Example | First take | Second take |
| --- | ---: | ---: |
| Duration | 95 s | 38 s |
| Filler words | 2 | 0 |
| Key points | 0 of 4 | 4 of 4 |

| Mode | Questions | Time window | Filler allowance | Follow-ups | Attempts |
| --- | --- | --- | --- | --- | ---: |
| Warm-up | Easy | 1.6 times the target | 2.5 times the limit | No | 3 |
| Standard | Easy and medium | As configured | As configured | Yes | 3 |
| Challenge | All levels | 90% of the target | 70% of the limit | Yes | 1 |

From the [summary](docs/trainer-summary.png), repeat only the questions where your last take fell short. Dubl saves a Markdown review and a JSON file with the measurements. The app checks words and timing. To review the substance of an answer, you can copy a prompt from the summary and share it with a chat service of your choice. Review the content before sending it.

### Included question sets

The trial has three questions and the general IT interview has 12, from introductions to salary expectations and questions for the employer. Both focus on behavioral questions.

Six technical sets cover Python development, frontend development, QA, data analysis, machine learning and IT project management. Each has 15 questions for junior and mid-level roles. Warm-up draws five, Standard uses 11 and Challenge includes all 15.

### Build a set for a job opening

1. Choose the [custom question set option](docs/trainer-banks.png) and paste the job description.
2. Copy the generated prompt into a chat service of your choice.
3. Paste the complete reply back into Dubl, including the code block, and choose Validate and save.
4. Start practice with the new set. Choose Challenge to include the hardest questions.

Dubl fixes minor formatting issues and saves the result as YAML. If a reply ends halfway through a question or contains a question the parser cannot read, the app explains the error and offers a correction prompt.

### Write a set by hand

Use the Open question folder button in the trainer or the Files section of Settings. Copy the [example question set](%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B/%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80.yaml) and edit it in place under a new name. Keep the original Russian keys and use the `.yaml` extension. Your new file should appear within a few seconds. Git ignores personal sets.

The example asks how correlation differs from covariance. It includes these fields.

| Field | Example or purpose |
| --- | --- |
| ID and category | `corr_cov`, statistics |
| Difficulty | 1 for easy, 2 for medium, 3 for hard |
| Time and fillers | 30 to 60 seconds and at most two filler words |
| Hint | An optional clue below the question |
| Key point | Covariance depends on the units of measurement |
| Markers | Words or word stems that suggest the answer covered this point |
| Follow-up | What determines the magnitude of covariance? |

Use short stems to match different endings in Russian. In a multiword marker you can shorten each word. A point without markers gets automatic credit for you to review manually. A technically incorrect definition can pass the word check if it contains all the expected terms. The check is fast, runs on the CPU and gives a repeatable score between attempts.

The behavioral filter recognizes the Russian category names for behavior, motivation, personal background and soft skills. Other categories appear in the technical filter.

## Archive

The third tab lists transcripts and interview reviews, newest first. Search for a word to find the conversation it occurred in. The summary action looks for phrases indicating agreements, tasks, deadlines, questions and problems. It appends matching passages to the file so you can check them in context.

## Glossary and speech patterns

[glossary.txt](glossary.txt) helps the model spell names such as RuBERT. Put company and participant names in `glossary.local.txt` alongside it, one per line. Lines starting with `#` are comments. Restart Dubl after edits. Settings shows a warning if the app cannot read the file.

The local prompt holds about 220 tokens, typically 40 to 60 terms. Dubl puts personal entries first. The shared list takes about 170 tokens, so adding more than a dozen short names may push terms off the end. Remote prompts have a 400-character limit.

[speech_patterns.yaml](speech_patterns.yaml) defines filler words, hedging phrases and pace thresholds. Add your own entries in `speech_patterns.local.yaml` using the same structure. Dubl merges the lists at startup and warns if the local file is invalid. Git ignores both personal configuration files.

## Command line

Run this from the program folder.

```bat
.venv\Scripts\python.exe listen.py
```

| Option | Effect |
| --- | --- |
| `--list-devices` | Show device IDs |
| `--only mic` | Record just the microphone |
| `--duration 600` | Stop after ten minutes |
| `--title "Customer call"` | Include the title in the filename |
| `--api` | Use the provider configured in the app |

## Privacy and security

- Before recording begins, the level meters use audio without saving it. Local transcription needs the network for downloads and installation, then processes the conversation on your device.
- Online transcription sends both sides of the conversation to the provider. All listed services except Yandex also receive the prompt built from your glossary.
- Transcripts and practice reviews stay in their respective folders under the program directory. The desktop shortcut, Credential Manager entries and the temporary window folder can live elsewhere. The app removes the temporary folder on exit.
- The pywebview interface calls an explicit set of Python functions. It loads local scripts and disables file drops. After startup, the app restricts subprocess launches, with exceptions for GPU setup and restarting itself.
- The question loader rejects YAML aliases and limits each file to 256 KB.

For private vulnerability reports, see the [security policy](SECURITY.md) and the [Security tab](https://github.com/ahiokk/dubl/security).

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Blank window or failure to start | Read the startup error log beside the launcher. Check [WebView2 and the Visual C++ runtime](#requirements). |
| Setup stops during a download | Run the installer again. Check your connection and proxy settings if it fails again. |
| Empty transcript | A flat blue track usually means Dubl is listening to the wrong output device. |
| Quiet microphone | Test it first. Adjust gain on the green track from 1x to 8x. The change applies only inside Dubl. |
| Missing remote speech | Raise gain on the blue track, up to 12x, until the bars move clearly. Reduce it if they hit the top. You can adjust gain during a call. |
| Phantom phrases in the transcript | Whisper can invent subtitle credits or closing phrases in background noise. In [asr.py](asr.py), `HALLUCINATION_MARKERS` filters phrases that fill most of a turn. `HALLUCINATION_SIGNATURES` removes recognizable credits even in longer turns. Save edits as UTF-8. |
| Recovery screen | Let the integrity check finish. Dubl checks critical packages at startup and others in the background. It reinstalls damaged packages from PyPI, sometimes on the next launch. Repair may require a connection. |

## How it works

The capture layer uses Silero VAD to find speech even with background audio on the headphone channel. Dubl looks up devices by name because adding a virtual input can change Windows device IDs. One thread initializes PortAudio and opens the devices. Separate reader threads handle the two streams. Starting two PyAudio instances concurrently caused crashes without a traceback in my tests.

Dubl timestamps turns with the clock. Counting processed chunks would let pauses push the microphone and headphone tracks out of sync.

| Files | Role |
| --- | --- |
| [Installer](%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0.bat), [launcher](%D0%94%D1%83%D0%B1%D0%BB%D1%8C.bat), [prepare_model.py](prepare_model.py) | Environment setup, model download and desktop shortcut |
| [requirements.txt](requirements.txt), [requirements-gpu.txt](requirements-gpu.txt) | Pinned dependencies and optional GPU packages |
| [run.py](run.py), [bootstrap.py](bootstrap.py) | Startup checks, repair, model paths and CUDA libraries |
| [app.py](app.py), [web](web/) | Window, background threads, transcript writer and web interface |
| [capture.py](capture.py), [asr.py](asr.py) | WASAPI capture, 16 kHz conversion, segmentation and local or remote transcription |
| [api_keys.py](api_keys.py) | Windows Credential Manager integration |
| [interview.py](interview.py), [speech_metrics.py](speech_metrics.py) | Question sets, follow-ups, difficulty, pace and pauses |
| [archive.py](archive.py), [listen.py](listen.py) | Search, summaries and the command-line interface |
| [DESIGN.md](DESIGN.md), [check_contrast.py](check_contrast.py) | Interface guidelines and color contrast checks |

## Related work

[Meetily](https://github.com/Zackriya-Solutions/meetily) focuses on meeting notes. [Hearsay](https://github.com/parkscloud/Hearsay) uses microphone and system audio with echo suppression. [WhisperLive](https://github.com/collabora/WhisperLive) provides streaming transcription. Dubl combines a live Markdown transcript with interview practice and follow-up questions.

## Licenses

The code and question sets use the [MIT license](LICENSE). The icon and illustrations in `web/img` were made with Qwen-Image-2.1 and have separate noncommercial terms in [web/img/LICENSE.txt](web/img/LICENSE.txt). Golos Text uses the [SIL Open Font License](web/fonts/OFL-Golos.txt). The mirrored Whisper models retain their MIT license.
