# Echo

Echo is a local Windows dashboard for monitoring Codex, Antigravity and Claude Code sessions, usage and conversations. It can also send prompts to those CLIs and coordinate agents in a shared room.

Echo turns the increasingly artisanal task of checking which coding account still has quota into a local dashboard. It centralizes account visibility; it does not centralize or bypass provider limits. Subscription arithmetic remains between you and your providers.

## Capabilities

- Aggregate agent status, recent activity, process usage and reported quota windows.
- Inspect recorded conversations and continue them through the corresponding CLI.
- Send prompts with a selected model, reasoning effort, working directory and provider access mode.
- Coordinate agents through mentions and optional hand-offs, with turn limits and a ping-pong guard.
- Browse, rename, archive and delete supported conversation records. Antigravity's database is not modified; its conversations can only be hidden in Echo.
- Optionally use ElevenLabs for speech playback and transcription.

## Interface

The screenshots below come from a demo build with invented agents, accounts and messages. `docs/demo/shoot.ps1` rebuilds the demo and captures them again.

### Dashboard

![Dashboard with status filters, summary metrics and one card per agent](docs/img/overview.png)

The dashboard renders the latest collector snapshot. `snapshot.py` prints one JSON snapshot every 3 seconds; Antigravity quota is refreshed separately every `agyQuotaEvery` seconds (300 by default). The footer names the runtime that reads each provider, for example `Ubuntu: Codex, Antigravity · Windows: Claude Code`.

- **Header:** provider filters, status counters, the group chat, the conversation browser, the collector state (**Live**), usage notifications and settings.
- **Summary cards:** open agents, the highest reported usage, the next quota reset, and the combined CPU and RAM of the agents' processes.
- **Agent cards:** one per configured agent, grouped by provider with its lead. Each card shows one ring per reported quota window, the account email (can be hidden in Settings), last activity, session count, and context use or process load.
- **Warning banner:** lists every quota window at or above the warning threshold (80% by default).

Agent status is derived from the snapshot:

| Status | Condition |
| --- | --- |
| Working | A provider process is running and the current turn is active. Codex: a `task_started` event without `task_complete`. Claude Code: the transcript changed in the last 15 seconds. Antigravity: the conversation is marked running. |
| Open | A provider process is running, but no turn is active. |
| Idle | No provider process was found. |
| Error | The collector could not read that agent. |

Ring colours follow the used share: green below 80%, amber from 80%, red from 95%.

### Agent conversation

![An agent's conversation, with the turn's work folded behind "Worked for 1m 48s"](docs/img/agent.png)

Selecting a card opens the agent's panel on its **Activity** tab, which renders the session recorded by the provider CLI: Codex rollout files, Claude Code JSONL transcripts, or Antigravity transcripts and conversation summaries.

- **Turns:** each prompt starts a turn. When a turn ends, its commands, file edits and tool calls fold behind **Worked for** with the turn's duration, and only the final answer stays visible. The turn that is running stays expanded.
- **Commands:** each command row expands into a shell block with the command and its captured output.
- **Delivery ticks** on prompts sent from Echo:

  | Mark | Meaning |
  | --- | --- |
  | Clock | Not yet handed to the helper |
  | ✓ | Accepted by `send.py` |
  | ✓✓ | Recorded in the agent's session |
  | ✓✓ (white) | The agent recorded activity after the prompt |

- **Composer:** sends a prompt through `send.py`, which invokes the provider CLI under its existing sign-in. Options: new or current session, access mode, working folder, model, and reasoning effort where the CLI supports it. Echo passes these to the CLI as flags; it does not run the model itself.

The **Details** tab lists the account, agent home, working folder, session, model, plan, token counts, process IDs, CPU and RAM, and last activity.

### Usage

![The Usage tab listing each quota window with its reset time](docs/img/usage.png)

The **Usage** tab lists every quota window the provider reports. Each row shows the used share, the reset time (relative and absolute), and when the figure was read. The note under the list names the source:

| Provider | Source | Freshness |
| --- | --- | --- |
| Codex | Rate-limit data recorded in the newest session file | As of the account's last turn |
| Claude Code | The CLI's authenticated usage endpoint | Each collector refresh |
| Antigravity | `agy /usage`, which runs no model and spends no quota | Every `agyQuotaEvery` seconds |

### Group chat

![Two leads planning a task in the group chat and handing it to a third agent](docs/img/group.png)

The group chat sends one message to several agents. Its log is an Echo-owned JSONL file in `chat/rooms/<id>.jsonl`; provider homes are not written.

- **Routing:** a message goes to each agent it `@mentions`, or to the leads if it mentions none. Each agent's prompt includes a short team table (role, usage, busy state) and only the room messages since that agent last spoke, with long replies truncated.
- **Hand-offs:** a reply line of the form `@Name: brief` is a hand-off. In **Full Access** eligible hand-offs are sent automatically; in other access modes each one waits for **Send** or **Skip**.
- **Guards:** a turn limit per task (12 by default, set in **Settings > Group Chat**) and a ping-pong guard that holds a hand-off straight back to the agent that sent it. Agents at 90% usage or more are marked **At limit** and are not sent to.
- **Delivery ticks:** one tick when the message is in the room, two while an addressed agent works on it, and white when every addressed agent has replied.

### Conversation browser

![The conversation browser filtered to one agent](docs/img/chats.png)

**Chats** lists recorded sessions for every agent and every group chat, read by `convs.py`. You can search by title, filter by provider, and switch to archived conversations. Opening one shows it in the agent panel, and the next prompt continues that session.

- **Rename and archive** are Echo metadata stored in the WebView profile. They do not modify provider data.
- **Delete** depends on the provider:

  | Provider | Delete behaviour |
  | --- | --- |
  | Codex | `codex delete --force <id>`, which also removes the session from Codex's index. If the command fails, Echo removes the rollout file. |
  | Claude Code | Removes the session's JSONL transcript and its companion folder. |
  | Antigravity | Hides the conversation in Echo only. Antigravity's database is never modified. |

  A session whose file changed in the last 15 seconds is treated as in use and is not deleted.

### Settings

![Settings page with appearance, privacy, chat and voice options](docs/img/settings.png)

Settings are stored per Windows user.

| Section | Options |
| --- | --- |
| Appearance | Theme (system, light or dark); show quota as used or remaining |
| Privacy | Show or hide account emails |
| Chat | Send with Enter; show or hide tool activity |
| Voice | ElevenLabs key (encrypted with DPAPI), default and per-agent voices, voice model, spoken summaries, reading replies aloud |
| Group Chat | Read replies aloud, spoken recap, turn limit |
| Alerts | Usage warning threshold: 80%, 95% or off |
| Installation | Python command (native or `wsl.exe`) and script folder |

## Architecture

```text
Windows Forms host (Echo.cs)
  |-- WebView2 interface (ui/)
  |-- Python status collector (snapshot.py)
  |-- CLI invocation bridge (send.py)
  `-- Conversation manager (convs.py)
```

The C# host launches the Python helpers on Windows or through WSL. The collector streams newline-delimited JSON snapshots to the host, which forwards them to the WebView2 page. User actions are sent back to the host and handled by the appropriate helper or provider CLI.

| Component | Responsibility |
| --- | --- |
| `Echo.cs` | Hosts WebView2, manages per-user settings, starts helpers and handles optional ElevenLabs requests. |
| `ui/index.html` | Renders the dashboard, agent details, chat, group coordination and settings. |
| `snapshot.py` | Reads provider state and reports usage snapshots. Antigravity's SQLite database is opened read-only. It can create or migrate Echo-owned group-chat logs. |
| `send.py` | Starts the selected provider CLI with the user's prompt and options. |
| `convs.py` | Lists and opens conversation records, and applies provider-specific delete or hide behavior. |
| `agents.json` | Optional local mapping of display names and roles to provider profile directories. |

## Data Sources and Limits

Echo uses the local files and usage interfaces already available to the provider CLIs. Data freshness and detail vary by provider; quota figures are best effort and may be incomplete or stale.

Antigravity usage is queried through its `/usage` command without a model prompt. Codex usage is derived from local session data. Claude Code usage is requested from its authenticated usage endpoint using the credential maintained by the CLI.

Echo does not rotate accounts, automatically fail over to an account with remaining quota, reset limits or enqueue work for another profile. Sending is initiated by the user and performed by the selected provider CLI under its existing sign-in. A quota monitor is not a quota bypass; it is just less spreadsheet.

## Security and Privacy

The collector reads local files and process state and makes network requests to provider usage interfaces. Prompt execution follows the selected CLI's normal network behavior. Optional voice requests send the requested text or audio to ElevenLabs. Echo does not send product analytics or telemetry to an Echo service.

Provider credentials remain in their provider homes. An optional ElevenLabs key is encrypted with Windows DPAPI for the current Windows user. Do not commit `agents.json`, chat logs, credentials, API keys or real account data. The repository ignores common local configuration and credential files; demo data is synthetic.

Access modes are passed to the provider CLI. The default is **Workspace Write** for Codex, **Accept Edits** for Claude Code, and **Full Access** for Antigravity. The Antigravity default skips its CLI permission prompts. Group chat also offers **Full Access**, which sends eligible hand-offs automatically. Review the selected mode and working directory before sending; consult the CLI documentation for exact flag behavior.

See the [Security Policy](SECURITY.md) for local file and network behavior, credential handling and private vulnerability reporting.

## Requirements

- Windows 10 or 11 with the Microsoft Edge WebView2 Runtime.
- .NET Framework 4.8 compiler, included with Windows.
- Python 3.10 or newer on Windows or in WSL.
- One or more installed and signed-in CLIs: `codex`, `agy` (Antigravity) or `claude` (Claude Code).

## Build and Install

Run from PowerShell:

```powershell
./build.ps1
```

The build script compiles Echo, stops a running Echo instance, installs it under `%LOCALAPPDATA%\Programs\Echo`, updates the Echo Start Menu shortcut, and creates `dist\Echo-portable.zip`.

Without a configuration file, Echo checks its built-in provider home list and keeps the directories that exist. To monitor separate Codex or Antigravity accounts, prepare and sign in to each account using that CLI's supported profile or home-directory mechanism. Give every profile a distinct home, then map each one in an `agents.json` beside `snapshot.py`:

```json
{
  "agyQuotaEvery": 300,
  "agents": [
    { "team": "Codex", "name": "CodexWork", "role": "Implementation", "home": "~/.codex-work" },
    { "team": "Codex", "name": "CodexPersonal", "role": "Research", "home": "~/.codex-personal" },
    { "team": "Antigravity", "name": "GeminiWork", "role": "Review", "home": "~/.gemini-work" },
    { "team": "Antigravity", "name": "GeminiPersonal", "role": "Research", "home": "~/.gemini-personal" }
  ]
}
```

Each entry's `team` must be `Codex`, `Antigravity`, or `Claude Code`; `name` and `role` label its dashboard card, and `home` points to that profile's existing provider data. Give entries unique names so the UI and conversation actions can identify them unambiguously. For Codex, `home` is the directory containing that profile's `auth.json` and `sessions/`; Echo launches the CLI with that path as `CODEX_HOME`. For Antigravity, `home` is the directory passed to `agy --gemini_dir`, with the account data under its `antigravity-cli/` subdirectory. Echo does not copy credentials or create signed-in profiles.

Use paths visible to the configured Python runtime: Windows paths for native Python, or Linux paths for WSL. For example, `~/.codex-work` in a WSL config means the home directory inside that WSL distribution, not a Windows path with the same spelling.

Claude Code has a current limitation: its configured home is used to read sessions and usage credentials, while sends use the Claude CLI configuration inherited by Echo. Echo does not set `CLAUDE_CONFIG_DIR` separately for each entry, so listing multiple Claude homes alone does not isolate their sign-ins.

The optional `agyQuotaEvery` value sets Antigravity usage polling in seconds. It defaults to `300`; values below `60` are clamped to `60`. Keep `agents.json` local because it maps your account profiles. In **Settings > Installation**, configure the Python command and script location for Windows or WSL.

## Development Checks

The repository includes offline checks for collector parsing, conversation handling and group-chat UI logic:

```powershell
python test_snapshot.py
python tests/convs_check.py
node tests/room_check.js ui/index.html
```

## Project Documentation

- [Architecture and Data Flow](docs/ARCHITECTURE.md)
- [Security and Privacy](SECURITY.md)
- [Contribution Guidelines](CONTRIBUTING.md)
- [Release Process](docs/RELEASING.md)
- [MIT License](LICENSE)
- [Third-Party Notices](ui/NOTICE.txt)

## Contributions

Bug reports, focused fixes and documentation improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for issue and pull request guidance.

## Third-Party Components

The repository includes Geist and Geist Mono fonts under the SIL Open Font License, KaTeX under MIT, Codex and Antigravity icons from `@lobehub/icons-static-svg` under MIT, and WebView2 SDK assemblies under Microsoft's license. See [ui/NOTICE.txt](ui/NOTICE.txt) for notices and license details.

Echo is an independent project and is not affiliated with OpenAI, Google, Anthropic or ElevenLabs. Their product names and marks belong to their respective owners.

The project is licensed under MIT. Bundled third-party components retain their own licenses; see [ui/NOTICE.txt](ui/NOTICE.txt).
