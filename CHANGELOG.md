# Changelog

What changed in ModelInspect, for the people who use it. The VS Code extension has its own list on its
Marketplace page.

## 0.3.1 (Preview)

This release corrects scoring. If you tested models with 0.3.0, run `mi rescore` for SQL. For short keys, Python
functions, tool calls, mathematics and written rules, ask the questions again: those checks come with new questions.

### Corrected: two audits in 0.3.0 had not passed

An audit compares a scoring method with reviewers' labels. Up to 0.3.0 it left out answers that the reviewers had called partly
right. Counted, two audits that 0.3.0 lists as passed fall short: **tool calls** (106 of 120) and **mathematics**
(118 of 120). They are withdrawn, and audits you saved yourself are counted again when they are read. Five of the 17
methods have passed an audit now: multiple choice, numbers, exact text, forecasts and extracting facts. The reviewers were
AI models; no person checked their labels.

### Fixed: wrong answers that were marked correct

- **A short key** (a time, a date, a code, a colour, a version): if the answer names several, the last one counts, apart from
  those the question gives. A right value on the way to a wrong answer no longer does.
- **SQL:** a query must also give the right rows on five other databases, made to show nearly right queries.
- **Python functions:** the hidden cases now include the example in the question, and more edges.
- **Tool calls:** arguments that the question said to leave out are no longer ignored.
- **Mathematics:** where the question asks for an exact value in terms of pi, a decimal is not it.
- **Written rules:** a rule that could be read in two ways now asks for the date in the first line.

### Fixed: the window and the commands

- **Report** opened no model whose id holds a colon, such as one read from the Hugging Face cache without a connection.
- **A second evaluation on one day** with other questions or settings failed, or ignored the new settings. It is now a run of
  its own. The same command again goes on with the run that is there, and says so when nothing is left to ask.
- **A failed job** gives its reason in the status bar, not only in the Jobs tab, and "loading…" goes away.
- **Weights that could not be checked** are shown as "not verified" with the reason, not as 0 B.
- **Token probabilities** that include a model's own repetition penalty say so.

### Installing

- **The Mac app is here,** for Apple silicon, signed and notarized by Apple.
- **Python packages:** they now need Python 3.12 exactly.
- **New address:** https://github.com/dw425/modelinspect-downloads.

### Known limits

- **Numbers:** where an answer names another number after the right one ("It is 42, not 41"), the other one is read. The
  right answer is then marked wrong.
- **Two accuracies:** `mi evaluate` counts only fully right answers; the profile and the Report tab also count the right part of a
  partly right one.
- **Qualify** refuses every model by default, because it needs a passed audit of all 17 scoring methods. It lists what is
  missing. You can make the missing audits yourself with `mi audit`.

## 0.3.0 (Preview)

Versions 0.1.4 to 0.2.0 were built but not published. If you come from 0.1.3 or older, read "Coming from
0.1" as well.

### New: look inside a model

The **Inside** tab, in the app and in VS Code, runs these tools. Each is also a command.

- **Neural signature** (`mi neural-signature`): save a model's exact internal state on fixed prompts, and
  compare it with another. The comparison says what changed: which layers were edited, the chat template, or
  the software that ran it.
- **Attribution** (`mi insight attribute`): which layers, heads and neurons an answer came from, over many
  pairs of prompts.
- **Interventions** (`mi intervene`): write to a layer at a position you choose, and see whether the answer
  follows. The report also says what was not tested.
- **Layer map** (`mi neural-map`): it now takes your own yes-or-no questions, and compares each result with
  what the type of question or the prompt alone would give.
- **Learned features** (`mi decoder`): it trains several times, keeps only the features that every training
  found, and shows the prompts on which each is active.
- **Directions** (`mi insight direction`): find the direction that separates two sets of prompts.
- **Bigger models.** Neural signatures, attribution and interventions can read a model from disk one layer at a time, so
  it need not fit in memory. On a Mac with 24 GB, a signature of Qwen2.5-7B took 105 seconds and at most 7 GB.

### New: measuring

- **A question set of at least 4,000 questions for every scoring method.** The older sets are unchanged.
- **`mi rescore`** scores stored answers again with the present rules, without running the model. Old scores are kept.
- **`mi digest`** and the model fingerprint now cover the settings, tokenizer and chat template as well as the weights.
- **An audit of a scoring method can be labelled by two AI reviewers,** with a third for their differences. It is
  then shown as made by AI reviewers. No person checked it.
- **The gateway** records tool calls, and can send known test questions among ordinary traffic if you switch
  that on.

### Changed: scoring

Scores of different versions are never mixed into one figure. Use `mi rescore` to bring old answers up to date.
Audits made before this version have to be made again.

- Many more ways of writing a number are read correctly: `−5`, `.5`, `3/4` after "Answer:", `$231`, `3 × 10^8`, `17{,}000`.
- Mathematical expressions are compared as expressions: `x^3+5` no longer passes for `x^2+5`. Where the comparison is
  not certain, the answer is left unscored.
- `10x` and `minus 4` are left unscored where a plain number is expected.
- Code that runs out of time, or ends its own process, is a wrong answer. Before, it was an error and did not count.
- Questions that are scored by a grader are now scored by `mi evaluate`. Before, they were asked and left unscored.
- "Better than guessing" now needs a stricter test, with one vote for each question.

### Changed: safety

- **Code written by a model runs in the system's sandbox on a Mac,** and on Linux where the system allows it. Where no
  sandbox works, always so on Windows, questions scored by running such code are left out unless you allow it:
  `--run-code`, `MI_RUN_CODE=1`, or the question the app asks. `mi gateway serve --canary-run-code` is now
  `--run-code`; the old name still works.
- The key that signs records is no longer given to jobs that run a model's code.
- Connections need TLS 1.2 or later.

### Changed: monitoring

- The test for a change in a running model keeps its stated rate of false alarms over a whole session, and its
  counts survive a restart. This holds when the test answers are independent of each other. A short bad spell can
  still raise an alarm for a model that has not changed; the alarm says so.
- When a record expires, a restriction that was in force stays in force.

### Coming from 0.1

- Models run on ModelInspect's own engine. PyTorch is no longer needed, and "Download and Set Up" fetches about
  200 MB (it was 1 to 3 GB).
- A Mac app, for Apple silicon, follows once it is signed by Apple.
- Models read from Hugging Face must be in the `safetensors` format.

### Known limits

- **Models.** Looking inside works on models of these families, in the `safetensors` format: Qwen2 and Qwen2.5, Llama, Mistral,
  Gemma and Gemma 2, and Phi-3. Others, Qwen3 and Gemma 3 among them, are refused with a message. Through Ollama you can
  still ask and test any model, but not look inside it.
- **Linux is a preview,** for x86-64 processors with AVX2 and for arm64, with glibc 2.28 or later. Models run on the
  processor only. The last digit of a few results can differ from a Mac's, because each system has its own maths library.
- **Speed on Windows and on Macs with an Intel processor.** There are no fast libraries for them in this release, so
  running a model on ModelInspect's own engine is very slow there. Ollama and API models are not affected.
- **Windows: experimental, from the command line, very slow without native libraries, no sandbox for model-written
  code.** The VS Code extension does not set ModelInspect up there.
- **The sandbox for model-written code on Linux** is new and has run on few systems. `mi doctor` says whether it holds.
- **How answers are generated.** ModelInspect's own engine uses the generation settings that come with a model,
  such as a repetition penalty, even at temperature 0. Each answer records the settings used.
- **Reading numbers.** Some forms are still misread: `Answer: 5 : 3` counts as 5, and `7/2` without
  "Answer:" before it is not accepted for 3.5.
- **The accuracy `mi evaluate` prints** is one figure over all scoring methods. Partly right answers count as not right.
- **`mi signature-check`:** its test of the mix of answers raises false alarms when the window is nearly as large as the baseline.
- **The neural signature in the Report tab:** a test prompt that is missing from the new reading is reported, but
  does not count as a change.
- **Records** are signed with one secret key, so whoever can check a record can also forge one.
- **ModelInspect describes the behaviour it measured.** It does not show that a model is safe, or how it behaves on
  questions it was not asked.
