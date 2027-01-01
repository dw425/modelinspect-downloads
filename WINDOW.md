# The ModelInspect window

The Mac app and the VS Code extension show the same window. New here? Start with [first steps](GUIDE.md).

## Add a model

| Runtime | What to type | What can be read |
|---|---|---|
| `pytorch` (ModelInspect's own engine) | a Hugging Face id, or a folder with `safetensors` files | answers, word probabilities and the inside |
| `ollama` | the model's Ollama tag; Ollama must be running | answers, and probabilities if Ollama returns them |
| `api` | the model's name at an OpenAI-compatible API | answers, and probabilities if the API returns them |

An API key goes to the system's keychain, never into a file. If there is no keychain, the key is refused.

## The tabs

**Prompt.** Load a model, type a prompt and choose Run. A word's background gets darker as the model was less
certain. An underlined word was a close call with the runner-up. Click a word for the five the model weighed. A
typed prompt has no known right answer, so its score is always *abstain*.

**Report.** Run a set of questions (a *battery*), measure how much the answers vary between identical runs (the
*noise floor*), and read the results. **Qualify** writes a signed record of what was measured. It is refused, with
the reasons, while something is missing. **In this version it is refused for every model by default:** it needs a passed
audit of all 17 scoring methods, and five have one. The others can be audited with `mi audit`. You can export the report as one HTML file.

**Compare.** Can models be told apart by their answers? It needs at least two that answered the same questions.

**Inside.** These tools need a model whose files are on this computer.

| Tool | What it shows | What it needs |
|---|---|---|
| Neural signature | what changed inside a model, layer by layer | a model; to compare, two models or saved signatures |
| Layer map | at which layer the model settles on an answer | a tested model whose internal states were stored |
| Interventions | whether the answer changes when a layer is altered | a prompt, and a second one to copy from |
| Attribution | which parts produced the answer | a prompt; a changed prompt to test it further |
| Learned features | patterns that recur in the internal states | a tested model whose internal states were stored |
| Directions | how two sets of prompts differ inside the model | two lists of prompts |

A list of prompts is plain text, one a line, or JSON Lines. Every result says what it did not test.

**Jobs.** Everything long runs here, one at a time, shown as the `mi` command it ran. Two large models rarely fit in
memory together, so a job that needs a model first unloads the one in the window. It waits for an answer being written.

**Records** lists the signed records. **Integrations** shows what else is installed. **About** shows the version
and where your data is.

## Your data

Everything stays in the data folder that **About** shows. On a Mac it is
`~/Library/Application Support/ModelInspect`. It holds the results, the stored internal states, the records and the
prompts you typed. Removing the app leaves it. The downloaded models are in
`~/.cache/modelinspect`.

The key that signs records is made the first time you start ModelInspect, and kept in the system's keychain.

If you installed the Python packages, `modelinspect-desktop` opens the window, and `mi` keeps its data in
`~/.modelinspect`. To see that data in the window:

```bash
modelinspect-desktop --home ~/.modelinspect
```

## Which browser

The window uses Chrome, Edge, Brave or Chromium if you have one, with a separate profile that is deleted when you
close it. Otherwise it opens in your default browser. To choose, set `MI_DESKTOP_BROWSER` to a browser's path, or
to `system` for the default one.
