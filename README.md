# mubit-cli

The command-line client for Mubit. Version 0.17.0-rc.1.

Documentation: https://docs.mubit.ai

Mubit learns from the model calls your agents already make. Send your OpenAI, Anthropic, or Gemini calls through Mubit under **Pure Proxy** mode by default (zero prompt mutation), and Mubit:

- captures traces into your **Trace Lake** and groups calls into **Tasks**;
- curates information-maximizing **Coreset** rows for each **Task**;
- trains a specialized **Adapter** for a **Task** and gates it behind a fail-closed **Exam** and **OOD Gate**;
- dispatches qualifying traffic across **Warm** **Adapter** **Endpoints** via **Active Share** splits, with instant rollback and portable PEFT/GGUF export;
- supports opt-in **Learnings** (per **Workspace**, per **Task**, or per request) and atomic 4-barrier **Exact Unlearn** with a signed WORM **Unlearn Certificate**.

You manage all of this in the console at https://app.mubit.ai. `mubit-cli` lets you, your scripts, and your CI run the same workflows from a terminal.

## Install

### Homebrew

```bash
brew install MubitLabs/tap/mubit-cli
```

### Release binaries

Download the archive for your platform from the [latest release](https://github.com/MubitLabs/mubit-cli/releases/latest). A `.sha256` file sits beside each archive. Check the archive against it before you run the binary.

| Platform | Archive |
| --- | --- |
| macOS, Apple silicon | `mubit-cli-<version>-macos-arm64.tar.gz` |
| macOS, Intel | `mubit-cli-<version>-macos-x86_64.tar.gz` |
| Linux, arm64 | `mubit-cli-<version>-linux-arm64.tar.gz` |
| Linux, x86_64 | `mubit-cli-<version>-linux-x86_64.tar.gz` |
| Windows, x86_64 | `mubit-cli-<version>-windows-x86_64.zip` |

```bash
shasum -a 256 -c mubit-cli-<version>-<platform>.tar.gz.sha256
tar -xzf mubit-cli-<version>-<platform>.tar.gz
sudo mv mubit-cli-<version>-<platform>/mubit-cli /usr/local/bin/
```

On Windows, unzip the archive and put `mubit-cli.exe` in a folder on your `PATH`.

On Linux, the CLI keeps a stored key in the system secret service, so a downloaded build needs libdbus when it runs. Homebrew installs it for you.

```bash
sudo apt-get install -y libdbus-1-3    # Debian, Ubuntu
sudo dnf install -y dbus-libs          # Fedora, RHEL
```

Run `mubit-cli --version` to check the install, and `mubit-cli --help` for the list of commands.

## Sign in

`mubit-cli` authenticates with a single canonical Mubit API key shaped like `mbt_<cell>_<key_id>_<secret>`. The **Cell Router** uses `<cell>` to route requests directly to your **Cell**. Server-side scope (`infer` or `admin`) is associated with the key (inspectable via `mubit-cli status`); administrative mutations require an `admin`-scoped key.

Only an admin of your **Organization** can create an `admin`-scoped key. If you aren't an admin, ask an admin of your organization to create one for you. The console shows a new key once, so copy it when it appears. If you lose a key, rotate or create a new one.

To create an API key in the console:

1. Sign in at https://app.mubit.ai.
2. Open **Workspaces**. In the sidebar, under **Workspace**, select **API keys**.
3. Select **Create key**.
4. Enter a **Key name**, choose a **Scope** (`infer` or `admin`), and choose a **Workspace**.
5. Select **Create key** again. Select **Copy key**, save the key, and select **Done**.

| Scope | What the key can do |
| --- | --- |
| `infer` | Execute inference (`/v1/execute`), inspect Cell status (`GET /api/v1/status`), and read Workspace/Task/Exam/Call resources |
| `admin` | Everything in `infer`, plus key creation/rotation/revocation, Workspace reconciliation, Adapter promotion/rollback/export, Learnings approval, and Exact Unlearn |

Then give the key to the CLI:

```bash
export MUBIT_API_KEY=mbt_<cell>_<key_id>_<secret>   # read on every run; nothing is stored
mubit-cli whoami                                    # your organization, and the key in use (masked)
```

To store the key instead, sign in once:

```bash
mubit-cli login                         # asks for the key without showing it, and stores it
mubit-cli whoami
```

In a script, pipe the key to `mubit-cli login` instead.

The key goes to your system keychain: macOS Keychain, Windows Credential Manager or the Linux secret service. On a machine without one, add `--storage file`. The key then goes to a file that only you can read. To make that the default, run `mubit-cli config set storage file`.

`mubit-cli logout` removes the stored key. The CLI looks for a key in this order: `--key`, then `MUBIT_API_KEY`, then the stored key. The base URL is `https://api.mubit.ai`; change it with `--base-url` or `MUBIT_BASE_URL`.

## Three-Verb CLI Surface

`mubit-cli` is built around Mubit's three canonical OpenAPI 3.1 verbs — **`exec`**, **`workspace` (`reconcile`)**, and **`unlearn`** — plus **`status`** and operational Control Plane commands.

```bash
mubit-cli exec --model gpt-4.1-mini --prompt "Summarize the invoice."
mubit-cli workspace reconcile ws_demo --learnings on
mubit-cli unlearn ws_demo --user usr_123 --reason "GDPR erasure request" --yes
mubit-cli status
```

```bash
mubit-cli tasks ls                                      # every Task, with its stage
mubit-cli calls ls --workspace <workspace-id> --limit 20
mubit-cli calls feedback <call-id> --rating down --comment "Missed the sales tax line."

mubit-cli tasks train <task-id>                         # queue Adapter training now

mubit-cli adapters ls <task-id>
mubit-cli adapters rollout <adapter-id> --active-share 10   # serve 10% Active Share
mubit-cli adapters promote <adapter-id>                     # promote (requires passing Exam Verdict)
mubit-cli adapters rollback <adapter-id> --yes              # roll back to the previous Adapter
```

What you can do, by area:

### Execute inference (`exec`) & Status

| You can | Command |
| --- | --- |
| Execute model inference (Pure Proxy default; opt in with `--learnings`) | `mubit-cli exec --model <model> [--task <id>] [--prompt <text>] [--messages-json <json>] [--learnings]` |
| Check Cell status and live `key_scope` (or `--healthz` for unauthenticated probe) | `mubit-cli status [--healthz]` |

### Organization, Workspaces & Reconciliation

| You can | Command |
| --- | --- |
| See your Organization and active key | `mubit-cli whoami` |
| List and inspect Workspaces | `mubit-cli workspace ls`, `mubit-cli workspace get <id>` |
| Reconcile Workspace retention mode and opt-in Learnings settings | `mubit-cli workspace reconcile [<workspace-id>] [--learnings <on\|off>] [--retention-mode <standard\|zdr_no_capture>] [--dry-run] [--if-version <ver>] [--reason <text>]` |
| Open the console in your browser | `mubit-cli console [--path <path>] [--no-browser]` |

### Exact Unlearn

| You can | Command |
| --- | --- |
| Execute 4-barrier Exact Unlearn and print the signed WORM Unlearn Certificate | `mubit-cli unlearn [<workspace-id>] [--user <id>] [--session <id>] [--trace <id>...] [--learning <id>...] [--node <node-id>...] [--assoc-space <space>] [--assoc-entry <id>...] --reason <text> [--no-strict-gdpr-pause] [--yes]` |
| Inspect an Exact Unlearn tombstone and sealed Unlearn Certificate | `mubit-cli unlearn <workspace-id> --tombstone <tombstone-id>` |

### Keys & Providers

| You can | Command |
| --- | --- |
| List scoped API keys (exhaustively paginates when `--workspace` is set) | `mubit-cli keys ls [--limit <n>] [--cursor <value>]` |
| Create, rotate, and revoke scoped API keys (`infer` or `admin`) | `mubit-cli keys create --name <name> [--scope <infer\|admin>] [--workspace <id>]`, `mubit-cli keys rotate <id>`, `mubit-cli keys revoke <id> --yes` |
| List configured Provider Keys Mubit uses for upstream frontier calls | `mubit-cli providers ls` |

A **Provider Key** is the credential Mubit calls an upstream model provider with. `mubit-cli providers ls` lists them by provider id, such as `openai`, `anthropic`, `gemini` or `neon`. Only an admin of your **Organization** can add, rotate or delete a provider key in the console.

The Neon AI Gateway is the provider `neon`. A call on the Anthropic, OpenAI or Gemini route goes to the **Workspace**'s Neon key when the **Workspace** has no key of its own for that provider.

To add a Neon key, sign in to the console at https://app.mubit.ai. Open **Workspaces**. In the sidebar, under **Workspace**, select **Provider keys**. Add a key, choose **Neon AI Gateway**, and enter two things:

- **Gateway URL**: the AI Gateway URL of your Neon branch. It is `https://` and the host, with no path, port or query. For example, `https://br-example-123456-api.ai.c-2.us-east-2.aws.neon.tech`.
- **Token**: a Neon token that starts with `nt_live_` and has the `ai_gateway:invoke` scope.

The list of providers shows **Neon AI Gateway** only where Neon is turned on for your organization. The region of a Neon key is always `global`. Mubit checks the token with Neon before it saves the key. To rotate a Neon key, enter a new token: the URL stays the key's own. To use another URL, delete the key and add it again.

### Calls

| You can | Command |
| --- | --- |
| List calls, filtered by Workspace, model, status, and time | `mubit-cli calls ls [--workspace <id>] [--model <name>] [--status <status>] [--created-after <time>] [--created-before <time>]` |
| Open a call | `mubit-cli calls get <id>` |
| Rate a reply up/down or 1-5 (`-1..5`), with an optional quality class, comment, or correction | `mubit-cli calls feedback <id> --rating <up\|down\|-1..5> [--quality-class <good\|bad\|neutral>] [--comment <text>] [--correction <text>]` |

### Tasks & Exams

| You can | Command |
| --- | --- |
| List Tasks and inspect one | `mubit-cli tasks ls`, `mubit-cli tasks get <id>` |
| List Coreset rows for a Task | `mubit-cli tasks coreset <id>` |
| Read a Task's settings | `mubit-cli tasks settings get <id>` |
| Queue Adapter training now | `mubit-cli tasks train <id> [--reason <text>] [--dry-run] [--override-negative-roi]` |
| List Exam suites and inspect an Exam Verdict | `mubit-cli exams ls <task-id>`, `mubit-cli exams get <id>` |

### Adapters

| You can | Command |
| --- | --- |
| List a Task's Adapters or Workspace imported Adapters | `mubit-cli adapters ls <task-id>`, `mubit-cli adapters imported [--workspace <id>]` |
| Inspect an Adapter's rollout state and Warm Endpoint readiness | `mubit-cli adapters get <id>` |
| Set Active Share or shadow Route percentage | `mubit-cli adapters rollout <id> [--active-share <percent>] [--shadow-percent <percent>] [--warm <true\|false>]` |
| Promote, roll back, or export portable PEFT/GGUF weights | `mubit-cli adapters promote <id>`, `mubit-cli adapters rollback <id> --yes`, `mubit-cli adapters export <id> [--format <peft\|gguf>]` |

### Learnings, imports, usage, billing, activity, and jobs

| You can | Command |
| --- | --- |
| List, inspect, approve, and unapprove opt-in Learnings | `mubit-cli learnings ls`, `mubit-cli learnings get <id>`, `mubit-cli learnings approve <id>`, `mubit-cli learnings unapprove <id> --yes` |
| List trace import jobs | `mubit-cli imports ls` |
| See usage: calls, tokens, and GPU minutes | `mubit-cli usage` |
| See your billing mode (`contract` or `payg`), balance, and credit status | `mubit-cli billing` |
| Read a Workspace's activity feed | `mubit-cli activity` |
| Follow an asynchronous job (training or unlearn rebuild) | `mubit-cli jobs get <id>`, `mubit-cli jobs wait <id> [--timeout <seconds>]` |

`mubit-cli jobs wait` prints the job's last state when it stops. It exits 0 when the job succeeds, and 1 when the job fails, was canceled, or the timeout (60 seconds unless you set another) passes first.

### Local configuration & authentication

| You can | Command |
| --- | --- |
| Authenticate and manage stored credentials | `mubit-cli login`, `mubit-cli logout`, `mubit-cli whoami` |
| Inspect and update local CLI settings (`output`, `storage`, `default_region`, `base_url`) | `mubit-cli config list`, `mubit-cli config get <key>`, `mubit-cli config set <key> <value>`, `mubit-cli config unset <key>` |

## Output and scripting

- **Tables by default.** `--json` prints the API's response as JSON, and `--jsonl` prints one JSON object per line. Progress, warnings and errors go to stderr, so stdout stays pipeable.
- **Lists come in pages.** A list command prints its first page. When there are more, a table ends with `Next cursor: <value>`, and `--json` shows it as `next_cursor`. Pass it back with `--cursor <value>`. `--limit <n>` sets the page size. When `--workspace` is passed to `keys ls`, the CLI exhaustively paginates across `next_cursor` to return all matching keys.
- **Destructive commands ask first**, for example `unlearn`, `adapters rollback`, `learnings unapprove`, and `keys revoke`. In a script, pass `--yes`. Without a terminal and without `--yes`, such a command makes no request and exits with code 2.
- **Idempotent mutations.** Pass `--idempotency-key <value>` on mutating requests to supply your own `Idempotency-Key` header.
- **A new key is shown once**, when you create or rotate it. Save it then.

| Flag | Environment variable | What it does |
| --- | --- | --- |
| `--key` | `MUBIT_API_KEY` | The API key (`mbt_<cell>_<key_id>_<secret>`) to use. Prefer the variable: a key on the command line shows up in shell history and process lists. |
| `--base-url` | `MUBIT_BASE_URL` | The API's address. The default is `https://api.mubit.ai`. |
| `--workspace` | `MUBIT_WORKSPACE` | The Workspace scope override for commands that filter by Workspace. |
| `--idempotency-key` | | Caller-supplied `Idempotency-Key` header for mutating requests. |
| `--storage` | `MUBIT_CLI_STORAGE` | Where `login` keeps the key: `keyring` (the default) or `file`. |
| `--json`, `--jsonl` | `MUBIT_CLI_OUTPUT` (`json` or `jsonl`) | The output format. `mubit-cli config set output jsonl` makes JSONL the default. |
| `--yes` | | Skip the confirmation question. |

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | success |
| 1 | unexpected error, or a job that failed, was canceled or timed out under `jobs wait` |
| 2 | usage or policy error: a bad flag or value, HTTP 400 or 422 (`POLICY_REJECTED`), or confirmation required (re-run with `--yes`) |
| 3 | no key, key refused (HTTP 401 `AUTH_INVALID_KEY`), or scope denied (HTTP 403 `AUTH_SCOPE_DENIED`) |
| 4 | not found (HTTP 404) |
| 5 | conflict or fail-closed gate (HTTP 409 `EXAM_GATE_BLOCKED` / `ECONOMICS_GUARD_BLOCKED` / `UNLEARN_REBUILD_IN_PROGRESS`, or HTTP 412) |
| 6 | rate limited (HTTP 429 `RATE_LIMITED`) |
| 7 | server or upstream unavailable (HTTP 503 / 5xx) |

With `--json`, an error also prints a JSON object with `error` and `exit_code` on stderr.

## Related

- **Console:** https://app.mubit.ai
- **SDKs:** `mubit-sdk` (Python / Rust) and `@mubit-ai/sdk` (TypeScript)
