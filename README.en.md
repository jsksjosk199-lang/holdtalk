# HoldTalk — local push-to-talk voice typing for Windows

[简体中文](README.md) · [Privacy, third-party notices and licenses](NOTICE.md) · [Agent setup](AGENT.md)

Hold the middle mouse button, speak, and release. HoldTalk transcribes your speech and inserts the resulting text at the active cursor in Windows. A normal short middle-click still performs its usual action.

![Schematic of HoldTalk's hold, speak, release workflow](docs/holdtalk-workflow.svg)

## Why try it?

- **Local-first:** after setup, default speech recognition and filler-word cleanup run on your CPU without a paid API. Internet access is needed for installing dependencies and downloading the model.
- **Chinese-focused:** custom hotwords, exact alias replacement, and phonetic matching help with names and tool-specific vocabulary.
- **Convenient:** hold to dictate, release to insert; no need to switch to a separate transcription window.
- **Optional text polishing:** local rules are the default; a remote OpenAI-compatible LLM is optional and disabled by default.

The Chinese [README](README.md#自测数据本机实测供参考) contains the maintainer's existing single-machine measurements and a synthetic TTS example. Results vary by CPU, microphone, workload and accent; these are not a general benchmark.

## Try from source

Requirements: Windows 10/11, Python 3.10+ on PATH, Git, a microphone, and approximately 400 MB for dependencies and the model. This repository does not currently publish a standalone installer or signed executable.

In a Windows terminal:

```bat
git clone https://github.com/jsksjosk199-lang/holdtalk.git
cd holdtalk
python bootstrap.py --no-autostart
```

The bootstrap installs missing dependencies, fetches the model, checks the microphone and starts the service. The flag avoids registering startup on your first trial. Hold the middle mouse button and speak; release to insert the text. Use `test.bat` for a short microphone test, and `start.bat` to start the service later. See the [Chinese setup guide](README.md#快速开始) and [AGENT.md](AGENT.md) for troubleshooting.

## Privacy and limitations

- Local recognition and remote LLM polishing are different modes: if you enable a remote polishing service, your recognized text is sent to that service.
- Runtime logs can contain transcribed text. Keep logs, recordings, personal hotwords and configuration private; never attach them unredacted to a public issue.
- This is a Windows source-code application, not a macOS/Linux application or an official Windows feature.

## Credits and license

HoldTalk's original application code is MIT-licensed. Recognition is powered by **SenseVoiceSmall from FunAudioLLM** ([upstream](https://github.com/FunAudioLLM/SenseVoice)); the ONNX runtime is [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). HoldTalk integrates these projects; it does not claim to have created the speech model. Model weights have their own FunASR Model Open Source License Agreement v1.1. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE).

If the tool solves a real problem for you, starring the repository is a helpful way to bookmark it. Feedback and reproducible, privacy-safe bug reports are welcome in [Issues](https://github.com/jsksjosk199-lang/holdtalk/issues).
