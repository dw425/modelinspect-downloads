# First steps with ModelInspect

You need ModelInspect installed; [the front page](README.md) says how. No model comes with it. The one used here
is about 1 GB, and is downloaded from Hugging Face the first time.

## In the window

1. Choose **Add a model**. Keep the runtime `pytorch`: that is ModelInspect's own engine, and you do not need
   PyTorch. Type `Qwen/Qwen2.5-0.5B-Instruct` and choose **Add**.
2. Pick the model on the left and choose **Load**.
3. Type a prompt, for example *What is the capital of France?*, and choose **Run**. The darker a word's
   background, the less certain the model was. Click a word to see what else it considered.
4. Open **Inside** for the tools that look at the layers.

The window talks to a model as a chat, so choose one trained for that, usually named *Instruct* or *Chat*. A base
model, such as `Qwen/Qwen2.5-0.5B`, can answer with nonsense there.

[The window, tab by tab](WINDOW.md)

## In the terminal

The Mac app contains the `mi` command. This makes it available in the terminal you have open:

```bash
alias mi="/Applications/ModelInspect.app/Contents/MacOS/modelinspect-cli"
```

If you installed [the Python packages](README.md#install-the-python-packages), it is `modelinspect-env/bin/mi`. Check that everything is in place:

```bash
mi doctor
```

**Which parts produced the answer?**

```bash
mi insight attribute Qwen/Qwen2.5-0.5B --prompt "The capital of France is"
```

It names the parts that did most to put " Paris" next. A model is a stack of *blocks*, counted from 0. In each,
*attention* (`attn`) brings in information from the earlier words, and the *MLP* (`mlp`) works on it. A *logit* is
the score the model gives a word before it chooses.

**Does the answer depend on it?** Put what the model held for "Italy" in place of "France", and watch the answer:

```bash
mi intervene Qwen/Qwen2.5-0.5B --prompt "The capital of France is" \
   --donor "The capital of Italy is" --position France --no-template \
   --layers 4,8,12,16,20,24 --max-new-tokens 8
```

At some layers the answer becomes Rome. By the last layer the change does nothing: the model has already used
that word.

**How does it answer a set of questions?**

```bash
mi intake Qwen/Qwen2.5-0.5B-Instruct --runtime pytorch
mi evaluate Qwen/Qwen2.5-0.5B-Instruct --per-category 2 --max-new-tokens 512
mi behavior Qwen/Qwen2.5-0.5B-Instruct
```

This asks eight questions and stops each answer at 512 tokens (pieces of words). Without the two limits it asks 20, and a
small model that repeats itself can spend many minutes on one of them.

[Every command, exit codes and settings](COMMANDS.md)

## Which models

Looking inside works on models of these families, in the `safetensors` format: Qwen2 and Qwen2.5, Llama, Mistral,
Gemma and Gemma 2, and Phi-3. Others, Qwen3 and Gemma 3 among them, are refused with a message. Through Ollama you can
still ask and test any model, but not look inside it.

## On Windows

Windows is experimental, from the command line, very slow without native libraries, and has no sandbox for
model-written code. There is no app, and the VS Code extension does not set ModelInspect up there.

1. Install Python 3.12. Download the three `cp312-none-any.whl` files of the release into one folder.
2. In PowerShell, in that folder:

   ```
   py -3.12 -m venv modelinspect-env
   modelinspect-env\Scripts\python -m pip install --no-index --find-links . modelinspect==0.3.1
   modelinspect-env\Scripts\mi doctor
   ```

3. The commands above work as `modelinspect-env\Scripts\mi`. Write a command on one line. On our test computer,
   one attribution of a model of 135 million parameters took over nine minutes. Models in Ollama or behind an API
   run at their usual speed.

Questions that are scored by running code the model wrote are left out, because nothing keeps that code from your
files or the network. `--run-code` (or `MI_RUN_CODE=1`) runs it all the same, with your own rights. The same holds on
Linux where the sandbox does not work; `mi doctor` says so.

To use the VS Code extension, name `modelinspect-env\Scripts\python.exe` in its setting `modelinspect.pythonPath`.

## Words used

| Word | Meaning |
|---|---|
| battery | a set of questions, made fresh for each evaluation |
| build | one exact copy of a model: its files' digest, and what it runs on |
| access level | what could be read from it: A, answers; B, word probabilities too; C, internal states too |
| noise floor | how often the model changes its own answers between identical runs (`mi repeat`) |
| abstain | the scorer could not judge the answer; it is left out of the accuracy |

## How far to trust it

- A finding is about the prompts it was made on. It locates the parts that matter; it does not explain them.
- Looking inside needs the model's weights on your computer. A model behind an API, or in Ollama, can be prompted
  and tested, but not looked into.
