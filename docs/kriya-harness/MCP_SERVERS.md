# MCP servers, web search and standalone defaults

Status: **built and checked 2026-12-02** (owner request in chat: "adding an MCP
section … connecting with the Playwright MCP … our harness should be able to
do it, like Claude Code"; "without the Kriya Tavi, it should work like a
standalone harness"). Switch `my-mcp` (`KRIYA_MY_MCP`), **on by default**
(owner, 2026-12-02).

## 1. What was broken (forensic findings)

| # | Finding | Effect |
| --- | --- | --- |
| F-1 | The Kriya profile pins `ctx.web`'s search provider to `deepseek-official`, and Kriya's patch disables that provider (it needs a DeepSeek sign-in) | **Every `web_search` failed**, signed in or not. `web_fetch` worked |
| F-2 | MCP existed only as the owner's registry, read from Kriya (`GET /mcp`, `--mcp`) | Standalone (Kriya suspended) there was no MCP at all, and no way for a person to add a server |
| F-3 | DSH's own `dsh-mcp-client` registers a server's tools with **no approval step** | Using it directly would let a model drive a browser or any local server unchecked |
| F-4 | Kriya's default coding skills (`kriya-plan`, `kriya-debug`, `kriya-tdd`, `kriya-verify` …, 13) and the Editing Studio's 18 came only from Kriya | Standalone, none of them existed |
| F-5 | The 16 role cartridges came only from Kriya (fixed in Crew, `crew/CREW.md`) | Standalone, no step had a role |
| F-6 | The Skills page reported `~/.agents/skills` twice when the project is the home folder, so a skill was "hidden by" itself; real duplicates were listed as "Needs attention" | False alarms on every load |
| F-7 | Playwright MCP writes `.playwright-mcp/` into its working folder | Would litter the person's project |

## 2. What exists now

- **Your MCP servers** (`src/my-mcp.js`, `plugins/my-mcp`): servers the
  person adds in `~/.kriya/mcp-servers.json` (mode 600), started in every
  profile, tools named `mcp__<server>__<tool>`. Local programs (stdio, a
  small newline-JSON-RPC client) or https addresses (the existing
  `mcpSession`). A stopped local server is started again once on the next
  call. Changes apply live (tools registered and disposed without a restart).
- **The MCP page** (`plugins/mcp-servers`, sidebar row "MCP"): each server
  with its live state (connected · N tools / starting / not connected with
  why / off), trust, on/off and remove; Playwright as a one-click preset; a
  form for any other server; the web search key.
- **`kriya mcp`** for the terminal: list (each enabled server started once
  to show what it offers), `add playwright [--allow]`, `add <name> -- <program>
  [args…]`, `add <name> --url https://…`, `trust`, `off`, `on`, `remove`.
- **Playwright preset**: `npx -y @playwright/mcp@0.0.85 --headless --isolated
  --output-dir ~/.kriya/playwright`. Pinned version (published 2026-11-09);
  isolated, so none of the person's browser cookies; `browser_run_code_unsafe`
  and `browser_file_upload` are **never offered**.
- **Web search** (`src/web-search.js`, `plugins/web-search`): the
  `kriya-search` provider, pinned for `ctx.web`, through the person's own
  Brave Search or Tavily key (official APIs, free tiers). Without a key,
  `web_search` tells the model exactly what the person can do.
- **Shipped Kriya skills** (`kriya-skills/index.json` with `NOTICES.md`; all
  MIT): used when Kriya serves none; the Editing Studio's only with
  `KRIYA_EDIT=on`, as Kriya serves them only with `editing.skills`.

## 3. Rules, decided by code (each tested)

| # | Rule | Test |
| --- | --- | --- |
| MS-R1 | A server is a checked name, a program (one-line command, ≤ 30 one-line args) or an https address (http only to this computer, no credentials in it), a trust (`ask`/`allow`) and an exclude list. **No field holds a secret** (no env, no headers) | MS-01 |
| MS-R2 | The file is written only by the person's click or `kriya mcp`; never by an agent tool. A hand edit that doesn't validate is skipped, never run | MS-02, MS-11 |
| MS-R3 | A tool marked `readOnlyHint` runs. Otherwise: Read only mode refuses; trust `allow` or Full access runs; trust `ask` asks the person (one-shot DSH approval); Auto can't ask, so it refuses | MS-03, MS-05 |
| MS-R4 | A server process never gets Kriya's variables or any secret-looking name (`TOKEN`, `KEY`, `SECRET`, `PASSWORD`, …) | MS-03, MS-04 |
| MS-R5 | Results start with the untrusted-content marker | MS-05, TE-RUN-01 |
| MS-R6 | The search key lives only in `~/.kriya/web-search.json` (600), is read at call time, sent only to its provider (`redirect: "error"`), never in an environment, a log, a result or the Web UI (last four characters only) | MS-07, MS-08 |
| MS-R7 | KRHE-pinned runs (`flowEnv`) and the minimal bench arm (`KRIYA_MINIMAL`) never get the person's servers | FL-02, MS-09 |
| MS-R8 | Off (`--no-my-mcp`): no runtime row, no page, no route | MS-09 |

## 4. Web research, end to end

1. `web_search` → `kriya-search` → Brave or Tavily with the person's key.
2. `web_fetch` → DSH's HTTP fetch (unchanged).
3. With Playwright added: the agent opens search pages and sites in a real,
   isolated, headless browser, reads them (`browser_snapshot`, read-only) and
   acts on them (navigate, click, type: asks first unless trusted).

## 5. What still needs the person or the owner

- A search key (Brave or Tavily) for `web_search`; Playwright works without one.
- A real GitHub personal access token to connect the GitHub preset (checked
  with a dummy token: GitHub answered 401, reported as "refused the token").
- No real model run of web research was made (rule 5: paid calls need the
  owner's go-ahead). Tool calling is proven on the real DSH with a scripted
  model (TE-RUN-01).

## 6. Checks (2026-12-02)

- `npm run check` in kriya-harness: 1322 / 1322.
- TE-RUN-01: `kriya run --standalone` on the real DSH, no Kriya, a scripted
  model: `web_search`, `web_fetch`, `mcp__notes__look` and `mcp__notes__write`
  offered; all three calls answered with the real tool results.
- Live: the isolated Web UI (`--standalone --port 3098`, throwaway home):
  Playwright added from the page, **connected · 23 tools** in the real DSH
  process, nothing written to the project folder; `kriya mcp` connected to it
  from the terminal the same way; the Skills page listed the 13 shipped Kriya
  skills with no account, 0 broken, 0 warnings.
- `npm pack --dry-run`: `cartridges/`, `kriya-skills/` and every new plugin
  are in the package.

## 7. Keys, Windows and the Editing Studio (2026-12-02, second round)

Owner request: "fix the issues like MCP server that needed a token, like
GitHub"; "the Edit Studio only supports Mac … for Windows they should not
cause any problem … every feature should work"; "the fonts, alignments and
spaces should feel premium".

**Keys for servers.** A server declares the keys it needs by name: `env`
names for a program (capitals, digits, `_`; never `KRIYA_*`; at most 8), or
`bearer: true` for an address. Values live in `~/.kriya/mcp-secrets.json`
(mode 600), separate from the server list; the page and `kriya mcp` show only
whether each is set and its last four characters; `kriya mcp key` reads it
hidden from the terminal or a pipe, never from the command line. A program
gets its keys as variables (after every secret-looking parent variable is
stripped); an address gets `Authorization: Bearer` on its own requests only,
with `redirect: "error"`. The owner's registry path (`mcpSession` without
`bearer`) still sends no credential (test MS-12). A changed key restarts that
server (compared by a hash); removing a server removes its keys. A server
waiting for its key shows a calm "waiting for its token", not a failure.
**GitHub preset:** `https://api.githubcopilot.com/mcp/` with a bearer token
(the endpoint was checked: 401 and `WWW-Authenticate: Bearer` without one).

**Editing Studio.** It runs on macOS on Apple silicon only
(`src/edit/runtime/doctor.js`). The switch stays off in code (ET-REG-01);
`editDefault` turns it on at launch only on `darwin-arm64`, only when the
person set nothing (`--no-edit` wins), and never anywhere else: on Windows,
Linux and Intel Macs nothing under `src/edit/` loads, the row is absent,
and `kriya edit` says plainly it isn't for this computer. The daemon still
offers editing to Tavi only with `--edit` by name. On a Mac it adds the 18
Editing Studio skills to the catalogue (about 940 tokens per request), as
Kriya did with `editing.skills` on.

**Windows audit** (static: no Windows machine here). Fixed:
- skill links and their automatic repair used directory symlinks, which need
  administrator rights or Developer Mode on Windows: now junctions, and one
  link that can't be swapped never stops the others;
- `npx` (and `npm`, `pnpm`, `yarn`) servers are `.cmd` scripts there and start
  only through a shell;
- the Developer tab's CLI runner retries an npm-installed CLI as `.cmd`
  through a shell, only for Kriya's own plain arguments.

Checked as safe: the login browser opener (`cmd /c start`), the Developer
tab's `lsof` (reported unavailable when missing), the Edit Host (not loaded).
Not verifiable here: the whole suite on Windows (it needs openssl, symlinks
and Unix sockets). CI now has a `windows-smoke` job: `scripts/smoke.js`
(the CLI, adding and connecting an MCP server, the Editing Studio's sentence,
the Web UI signed out and its Kriya routes) and `tests/windows.test.js`
(every Windows branch, simulated). It runs on the next push.

**Design.** Every Kriya page now follows `plugins/brand/DESIGN.md`:
- the same header: Fraunces 30/36, weight 420, `opsz` 72, `SOFT` 80, balanced wrapping;
- section names in sentence case (the rule "no all-caps labels"; Skills, Crew and MCP had them);
- numbers in proportional figures, not monospace labels;
- readable notes in secondary text (measured 5.84:1 on paper, rule ≥ 4.5);
- content at most 920–1180 px wide;
- status chips that wrap instead of clipping (a failed gate's reason was cut);
- tool lists folded behind "Its N tools";
- 44 px targets on phones and touch screens (Skills' search and filters were 32–38 px).

**Checks.**
- `npm run check`: 1328 / 1328.
- `node scripts/smoke.js` on this Mac: all passed.
- Live isolated Web UI, light and dark, 1280 and 360 px:
  - Crew, MCP and Skills: no overflow; every Crew and MCP control ≥ 44 px;
  - the GitHub card set a token from the page; the server restarted and the refusal was shown;
  - the Editing Studio row was present by default on this Mac.
