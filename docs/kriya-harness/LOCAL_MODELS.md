# S-1 Local models (hybrid, signed in)

The owner's decision is SI-01 (2026-11-24, `status.md`). The source is
`STRATEGIC_INTENTS_SOVEREIGN_COMPUTE_AND_ONBOARDING.md` milestone S-1, which
is internal and not a source of fact.

## What it does

A person starts `kriya --local-model`. Kriya Harness then finds a model
server on their computer: Ollama on port 11434, then LM Studio on 1234. They
can also name any OpenAI-compatible server on their own network
(`--local-model http://192.168.1.9:8000/v1`) and a model
(`--local-model-name qwen2.5-coder:32b`).

That model builds the orchestra's **worker** steps. Kriya's head still:

- leads the session;
- plans and writes the contracts;
- advises and runs the critic;
- takes over after `escalateAfter` failed attempts, or when the worker is stuck.

Gates, checks and "done" are unchanged: code decides them.

## Rules

1. **Off by default, twice.** The owner's `harness.localModels` makes
   `GET /models` say `localModels: 1`, and only while the orchestra is
   offered. The person must also ask with `--local-model`. Without both,
   nothing changes; the launcher prints one line saying why.
2. **Signed in.** There's no signed-out mode. The head's requests are metered
   and capped as before (track H rule 4). Local requests cost Kriya nothing
   and never reach it.
3. **Own computer or network only.** The server must be on a loopback or
   private address (127/8, 10/8, 172.16/12, 192.168/16, `::1`, `fc00::/7`, or
   `*.local`). The probe and the relay refuse redirects.
4. **No token leaves for the local server.** The local relay
   (`src/gateway-proxy.js`) sends only chat requests for the `local` model
   there, with the model's real name. It sends the body and its type, never
   the device token or Kriya's headers. Every other request goes to Kriya as
   before. Kriya never sees the model id `local`.
5. **No DSH edits.** `local` is one more model of the existing `kriya`
   route. It exists only when the launcher found the server. It has a context
   window (`KRIYA_LOCAL_CONTEXT`, default 32,768, clamped to 16k–1M) and a
   compaction headroom of a quarter of that window.

## Known limits (unknowns, with how to check)

- **Ollama's context.** Its OpenAI endpoint serves 4,096 tokens unless
  started with `OLLAMA_CONTEXT_LENGTH`; the launcher says so.
  **Check:** a real run on a 14B model.
- **Tool calling.** Tool calling depends on the local model. A model that
  can't call tools fails its attempts, and the head takes over within the
  existing 4 attempts. Unmeasured on a real local model.
- **Picker entry.** The `local` model also shows in the model picker as
  "Local · <model>". A person may choose it for a whole session; they stay
  signed in.

## Tests

- **Client:** `tests/local-model.test.js` LM-01…10 and
  `tests/local-model-run.test.js` LM-RUN-01, 02 (real DSH, a fake Kriya and
  a fake local server).
- **Server:** `tests/harness/local-models.test.ts` HT-LM-01, and HT-REG-01.

## 8. Free local models, production pass (2026-12-02)

Owner request (in chat): "whenever a user downloads a free Ollama model, he
can use it with our Kriya harness … completely production level."

**What was wrong**

| # | Gap | Effect |
| --- | --- | --- |
| L-1 | A local model needed `--local-model` | A fresh install with Ollama running said "no model is set up yet" |
| L-2 | The pick was the first name with "coder" in it | A model without tool support could be chosen; Ollama refuses every request that carries tools, and the harness always sends them |
| L-3 | Ollama serves 4,096 tokens unless told more; its OpenAI-compatible API can't change that per request | The harness's instructions and tools didn't fit: Ollama drops the start of the prompt silently. Only a hint was printed |
| L-4 | `KRIYA_LOCAL_CONTEXT` was read by the profile but never set | DSH assumed 32k whatever the server served |
| L-5 | No list of installed models anywhere in the app | The person couldn't see or choose |

**What it does now** (`src/local-model.js`, `src/launch.js`, `plugins/cockpit`)

- **Found on its own.** In Standalone Mode with no model of the person's own, Kriya looks for Ollama (11434) and LM Studio (1234) on loopback at start, with no flag needed. `KRIYA_LOCAL_MODEL=off` keeps it out; nothing is printed when nothing is there.
- **Tools checked.** For Ollama, each installed model's `capabilities` (`/api/show`) decide: a tool-capable coder first, then any tool-capable model, then one whose tools are unknown. Never one that can't call tools. If none can, the message names one to pull (`ollama pull qwen2.5-coder:7b`).
- **A window that fits.** If the model's `num_ctx` is under 16,384, Kriya uses `<model>-kriya`. It creates it once through `/api/create` with `from` and `parameters.num_ctx`: 32,768, or the model's trained maximum if smaller. That is the same weights, nothing downloaded or copied. A model trained for under 16,384 is refused with the reason. The window is passed to DSH (`KRIYA_LOCAL_CONTEXT`). LM Studio's window is set only in LM Studio, so the startup note says so.
- **The person's choice.** Settings → Models and the Developer tab list each server's models: uses tools or can't, window, in use, and "Use this one". The choice is kept in `~/.kriya/local-model.json` (mode 600) and applies at the next start (the model list is fixed when DSH starts).

**Checks**
- `tests/local-ollama.test.js`, LO-01…06 and two runs on the real DSH:
  - LO-RUN-01: `--local-model <url>`; the work went to `qwen2.5-coder:7b-kriya` with the harness's tools and no credential; the tool-less model was never used.
  - LO-RUN-02: no flag at all, on Ollama's port: found on its own.
- Against a fake Ollama that follows the documented API. Real Ollama isn't installed on this machine: installing it is a download the owner hasn't approved.
- `npm run check`: 1336 / 1336.
- Browser, isolated instance with the fake on port 11434: the Settings → Models list showed:
  - `gemma3:4b` can't use tools,
  - `llama3.2:3b` uses tools, 128k window,
  - `qwen2.5-coder:7b` uses tools, 32k window, in use.
  - "Use this one" saved `llama3.2:3b`; after a restart, `llama3.2:3b-kriya` was made and used.

**Not verified:** a real Ollama and a real model's answers. Small local models follow multi-step tool work less reliably than hosted ones; the loop's checks and attempt limits still decide pass or fail.

## 9. Open it and choose: no manual start, every model in the picker (2026-12-02)

Owner request: "when they directly open the Kriya harness, the available local
models in the system should be directly reflected … without manually starting
Ollama … in the Kriya harness only, selecting the model and using it."

- **Ollama started for the person.** When Kriya looks for a local model
  (Standalone with nothing else set up, a saved choice, or `--local-model`
  with no address) and nothing answers on 11434, an installed Ollama is
  started the way its own app starts (`src/local-model.js` `startOllama`):
  - macOS: `open -g -a Ollama.app` (`/Applications` or `~/Applications`), else `ollama serve`;
  - Windows: `%LOCALAPPDATA%\Programs\Ollama\ollama app.exe`, else `ollama.exe serve`;
  - Linux: `ollama serve`.
  Detached, waited for up to 15 s, and left running as Ollama's app leaves it.
  Never anything not installed; never for an address the person gave.
- **Every installed model in the picker.** Besides the default (`local`),
  each other model that can call tools and fits gets its own entry,
  `local-2`…`local-12`, named "Local · <model>". Each is sized like the
  default (`-kriya` when needed) and routed by the relay to the same server
  under its real name, with no credential (`localPicks`, `localRoutes`;
  `KRIYA_LOCAL_MODELS` in the profile's model list and compaction policies).
  A model is chosen per session in the picker, with no restart. A model that
  can't call tools, or is too small, is never listed.
- **The Developer tab** shows every model; "Make default" sets which one new
  sessions start on.
- **Limit:** a model pulled while Kriya Harness runs joins the picker at its
  next start. DSH's model list is composed when DSH starts; changing it live
  would mean rewriting the provider configuration through DSH's config
  editor, which would write the gateway's computed values into the person's
  profile, so it isn't done.

**Checks**
- `npm run check`: 1338 / 1338; `tests/local-ollama.test.js` LO-01…08 with LO-RUN-01/02 on the real DSH.
- LO-07: Ollama found and started on macOS, Windows and Linux layouts; already running, not installed and never answering each handled.
- LO-08: `local`, `local-2` and `local-3` reach the server as their sized names, with no credential.
- Live, isolated Web UI with a fake Ollama:
  - the picker listed "Local · qwen2.5-coder:7b" (default) and "Local · llama3.2:3b"; `gemma3:4b` (no tools) was left out;
  - after choosing llama3.2:3b and sending "Say hello", the server received `llama3.2:3b-kriya` with 50 tools, and the reply showed in the session.
- Not verified: a real Ollama install (no Ollama on this machine).
