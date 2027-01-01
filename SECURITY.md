# Security

This page says how to report a security problem in ModelInspect, which versions get fixes, and what the
product protects against and what it does not.

## Reporting a problem

Write to **contact@stanchionai.com**. Please do not describe the problem in public before it is fixed.

Say which version you have (the About page, or `mi --version`), which system, what you did and what
happened. Leave out private prompts, answers, API keys and signing keys.

## Which versions get fixes

| Version | Fixes |
|---|---|
| The newest release (0.3.x) | yes, as a new release |
| Anything older | no: please update |

ModelInspect does not look for updates by itself. The VS Code extension is updated by VS Code, if you let it.
New versions of the app and the Python packages are on the
[releases page](https://github.com/dw425/modelinspect-downloads/releases).

## What it protects against

- **Other programs and web pages reaching the app.** The app's local server listens only on this computer. It
  asks for a secret made new at every start, and it refuses requests that come from another web page.
- **A model file that carries a program.** Weights are read from `safetensors` files only. Weights in Python's
  pickle format, which can run code when opened, are refused. Code that comes with a model is never run. A
  model's chat template runs in a restricted interpreter of our own.
- **Code that a model writes,** when a question set runs it to score it. **On a Mac** it runs in the system's
  sandbox: no network, writing only to its own temporary folder, no reading of your home folder (except where
  Python itself is installed in it). If the sandbox does not hold, the code is not run. See below for Linux and Windows.
- **A changed download.** "Download and Set Up" in VS Code checks every ModelInspect and uv file against a
  sha256 built into the extension. A model fetched from Hugging Face is checked against the site's own list of
  its files.
- **Keys left lying around.** API keys are kept in the system's keychain, and the app refuses to store one where
  there is no keychain. The key that signs records is made on your computer. It is kept in the keychain too, or,
  where there is none, in a file that only you can read.

## What it does not protect against

- **Code that a model writes, where no sandbox works.** That is every Windows computer, and Linux where the
  system refuses the sandbox or part of it. ModelInspect tries what holds first. If not everything does, it leaves
  out the questions that are scored by running code, and says so. With `--run-code`, `MI_RUN_CODE=1` or "Run the
  code" in the app you allow it all the same: the code then runs with your own rights, and can read and change your
  files and use the network. Do not allow it on a computer that matters. Each score says "isolated", "partly
  isolated" or "not isolated". The Linux sandbox is new and has run on few systems.
- **Windows** as a whole: experimental, from the command line, very slow without native libraries, no sandbox for
  model-written code. ModelInspect sets no permissions of its own on its data folder there, except on the file with
  the signing key: the folder is as private as your user folder.
- **Code that uses up your computer.** Such code is stopped at a time limit. On a Mac its memory is not limited,
  and on no system is the number of programs it starts.
- **Other programs that run as you.** They can read ModelInspect's data, and ask the keychain for its keys.
- **Someone who can read your disk.** The results, prompts and answers are not encrypted by ModelInspect.
- **A forged record.** One secret key both signs a record and checks it. So whoever can check a record can also
  make one, and a record proves nothing to somebody outside. Entries cut from the end of an exported audit
  chain are not noticed.
- **A faulty or hostile model.** ModelInspect observes and records. It does not make a model safe, and a good
  result does not show that a model is safe. Whether a compressed ("quantized") copy can be told apart from the original by
  its behaviour is untested.
- **A model file made to attack the program that reads it.** The readers are our own and are tested with
  damaged files, but such tests do not find everything. Use models from sources you trust.
- **An open network.** `mi serve`, `mi gateway` and `mi worker` listen only on this computer unless you tell
  them otherwise. They do not encrypt what they send: put them behind something that does. A gateway opened to a
  network without `--client-key-env` takes calls from anyone who reaches it. (It does not start that way if it
  holds the key of your provider.)

What is kept on your computer, and what is sent where, is in the privacy policy.
