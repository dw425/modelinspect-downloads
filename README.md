# ModelInspect

ModelInspect shows what happens inside an AI model and explains it. It loads a model on your own computer,
runs prompts and question sets through it, scores the answers, and records what the model did. It observes and
records; it does not change how a model behaves unless you ask for such an experiment.

By Stanchion AI. **This is a Preview.** This repository holds the downloads only, not the source code.

- [First steps](GUIDE.md), [the window](WINDOW.md) and [every command](COMMANDS.md)
- [What is new](CHANGELOG.md)
- [Security: what it protects against, and how to report a problem](SECURITY.md)
- [Privacy](PRIVACY.md)
- [Licence](LICENSE)

## Which systems

| | Mac, Apple silicon, macOS 13 or later | Linux | Windows, Mac with an Intel processor |
|---|---|---|---|
| Mac app | yes | no | no |
| VS Code extension (VS Code 1.90 or later) | yes | preview | no: it installs, but does not set ModelInspect up |
| Python packages (Python 3.12) | yes | preview | Windows: experimental; Intel Mac: untested |

**Linux: a preview, for processors of type x86-64 (with AVX2, common since 2013) and arm64,** on a system with glibc 2.28 or
later, such as Ubuntu 20.04 or Debian 10. We ran it on Ubuntu 24.04 and Debian. Models run on the processor only.

On Windows, and on a Mac with an Intel processor, this release has none of the fast libraries. Running a model on
ModelInspect's own engine is **very slow** there. Models in Ollama or behind an API are not affected.

**Windows: experimental, from the command line, very slow without native libraries, no sandbox for model-written
code.** See "On Windows" in the [first steps](GUIDE.md).

No model comes with ModelInspect. You download models yourself, under their own licences.

## Install the Mac app

1. Download [ModelInspect-0.3.1-macos-arm64.dmg](https://github.com/dw425/modelinspect-downloads/releases/download/v0.3.1/ModelInspect-0.3.1-macos-arm64.dmg) (about 36 MB).
2. Open it and drag ModelInspect to Applications.
3. Open ModelInspect. Its window uses Chrome, Edge, Brave or Chromium if you have one of them, and
   otherwise opens in your default browser.

The app is signed and notarized by Apple. macOS names its developer as Daniel Warren. If macOS says that it cannot
check the app, do not open it: check the file as described below, and tell us.

## Install the VS Code extension

1. In VS Code, open Extensions, search for **ModelInspect** by Stanchion AI, and choose Install. Or run
   `code --install-extension StanchionAI.modelinspect`.
2. Open the ModelInspect view, choose **Start ModelInspect**, then **Download and Set Up**. It fetches about 200 MB
   and checks each ModelInspect and uv file against a sha256 built into the extension.

## Install the Python packages

You need three files from the
[0.3.1 release](https://github.com/dw425/modelinspect-downloads/releases/tag/v0.3.1), in one folder:

- `modelinspect-0.3.1-cp312-none-SYSTEM.whl`
- `modelinspect_core-0.3.1-cp312-none-SYSTEM.whl`
- `modelinspect_runtime-0.3.1-cp312-none-any.whl`

| Your computer | `SYSTEM` in the first two names |
|---|---|
| Mac with Apple silicon | `macosx_13_0_arm64` |
| Linux, x86-64 (`uname -m` says `x86_64`) | `manylinux_2_28_x86_64` |
| Linux, arm64 (`uname -m` says `aarch64`) | `manylinux_2_28_aarch64` |
| Any other | `any` |

Then, in that folder (they need Python 3.12 exactly; Apple's own `python3` is 3.9):

```
python3.12 -m venv modelinspect-env
modelinspect-env/bin/python -m pip install --no-index --find-links . modelinspect==0.3.1
modelinspect-env/bin/mi --version
```

On Windows the programs are in `modelinspect-env\Scripts`.

**Keep `--no-index`.** ModelInspect is not on the Python package index (PyPI). A package of that name there
would not be ours, and without `--no-index` pip could fetch it. The three files need nothing else.

## Check a download

Download `SHA256SUMS` from the release into the same folder. Then:

- Mac: `shasum -a 256 --ignore-missing -c SHA256SUMS`
- Linux: `sha256sum --ignore-missing -c SHA256SUMS`
- Windows (PowerShell): `Get-FileHash FILE`, and compare it with the list yourself

Each file you have must say `OK`. These are the sums for 0.3.1:

```
90cefb85f303254cbd990e9b88337857b5ca4c6d508f5162ad8611f44958acd4  modelinspect-0.3.1-cp312-none-any.whl
2aa282b9adb71f743587911247630d012299cdc9d1d0d1e99c99e551ac036c80  modelinspect-0.3.1-cp312-none-macosx_13_0_arm64.whl
7563bd85502e676d6b793b7a6340d5d973f82520f1b530a5e97395296d96fd54  modelinspect-0.3.1-cp312-none-manylinux_2_28_aarch64.whl
8734598110c4b3d7c76a29416917ff9fb5ce2764fdbbd1b3341ff86578672eda  modelinspect-0.3.1-cp312-none-manylinux_2_28_x86_64.whl
53b53baac6bf3a135701a6ac685e16c95e995128823f4a01e289b7a7e4e0d6d3  modelinspect_core-0.3.1-cp312-none-any.whl
df9d90e44f2ea45730ff1a2974b49fae892411ffa32a551ab1942592cfd06fa6  modelinspect_core-0.3.1-cp312-none-macosx_13_0_arm64.whl
d628aac326eaae04f303815e3944b2763b9192b091a44c36d78964840bd7a717  modelinspect_core-0.3.1-cp312-none-manylinux_2_28_aarch64.whl
e0c8165d7076b305de4af5051a7c2b4fb08832eac37c2bd9625138924e61cf2e  modelinspect_core-0.3.1-cp312-none-manylinux_2_28_x86_64.whl
8b2c019451bd56357a5c9c16d126e761efe3204a8090103a2bc80ab7b7a3915c  modelinspect_runtime-0.3.1-cp312-none-any.whl
fe7bcb66eb032ea883f173904cb12193140b4e95f6738e751872485916ce5adb  ModelInspect-0.3.1-macos-arm64.dmg
```

## Limits

- ModelInspect describes the behaviour it measured. It does not show that a model is safe, or how it behaves on
  questions it was not asked.
- Whether a compressed ("quantized") copy of a model can be told apart from the original by its behaviour is untested.
- Question sets that make a model write code run that code. On a Mac it runs in the system's sandbox. **On Windows
  there is no sandbox.** Where none works, those questions are left out unless you allow the code to run
  (`--run-code`). See [Security](SECURITY.md).
- Models must be in the `safetensors` format, or run in Ollama or behind an API.
- Whoever can check a signed record can also forge one, so a record proves nothing to an outsider.

The [changelog](CHANGELOG.md) lists the others.

## Remove it

Move the app to the Trash, uninstall the extension in VS Code, or delete the `modelinspect-env` folder. This
leaves your results, the models you downloaded (in `~/.cache/modelinspect`, about 1 GB for a small one) and your
keys; [Privacy](PRIVACY.md) says where each is and how to remove it.

## Licence

Proprietary software, free to download, install and use. The terms are in [LICENSE](LICENSE). Copyright © 2026
Stanchion AI. All rights reserved. The notices for third-party material are in `THIRD_PARTY_NOTICES.txt`, on the disk
image, in the app, and in the packages that contain such material.

## Contact

- A security problem: contact@stanchionai.com ([what to send](SECURITY.md))
- Privacy: contact@stanchionai.com
- Anything else: <https://research.stanchionai.com>, or the Q&A tab of the extension's Marketplace page
