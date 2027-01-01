# ModelInspect privacy policy

*Effective 29 December 2026.* ModelInspect is a local-first product: the software keeps your prompts, results and models on your own machine.

**Short version:** we do not collect your prompts, your models, your results or your logs. Ever. The product has no mechanism to send them to us.

This is Stanchion's privacy policy (<https://stanchionai.com/privacy>) applied to ModelInspect. That page covers the website stanchionai.com and the Stanchion product.

## 1. Who we are

StanchionAI ("we", "us") is the legal entity responsible for ModelInspect. For the purposes of the UK GDPR and EU GDPR we are the data controller for personal data you send us about it. You can reach us at contact@stanchionai.com for any privacy question, including a request to exercise the rights in section 7.

## 2. What reaches us

- **Email you send us.** We receive your address and what you write. We use it to reply to you and to keep a record of the conversation. Legal basis: legitimate interest in responding to an enquiry you initiated, or performance of a contract where you are already a customer.
- **Download counts.** GitHub and the Visual Studio Marketplace host our files and handle your visit under their own terms. They show us how often a file was downloaded.

## 3. What the product collects, and what never leaves your machine

ModelInspect runs on your own machine. It has no account, no license check, no analytics, no crash reporting and no automatic update check. What it stores is written to local storage and stays there. **We do not receive it.** There is no vendor cloud in the data path.

**What we never collect, from anyone, by any route:** prompts or answers; models or their internal states; scores, reports or records; keys. There is no mechanism in the software that sends them to us.

### What it keeps on your computer

- **Results:** the models you add, the questions and answers of the batteries you run, their scores, reports and records. They are in the data folder: the app and the VS Code extension show it on the About page (by default `~/Library/Application Support/ModelInspect` on a Mac, `~/.local/share/ModelInspect` on Linux, `ModelInspect\ModelInspect` under Local AppData on Windows), and the command line uses `~/.modelinspect`. On a Mac and on Linux other users of the computer cannot open these folders. On Windows, which is experimental, ModelInspect sets no permissions of its own on them: they are as private as your user folder, which Windows normally closes to other users who are not administrators.
- **Your own prompts and the answers to them:** in the session file in the same folder.
- **Downloaded model files:** in `~/.cache/modelinspect`, outside the data folder. Even a small model is about 1 GB.
- **Keys:** an API key you enter, and the key that signs your records, are kept in the system's keychain where there is one, or read from the environment. Where there is no keychain, the app keeps the signing key in a file in the data folder that only you can read; it never writes an API key to a file.

Uninstalling the app leaves all of these. To remove them, delete the data folder and `~/.cache/modelinspect`. On a Mac, open Keychain Access, search for `modelinspect` and delete what it finds; without the signing key, records you kept can no longer be checked.

### When it uses the network

Only for something you start or set up. Those calls go from your machine to that service, under your own agreement with it or its own terms, and it sees your network address:

| What you do | Who receives it | What is sent |
|---|---|---|
| Add, load or run a model by its Hugging Face name (each time, to look for the current version) | Hugging Face | the name, and your access token if you set one |
| Use a model behind an API, or an Ollama server | the address you gave (OpenAI's by default for "api") | your prompts, the battery's questions, and your key for that service |
| Accept "Download and Set Up" in VS Code | GitHub, and Python's builds there | an ordinary download request |
| Open the app's window | the maker of your browser (Chrome, Edge, Brave or Chromium) | what that browser sends by itself when it starts; the app asks it to send nothing |
| Install numpy for grading code answers | the Python package index's file server | an ordinary download request |
| Import a public question set | its host (Hugging Face or GitHub) | an ordinary download request |
| Turn on an integration (OpenTelemetry, Langfuse, Prometheus, webhook, NATS, Postgres, gateway) | the server you configured | what that integration exports, which can include prompts and answers |

## 4. Processors we use

The product has none, because it has no data path to us. Our email provider stores the correspondence that results when you write to us. Where a processor is outside your region, transfers rely on that provider's standard contractual clauses. We do not sell personal data, and we do not share it for cross-context behavioral advertising. Under the CCPA/CPRA that means there is nothing for you to opt out of.

## 5. How long we keep it

Correspondence is kept for up to 24 months from our last exchange, then deleted, unless you become a customer, in which case the account record is kept for the life of the relationship and for as long as tax and contract law requires afterwards. What ModelInspect keeps on your computer stays until you delete it.

## 6. Security

Access to correspondence is limited to the people who need it to reply to you. We will tell affected people and the relevant regulator about a personal-data breach within the statutory deadline.

## 7. Your rights

Depending on where you live you may have the right to access the personal data we hold about you, correct it, delete it, restrict or object to our processing of it, receive a portable copy, and withdraw consent where we relied on consent. Email contact@stanchionai.com and we will respond within five business days, which is faster than the statutory deadline. We will not charge you for exercising a right, and we will not treat you differently for it.

Data held in your own ModelInspect installation is yours and under your control. We are not a processor for it and cannot reach it. Section 3 says how to remove it.

## 8. Children

ModelInspect is a developer tool. It is not directed at children and we do not knowingly collect personal data from anyone under 16.

## 9. Changes

If we change this policy we will update the effective date above. If a change materially affects how we handle personal data you have already given us, we will tell the people affected by email rather than rely on you noticing a new date.
