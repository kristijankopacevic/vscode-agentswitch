# AgentSwitch

**Manage Codex and Claude Code accounts from one VS Code extension.**

Save account profiles, switch the account used by your extension and CLI, and see
usage for both tools in your status bar. Open one dashboard for saved accounts,
usage by project, switch history, and Claude's locally recorded cost total.

[Download a VSIX](https://github.com/kristijankopacevic/vscode-agentswitch/releases) ·
[Design and limitations](docs/design.md) ·
[Report an issue](https://github.com/kristijankopacevic/vscode-agentswitch/issues)

## See the active account at a glance

An illustrative status bar display using example account labels and values.

```text
Codex: Work · 5h ~4k tok · 83% left · 7d ~340k tok · 58% left
Claude: Personal · 5h ~8k tok · 7d ~120k tok
```

Click either tool to switch accounts. Use **AgentSwitch: Show All Accounts** to
see both tools together, or **AgentSwitch: Show Usage Dashboard** for the full view.

| Data | What it means |
|---|---|
| Codex percentage remaining | Latest rate-limit value recorded by Codex locally |
| Codex token counts beside each window | Rolling estimates from recent Codex sessions |
| Claude 5h and 7d token counts | Rolling estimates from local transcript usage |
| Claude cost | Total from Claude's local stats cache, when available |
| Codex cost | Currently unavailable |

Usage attribution starts when AgentSwitch is installed. Earlier usage appears as
unattributed. Local data can lag behind a running session. See the
[design](docs/design.md) for collection and attribution details.

## Install and switch your first account

Use **VS Code 1.90 or newer** on Windows or Linux, with Codex or Claude Code already
installed. Node 20 or newer is required for development. macOS is unsupported.

1. Download the `.vsix` from [Releases](https://github.com/kristijankopacevic/vscode-agentswitch/releases).
   If a packaged release is unavailable, build from source using the commands below.
2. In VS Code, open Extensions, choose **… → Install from VSIX**, and select the file.
   Run **Developer: Reload Window** after installation.
3. Run **AgentSwitch: Switch Account**, select a tool, then **Add current account…**
   to save your existing sign-in. If you have not signed in, run **AgentSwitch: Log In**.
4. Run **AgentSwitch: Add Another Account** for the guided save, logout, login, and
   save flow. Complete the login in the terminal before choosing **Save account**.
5. Finish active work and close running CLI sessions for that tool. Select your
   saved account, reload VS Code, and start a fresh CLI session to use the switch.

The extension launches each tool's normal login command and asks when you are ready
to save. It cannot automatically detect that login completed. Codex login currently
locates its CLI inside the installed OpenAI ChatGPT extension. Claude login uses
`claude auth login` from your PATH.

## Commands

Open the Command Palette and type `AgentSwitch`.

| Command | Action |
|---|---|
| **AgentSwitch: Switch Account** | Choose a tool and switch, save, or remove a profile |
| **AgentSwitch: Show All Accounts** | Browse saved profiles for both tools and switch directly |
| **AgentSwitch: Show Usage Dashboard** | View usage, account actions, project totals, and switch history |
| **AgentSwitch: Log In** | Launch the selected tool's login in a terminal |
| **AgentSwitch: Log Out** | Launch logout, with a warning for an unsaved account |
| **AgentSwitch: Add Another Account** | Save the current account and guide a new sign-in |

Imported profiles from `dondakeltd.vscode-codex-switcher` retain account identities.
Each needs one sign-in because saved credentials cannot be read across extensions.
When saving a signed-in account, AgentSwitch can attach it to a profile marked as
needing sign-in.

## Credential handling

Saved account snapshots use VS Code's SecretStorage. Applying a profile writes the
active credentials to the files that the tools normally use on Windows and Linux.

| Tool | Active credential file | Switching behavior |
|---|---|---|
| Codex | `~/.codex/auth.json` | Replace with the selected snapshot |
| Claude Code | `~/.claude/.credentials.json` | Update `claudeAiOauth` and `organizationUuid`, preserving other fields including `mcpOAuth` |

Running clients can cache credentials and overwrite a switch, which is why the
restart step matters. Use one account switcher per tool to avoid competing writes.
Only save accounts you are authorized to use. Treat saved snapshots and the active
credential files as sensitive, and keep them out of issues and screen recordings.

The repository includes a CI check for token-shaped strings. For implementation
details, read [the vault and storage design](docs/design.md).

## Troubleshooting and current limits

| Symptom | Next step |
|---|---|
| Commands or status bar items are missing | Reload VS Code after installing the current VSIX |
| Add account does nothing useful | Finish the tool's normal login, then save the current account |
| An imported profile says it needs sign-in | Sign in and attach that live account to the imported profile |
| The old account returns after switching | Close existing CLI sessions, switch again, and reload VS Code |
| Codex CLI cannot be found | Check that the OpenAI ChatGPT extension is installed, then consult the platform section in `docs/design.md` |
| No usage or rate-limit value yet | Run a session and allow local usage data to update |

Windows and Linux paths are covered by unit tests, with CI configured for both
platforms. The Linux Codex binary folder candidates still need validation against a
real installation. macOS requires additional credential support. Login completion
and duplicate underlying accounts are not automatically detected.

The logic layer has unit tests. Interactive VS Code UI validation is still pending,
including the status bar, account picker, dashboard, and launched login terminals.
Version 0.4.4 is the current source version.

## Build and contribute

Clone this repository and use the existing lock file.

```sh
npm ci
npm run typecheck
npm run lint
npm test
npm run check:no-secrets
npm run build
npm run package
```

`npm run package` performs its checks and produces a VSIX for local installation.
See [docs/design.md](docs/design.md) before changing credential storage or usage
attribution. When reporting a bug, include the OS, VS Code version, extension
version, and reproduction steps with account details and tokens removed.

## Release history

<details>
<summary>Changes through v0.4.4</summary>

> **v0.3 → v0.4:** four real defects, found from a report of "can't log in, add, or
> delete accounts":
> 1. `captureLive()` threw uncaught on a missing/empty/invalid credential file, so "Add
>    current account" silently did nothing if you weren't signed in yet. Fixed with
>    `captureLiveSafe()`, used everywhere a command reads the live file, plus every
>    command is now wrapped so a thrown error becomes a visible message instead of
>    vanishing.
> 2. Profiles imported from `codex-switcher` had no saved credentials and **no path
>    ever existed to fill them in** — "Add current account" always created a
>    duplicate. Fixed: it now offers to attach to a needs-sign-in profile first.
> 3. **There was no login or logout anywhere in the extension.** Three new commands —
>    `AgentSwitch: Log In`, `Log Out`, `Add Another Account` — launch the real
>    `claude auth login/logout` or `codex login/logout` in a visible terminal (Codex's
>    CLI isn't on PATH; it's resolved from inside the installed ChatGPT extension).
> 4. Removing a profile left a dangling "active" pointer at a deleted id, and had no
>    confirmation. Both fixed — removal now clears that pointer and asks first.
>
> Separately: three old version folders sat on disk without ever being registered in
> VS Code's extension manifest, so **no status bar items and no commands existed at
> all** for a while — that's most of why things looked unreachable rather than broken.
> Reload the window after installing to make sure a fresh version actually loads.
>
> **v0.4 → v0.4.1:** the Codex login/logout command itself was broken — it sent
> `"<path>\codex.exe" login` straight into the integrated terminal, which is a
> PowerShell parser error (`Unexpected token 'login'`) because a quoted path used as a
> command needs the `&` call operator in front of it. Fixed: the command now reads
> `& "<path>\codex.exe" login`, and the terminal AgentSwitch opens is pinned to
> `powershell.exe` explicitly so this doesn't depend on whatever shell happens to be
> your default profile. Claude's login was unaffected (`claude auth login` is a bare
> command, no quoting involved).
>
> **v0.4.3 → v0.4.4:** added Linux support — Windows was the only platform this ran on
> before. `resolveCodexBinary()` now matches the Codex extension's `linux-x64` folder
> instead of only `win32-x64`, `buildAuthCommand()` no longer emits PowerShell's `&`
> call operator outside `win32` (bash/zsh/sh/fish all run a quoted path directly and
> treat a leading `&` as "background this job," so the old command would have hit the
> same class of parser error the v0.4.1 fix addressed on Windows, just in a different
> shell), and the `codex-switcher` migration now also checks Linux's
> `~/.config/Code/User/globalStorage` layout, not only Windows'
> `%APPDATA%\Code\User\globalStorage`. `ClaudeVault`/`CodexVault` needed no changes —
> both already read a plain dotfile on Linux, same as Windows. One honest caveat: the
> exact folder name Codex's bin sits under on Linux (`linux-x86_64` vs `linux-x64`) is
> an educated guess, not verified against a real install — if "AgentSwitch: Log In"
> can't find the Codex CLI on your machine, that's most likely why; see
> `docs/design.md`'s platform-support section for how to fix it. CI now runs the full
> suite on both `windows-latest` and `ubuntu-latest`. macOS is still not attempted —
> that needs Keychain support in `ClaudeVault` too, not just a path fix.
>
> **v0.4.1 → v0.4.2:** "Switch Account" could fail with `Cannot read properties of
> undefined (reading 'windowMinutes')`. Cause: through v0.2, the same globalState key
> held Codex's rate limit as one bare object; v0.3 changed the shape to
> `{primary, secondary}` without migrating or validating old data, so a machine that
> had used an earlier version kept a stale legacy value with no `primary`/`secondary`
> fields at all — reading them off it gives `undefined`, not `null`, and the formatter
> crashed on the first one it touched. Fixed: `getCodexRateLimits()` now validates each
> field's shape independently and treats anything malformed as "no data yet" rather
> than crashing.
>
> **v0.4.2 → v0.4.3:** Codex's status bar entry only ever showed percent-remaining,
> never how many tokens that came from — Claude's entry showed tokens but no
> percentage. Added a Codex-side rolling token estimate (same rolling-buffer approach
> already used for Claude's estimate, just mirrored for Codex's own events) so Codex's
> status bar line now reads "5h ~4k tok · 83% left · 7d ~340k tok · 58% left": exact
> percentage from Codex's own data, tokens estimated from recent sessions.
>
> **v0.2 → v0.3:** the status bar now shows both of Codex's rate-limit windows (5h
> and weekly, as exact "% left") and both of Claude's (5h and 7d, as estimated token
> counts — Claude has no exact feed, so it's tokens, never a fabricated percentage).
> The usage dashboard is now interactive: it lists every saved account, not just ones
> with recorded usage, and each gets a **Switch** button that switches directly from
> the panel via the same code path the status bar's picker uses.
>
> **v0.1 → v0.2:** `activationEvents` was empty in v0.1, so the extension never
> activated on its own and the status bar items never appeared. Fixed with
> `onStartupFinished`. Also added a third status bar item and an all-accounts view
> across both tools, and active-account markers in every picker.

</details>

## License

MIT. See [LICENSE](LICENSE).
