# The `mi` command

`mi --help` lists the commands. `mi COMMAND --help` explains one, with all its options. New here? Start with
[first steps](GUIDE.md).

## Look inside a model

These read or change what happens in the model's layers. They need its files on your computer.

| Command | What it does |
|---|---|
| `mi insight` | which parts produced an answer (`mi insight attribute`), and other views of the layers |
| `mi intervene` | change one layer and see whether the answer changes |
| `mi neural-signature` | save a model's exact internal state, and see what changed between two |
| `mi neural-map` | at which layer the model settles on an answer |
| `mi probe` | what a layer holds, tested with a simple classifier |
| `mi decoder` | learn which patterns recur in the internal states |
| `mi capture-prefill` | store the internal state from before an answer is written |

`mi neural-map`, `mi probe` and `mi decoder` read stored internal states. To store them, add `--capture`:
`mi evaluate MODEL --capture`.

## Test a model

| Command | What it does |
|---|---|
| `mi intake` | add a model: the first step for everything below |
| `mi evaluate` | ask it a fresh set of questions, and score the answers |
| `mi behavior` | what it did: cut-off answers, repetition, tool use |
| `mi repeat` | how much its answers vary between identical runs |
| `mi profile` | the full report, with each check it passed or failed |
| `mi trace` | follow the steps of its written reasoning |
| `mi compare`, `mi equivalence` | do two models, or two ways of running one, answer alike? |
| `mi signature`, `mi signature-check`, `mi discriminate` | describe its behavior, and test how well that tells it from others |
| `mi models`, `mi targets`, `mi actions`, `mi policy` | can its mistakes be predicted, and what would acting on that cost? |
| `mi single-token` | ask one-word questions many times, a quick check for a change |

## Models and stored results

| Command | What it does |
|---|---|
| `mi list` | the models you added |
| `mi digest` | the digest of a model's files, and what it covers |
| `mi preflight` | will this model load? Asked before you download it |
| `mi rescore` | score stored answers again with the present scorers |
| `mi freeze`, `mi verify-tag` | fix a set of results under a name, and check later that it is unchanged |
| `mi data` | query the results with SQL, or export them as Parquet |
| `mi interop` | import question sets, and export results in other tools' formats |

## Scoring

| Command | What it does |
|---|---|
| `mi keys` | how much of the question set can be scored by fixed rules |
| `mi perturb` | small changes to one problem, and the right answer to each |
| `mi audit` | compare the scorers with a reviewer's labels |
| `mi plan-pool` | is a question set large enough for the check you want? |

## Records and watching a running model

| Command | What it does |
|---|---|
| `mi conditions`, `mi accept` | what a model must meet for a purpose, and whether it does |
| `mi qualify` | write a signed record of what was measured |
| `mi attest` | sign and check files that go with a record |
| `mi purple` | watch a running model and report when its behavior changes |
| `mi gateway` | pass requests on to a model, and observe the answers |
| `mi telemetry` | send findings to OpenTelemetry or Prometheus |

A record is signed with a key that you hold, and whoever can check it could also have made it. It shows you that a
file has not changed. It proves nothing to an outsider.

## Setup and servers

| Command | What it does |
|---|---|
| `mi doctor` | is everything in place? |
| `mi integrations` | which optional parts are installed |
| `mi install-numpy` | download numpy, for questions that make a model write code that uses it |
| `mi engine` | serve a model with ModelInspect's own engine |
| `mi serve` | offer the results as JSON, read-only, at `http://127.0.0.1:8787` |
| `mi store` | keep the results in Postgres |
| `mi worker` | do part of the work on another computer |

Unless you say otherwise, these servers answer only your own computer. `mi serve --allow-network` opens it to a private network: each request
then needs a token of at least 32 characters, which you set in `MI_API_TOKEN`. It has no encryption of its own.

## Exit codes

| Code | Meaning |
|---:|---|
| 0 | it ran, and the answer is yes, or there was no question |
| 1 | it ran, and **the answer is no**: not qualified, not the same, too little evidence |
| 2 | something in the command is wrong: an unknown option, a file that is not there, a model that was not added |
| 3 | something it needs is missing or does not answer: a key, Ollama, a server, the files of a model |
| 4 | a digest or signature did not match: a file may have been changed |
| 5 | a file or message could not be read as what it should be |
| 6 | a failure inside ModelInspect |
| 130 | stopped with Ctrl-C |

Errors go to stderr, results to stdout. With `--json`, where a command has it, an error is one JSON object.

## Settings

Set these as environment variables.

| Variable | What it sets |
|---|---|
| `MI_DB` | the file that holds the results; otherwise `~/.modelinspect/modelinspect.db` |
| `HF_TOKEN` | your Hugging Face token, for models that need one |
| `MI_HUB_CACHE` | where ModelInspect keeps the models it downloads; otherwise `~/.cache/modelinspect/hub` |
| `HF_HOME` | where models that other programs downloaded are looked for; otherwise `~/.cache/huggingface` |
| `HF_HUB_OFFLINE` | `1`: download nothing |
| `MI_PURPLE_HMAC_KEY` | the key that signs records, for `mi qualify` and `mi purple` |
| `MI_RUN_CODE` | `1`: where no sandbox works, run code the model wrote all the same, to score it, as `--run-code` does |
| `MI_LOG_LEVEL` | how much the servers log, for example `INFO` |
