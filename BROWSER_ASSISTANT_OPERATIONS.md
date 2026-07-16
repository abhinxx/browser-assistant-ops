# Personal Browser Assistant Operations Guide

This runbook explains how to operate [`psyb0t/docker-stealthy-auto-browse`](https://github.com/psyb0t/docker-stealthy-auto-browse) as the browser backend for a personal AI assistant. It covers when to use the browser at all, secure setup, lifecycle management, Cursor MCP configuration, HTTP tool calls, page inspection, interaction, authentication, screenshots, persistence, failure recovery, and shutdown.

Canonical upstream references (in the stealthy-auto-browse repo):

- Repository: <https://github.com/psyb0t/docker-stealthy-auto-browse>
- API reference: `docs/api.md`
- Configuration: `docs/configuration.md`
- Script mode: `docs/script-mode.md`
- Cluster mode: `docs/cluster-mode.md`

## 0. Mandatory agent execution contract

This section controls routine browser execution. The rest of the document is the detailed reference.

### Execution objective

Complete the requested browser task with the fewest state-changing operations, round trips, approval prompts, and user interruptions that remain safe and verifiable.

Do not narrate routine planning or every tool call. Work silently until:

- The task is complete.
- A user decision is genuinely required.
- Authentication must be completed manually.
- A consequential action is ambiguous.
- Logs reveal a blocker the user must resolve.

### Routine preflight

For an ordinary browser task:

1. Read this runbook when starting a fresh agent session.
2. Check `http://127.0.0.1:8080/health`.
3. List existing tabs once.
4. Reuse a matching tab or create a new tab without disturbing unrelated user tabs.
5. Execute using one batched request or one persistent client process where practical.
6. Validate the exact requested result.
7. Report without dumping internal operational narration.

Do not inspect random workspace files, terminal history, or repository source during routine browsing.

### Source-code reading policy

Reading the entire cloned repository is **not** a mandatory browser-task step. It adds latency and distraction regardless of model context size.

The operations guide and API reference are the contract for routine use.

Read repository source only when:

- An action behaves differently from the documented API.
- A request fails or hangs and logs do not explain it.
- Implementing or debugging the browser service itself.
- Verifying a security property that the public interface cannot prove.

When source inspection is needed, read only the relevant handler and every caller of the function being diagnosed. Do not broadly explore the repository.

### Transport selection includes approval cost

Do not choose MCP merely because it is available.

Use the lowest-friction transport already approved for the task:

- Use MCP when its tools are already allowed and typed responses reduce work.
- Use one direct HTTP request for a trivial command.
- Use one persistent Python process for loops, bulk extraction, ranking, or multiple dependent HTTP calls.
- Use `run_script` when actions fit one atomic sequence.
- Use VNC only for manual authentication or browser-chrome interaction.

Do not bypass Cursor security controls. If a transport requires approval for every harmless read and another approved transport performs the same work safely, choose the lower-interruption transport.

### Research vs browse ladder

The stealth browser is a **verifier and actuator**, not a search engine. For research, comparison, pricing, docs, or “how does X work” tasks, climb this ladder and stop at the first rung that answers the question:

1. **Web search / Exa (or similar)** — map the topic, find candidate URLs, surface existing write-ups and repos.
2. **Doc/API fetch or direct HTTP** — read known docs, READMEs, and public JSON endpoints (`curl`, Exa fetch, `urllib`). Prefer this over opening a tab.
3. **Stealth browser** — only to verify decision-critical **live** state: interactive SPAs, live fares, “is this product real or a landing page?”, layout/UX the user would see, login-gated pages after VNC auth.

Default budget for a research question: **0–2 browser hops**. Do not browse eight aggregator UIs when search + one API/doc fetch would decide the answer.

| Need | Prefer | Avoid as first move |
|------|--------|---------------------|
| Learn / find URLs | Search, Exa | Stealth navigation |
| Static docs, GitHub README | Fetch / raw HTTP | Full page browse |
| Public JSON API | `curl` / persistent Python | Screenshot or `get_text` |
| Live prices, vapor check, UX | One stealth tab + `get_text` / narrow `eval` | Parallel agents on the same browser |
| Layout / “what the user sees” | Stealth + optional small screenshot | Treating crawl markdown as visual truth |

Treat aggregator “from $X” teaser fares as unverified until one live check confirms the number that changes the recommendation.

### Parallel agents and the browser lock

For large or vague tasks, parallelize **information gathering**, not the browser:

- Spin independent subagents on Exa / web search / HTTP for disjoint slices (docs vs competitors vs prices).
- Give **one** agent ownership of the stealth container. The API has a single request lock and one active-page pointer; concurrent controllers fight over tabs and queue behind each other.
- After synthesis, list the 1–3 claims that still need human-view or live proof, then run **one** stealth verification pass.

Do not start every vague task with “always open the browser so we see what the user sees.” Use vision/live UI only when the deliverable depends on it.

### MCP and HTTP payloads are different

Never carry MCP argument structure into the raw HTTP API.

MCP generic `browser_action` nests action parameters:

```json
{
  "action": "click",
  "params": {
    "selector": "button#submit"
  }
}
```

The HTTP API places parameters at the root:

```json
{
  "action": "click",
  "selector": "button#submit"
}
```

This HTTP payload is wrong:

```json
{
  "action": "click",
  "params": {
    "selector": "button#submit"
  }
}
```

Likewise:

- MCP tool name: `eval_js`
- HTTP action name: `eval`

Do not send `eval_js` as an HTTP action.

Use this tested persistent-client shape:

```python
import json
import urllib.request

API = "http://127.0.0.1:8080/"

def post(action: str, **params):
    payload = {"action": action, **params}
    request = urllib.request.Request(
        API,
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(request, timeout=15) as response:
        result = json.load(response)
    if not result.get("success"):
        raise RuntimeError(result.get("error", f"{action} failed"))
    return result["data"]
```

### Tool-call budget

Estimate the minimum interaction sequence before starting.

For a read-only research task that truly needs the browser, a normal budget is:

- Prefer search/fetch first (see Research vs browse ladder); skip the browser if those suffice.
- One health/tab preflight.
- One navigation and extraction batch.
- One product/detail verification batch if a claim is still unresolved.
- No screenshot unless text and DOM inspection are insufficient.

For reading several conversations:

- Snapshot the unread list once before opening any chat.
- Rank candidates from names, timestamps, unread counts, and snippets.
- Open only the strongest candidates needed for the requested result.
- Validate that the active conversation header matches the intended target.
- Extract only the active conversation pane.

Do not click every possible candidate “just in case.”

### Screenshot policy

A screenshot is not a default verification step.

Do not take a screenshot when `get_text`, a narrow `eval`, the URL, or an element state proves the result.

Take a screenshot only when:

- Visual layout, images, canvas, or styling matters.
- A browser-chrome permission prompt must be inspected.
- DOM inspection and text disagree.
- The user explicitly asks for visual evidence.

After login, screenshots can expose private chats, account data, and notifications. Avoid them unless required, resize them, and delete them when finished.

Do not call the screenshot MCP tool merely to double-check a state already established by structured data.

### Wait and validation policy

Never use fixed `sleep(2)` after a click when a state condition can be checked.

After every state-changing operation, validate the intended state:

- A tab switch: active tab URL/index matches.
- A chat click: active chat header matches the intended contact.
- Navigation: URL or page title matches.
- Form fill: the intended field contains the expected non-secret value.
- Send: the exact new outgoing message appears and the composer is empty.

Do not treat top-level `"success": true` as proof that the desired UI state changed. It proves only that the API action returned without an API-level error.

### Error and log policy

Do not keep guessing after an unexpected result.

At the first occurrence of any of these conditions, stop the current strategy and inspect logs:

- Timeout.
- Null or empty result where content was expected.
- The active page or chat did not change.
- Repeated output from different targets.
- A selector supposedly succeeded but the expected state is absent.
- A queued request takes longer than five seconds without an expected long wait.

Check:

```bash
docker logs --since 5m browser
```

Then form one evidence-based correction. Do not stack retries and speculative selectors.

Do not check Docker logs after every successful action; that creates noise. Logs are mandatory on the first unexplained anomaly and for post-task audits.

### User authorization is not duplicated

An explicit user instruction containing the target and action is authorization for that exact action.

Examples:

- “Send this recommendation to James on WhatsApp” authorizes sending that unambiguous recommendation to James.
- “Buy this exact item for €599 and deliver it to my saved address” authorizes that exact purchase if the price and destination have not changed.

Do not ask for a second confirmation merely because the action is consequential when the current user instruction already explicitly and unambiguously authorizes it.

Ask a focused question only when:

- Recipient or account is ambiguous.
- Message content is inferred rather than supplied or clearly referenced.
- Price, destination, quantity, or terms materially changed.
- The requested action would affect more targets than stated.
- The user asked to draft or prepare, not execute.

### Completion standard

Do not claim completion from partial data.

Before reporting:

- Every selected result was actually inspected.
- Date, rating, review-count, price, and delivery constraints were verified from current page state when relevant.
- Any excluded candidate was excluded by an explicit criterion.
- Failures and missing data are stated.
- No action is reported as sent, purchased, uploaded, or deleted without evidence of that resulting state.

### Observed failure patterns to avoid

These mistakes occurred in prior agent runs and are prohibited:

1. Calling multiple MCP tools after the user explicitly requested a non-interrupting direct-API workflow.
2. Taking a screenshot after `get_text` already established the state.
3. Navigating the Amazon tab to WhatsApp instead of preserving Amazon and switching to a separate WhatsApp tab.
4. Asking “Send it?” after the user had already said “send this to James.”
5. Copying MCP `params` nesting into raw HTTP payloads.
6. Sending MCP tool name `eval_js` as HTTP action `eval_js` instead of `eval`.
7. Checking only API success rather than verifying the active chat or page changed.
8. Reading the same active conversation repeatedly while assuming different click targets opened.
9. Using fixed two-second sleeps for every chat.
10. Continuing with speculative selectors after the first timeout instead of reading Docker logs.
11. Inspecting unrelated workspace scripts during a browser task.
12. Selecting “top” results before all claimed candidates were inspected.
13. Reporting successful completion from a script that exited with a timeout.
14. Using a selector such as `div.message-out` that can match old content as proof a new message was sent.
15. Using the stealth browser as the first research tool instead of search/doc fetch, then taking screenshots “to be sure.”
16. Launching multiple agents against the same browser container and treating interleaved tab state as independent sessions.

The correct response to an unexpected result is: validate state, inspect logs once, correct the root cause, and continue with the minimum necessary calls.

## 1. Mental model

The container provides four interfaces:

- `http://127.0.0.1:8080/` — JSON HTTP API for browser commands.
- `http://127.0.0.1:8080/mcp/` — Streamable HTTP MCP endpoint for AI clients such as Cursor.
- `http://127.0.0.1:5900/` — noVNC viewer for watching and manually controlling the browser.
- `/userdata` — the browser profile containing cookies, sessions, local storage, extensions, permissions, and fingerprint state.

The container runs:

- Camoufox, a Firefox-derived browser without Chrome DevTools Protocol.
- Playwright for DOM-level navigation and selectors.
- PyAutoGUI for real OS-level mouse and keyboard input.
- Xvfb and Openbox for a full graphical desktop.
- noVNC for human observation and intervention.
- FastAPI and FastMCP for HTTP and MCP control.

The AI assistant is the planner. This container is the browser and actuator.

## 2. Audit your install

Before using real accounts, inspect the running container:

```bash
docker ps --filter name=browser
docker port browser
docker inspect browser --format '{{json .HostConfig.PortBindings}}'
docker inspect browser --format '{{json .Mounts}}'
docker inspect browser --format '{{json .HostConfig.RestartPolicy}}'
```

Reject or recreate the install if any of these are true for credential use:

- API or VNC published on `0.0.0.0` (reachable from the LAN) instead of `127.0.0.1`
- No `/userdata` mount (profile dies on `docker rm`)
- Restart policy `no` when you expect the assistant after reboot
- No `AUTH_TOKEN` while anything other than the local user can reach port `8080`

A bind to all interfaces with no auth and no volume is fine only for throwaway local testing.

## 3. Security rules

### Mandatory defaults

1. Bind API and VNC ports to `127.0.0.1`.
2. Never expose port `5900` publicly.
3. Use `AUTH_TOKEN` if anything except the local user can reach port `8080`.
4. Mount `/userdata` if sessions must survive container replacement.
5. Treat `/userdata` as a credential store because it contains live session cookies.
6. Pin a reviewed image digest instead of relying indefinitely on the mutable `latest` tag.
7. Do not mount the Docker socket.
8. Do not run the container with `--privileged`.
9. Do not retain screenshots, recordings, cookies, or logs longer than needed.
10. Require authorization for consequential actions; an explicit current command counts, so do not ask twice.

### Consequential actions requiring confirmation

The assistant may navigate, search, read pages, compare products, and prepare forms without repeated confirmation.

Require authorization for:

- Sending a message, email, comment, or post.
- Submitting a form that changes external state.
- Purchasing, ordering, booking, bidding, subscribing, or paying.
- Uploading a file.
- Deleting data or closing an account.
- Changing account, privacy, security, or payment settings.
- Accepting a legal agreement.
- Sharing personal or confidential information.

An explicit current user command with the exact action, target, and material values counts as authorization; do not ask twice. If the instruction is ambiguous or material values changed, the confirmation should state the exact action, target, and values. Example:

> Ready to send “I will arrive at 18:00” to Alice on WhatsApp. Send it?

### Credentials: current safe policy

Do **not** ask the user to paste passwords, recovery codes, session cookies, API keys, or payment details into chat.

The current server logs action parameters. Its key-based redactor masks fields named `password`, `token`, `secret`, and similar names, but browser input actions use generic parameter names:

- `fill` sends the secret under `value`.
- `type` and `system_type` send it under `text`.

Those names are not currently redacted. A password sent through these actions can therefore appear in Docker logs. Chat text and tool arguments can also remain in agent transcripts.

Safe login procedure:

1. The assistant navigates to the legitimate login page.
2. The assistant verifies the origin and takes no screenshot containing secrets.
3. The assistant asks the user to authenticate through noVNC or a password manager.
4. The user enters the password and MFA directly into the browser.
5. The assistant waits for a post-login URL or element.
6. The assistant resumes without reading, exporting, or logging cookies.

It is acceptable to ask:

> WhatsApp is showing its QR code. Please scan it in the VNC window and tell me when complete.

It is not acceptable to ask:

> Send me your WhatsApp password or session cookie.

Before allowing automated secret entry, implement all of the following:

- Action-aware log redaction for `fill.value`, `type.text`, and `system_type.text`.
- A secret transport that does not store values in chat, shell history, process arguments, or tool transcripts.
- A policy preventing screenshots while a secret is visible.
- Tests proving secrets do not appear in Docker logs or client traces.

## 4. Install or update

Docker Desktop must be running.

### Pull a published image

```bash
docker pull psyb0t/stealthy-auto-browse:latest
docker image inspect \
  --format='{{index .RepoDigests 0}}' \
  psyb0t/stealthy-auto-browse:latest
```

Review the release and record the returned `image@sha256:...` value. Use that digest in the final `docker run`.

### Build the cloned source locally

```bash
docker build \
  -t stealthy-auto-browse:local \
  /path/to/docker-stealthy-auto-browse
```

Use a local build when testing code changes. Use a pinned published digest for repeatable personal-assistant operation.

## 5. Secure first-time bootstrap

Choose a timezone matching the browser's public IP location. A timezone/IP mismatch weakens fingerprint consistency.

Create a local configuration directory and token file:

```bash
mkdir -p "$HOME/.config/stealth-browser"
umask 077
printf 'AUTH_TOKEN=%s\n' "$(openssl rand -hex 32)" \
  > "$HOME/.config/stealth-browser/browser.env"
chmod 600 "$HOME/.config/stealth-browser/browser.env"
```

Create persistent storage:

```bash
docker volume create browser-profile
mkdir -p "$HOME/.local/share/stealth-browser/recordings"
```

Start the browser. Replace `IMAGE@sha256:...` with the digest reviewed above:

```bash
docker run -d \
  --name browser \
  --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -p 127.0.0.1:5900:5900 \
  --env-file "$HOME/.config/stealth-browser/browser.env" \
  -e TZ=Europe/Berlin \
  -v browser-profile:/userdata \
  -v "$HOME/.local/share/stealth-browser/recordings:/recordings" \
  IMAGE@sha256:...
```

`Europe/Berlin` is only an example. Match the actual network location.

### Preserve an existing unmounted profile before recreation

If the current container has sessions worth preserving, copy the profile before removing it:

```bash
docker stop browser
mkdir -p "$HOME/.local/share/stealth-browser/profile-migration"
docker cp \
  browser:/userdata/. \
  "$HOME/.local/share/stealth-browser/profile-migration/"
```

Do not remove the old container until the copied data has been inspected. A live browser profile can contain sensitive cookies.

To import the copy into the named volume:

```bash
docker volume create browser-profile
docker run --rm \
  -v browser-profile:/destination \
  -v "$HOME/.local/share/stealth-browser/profile-migration:/source:ro" \
  alpine:latest \
  sh -c 'cp -a /source/. /destination/'
```

Keep the stopped old container until the new browser starts with the expected profile. Then remove the old container and securely delete the migration copy.

For a clean setup with no sessions to preserve:

```bash
docker stop browser
docker rm browser
```

Then run the secure bootstrap command.

## 6. Start, verify, inspect, and stop

### Start an existing container

```bash
docker start browser
```

### Wait until ready

```bash
for attempt in {1..30}; do
  if curl -fsS --max-time 2 http://127.0.0.1:8080/health; then
    break
  fi
  sleep 1
done
```

Expected output:

```text
ok
```

### Inspect status and ports

```bash
docker ps --filter name=browser
docker port browser
docker inspect browser \
  --format '{{json .Mounts}}'
docker inspect browser \
  --format '{{json .HostConfig.RestartPolicy}}'
```

### Watch logs

```bash
docker logs --follow browser
```

Logs can contain URLs, selectors, typed non-secret text, and currently unredacted input values. Handle them as sensitive data.

### Open the live browser

```text
http://127.0.0.1:5900/
```

The explicit page is:

```text
http://127.0.0.1:5900/vnc.html?autoconnect=true&resize=scale
```

### Restart

```bash
docker restart browser
```

A restart preserves the container writable layer and mounted profile. A remove/recreate preserves sessions only when `/userdata` is mounted.

### Graceful stop

```bash
docker stop browser
```

### Remove the container

```bash
docker rm browser
```

Removing the container does not remove the named `browser-profile` volume.

### Permanently destroy browser identity and sessions

This is irreversible:

```bash
docker stop browser
docker rm browser
docker volume rm browser-profile
rm -rf "$HOME/.local/share/stealth-browser/recordings"
```

## 7. Cursor MCP configuration

Cursor should use MCP for normal agent operation. MCP avoids shell process startup, JSON quoting, and manual response parsing.

Global configuration:

```text
~/.cursor/mcp.json
```

Without API authentication:

```json
{
  "mcpServers": {
    "stealthy-auto-browse": {
      "url": "http://127.0.0.1:8080/mcp/"
    }
  }
}
```

With `AUTH_TOKEN`:

```json
{
  "mcpServers": {
    "stealthy-auto-browse": {
      "url": "http://127.0.0.1:8080/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:STEALTH_BROWSER_TOKEN}"
      }
    }
  }
}
```

Do not hardcode the token in `mcp.json`. Cursor must be started with `STEALTH_BROWSER_TOKEN` available in its environment.

On macOS, a Cursor process already launched from Finder usually does not inherit variables exported later in a terminal. Quit Cursor, then launch it from a shell containing the token:

```bash
export STEALTH_BROWSER_TOKEN="$(
  awk -F= '$1=="AUTH_TOKEN"{print $2}' \
    "$HOME/.config/stealth-browser/browser.env"
)"
"/Applications/Cursor.app/Contents/MacOS/Cursor"
```

Unset the shell variable after Cursor starts if that terminal will remain in use:

```bash
unset STEALTH_BROWSER_TOKEN
```

After changing MCP configuration:

1. Open Cursor's Customize or MCP panel.
2. Refresh or toggle the server.
3. Start a new chat if the current chat does not show the new tools.
4. Check **Output → MCP Logs** if connection fails.

Suggested assistant instruction:

```text
Research with search/Exa/HTTP first; use stealthy-auto-browse only to act or to verify live UI state.
One controller owns the browser; parallel agents must not share it.
Read page text before taking screenshots.
Prefer selectors and conditional waits.
Use desktop screenshots only for browser chrome or native prompts.
Require authorization for external side effects; do not duplicate an explicit user instruction.
Never request or expose passwords, cookies, payment data, or recovery codes.
```

## 8. Choosing the control method

### Use the lowest-friction approved transport

Use:

- Web search / Exa / doc fetch when the task is research and no live UI is required.
- Direct HTTP to the browser API (or any public JSON API) when a command is simple or MCP would create repeated approvals.
- MCP when named browser tools are already allowed and typed responses save parsing.
- Persistent Python when the task needs loops, bulk extraction, ranking, or several HTTP calls.
- `run_script` when dependent browser operations fit one atomic request.

The transport is an implementation detail. Do not disturb the user with repeated approvals when an already-approved equivalent is available. Do not open the stealth browser merely because it is available.

### Use curl for one-off diagnostics

Best for:

- Health checks.
- One command during debugging.
- Saving a screenshot.
- Reproducing an API issue.

Measured local process overhead (illustrative, host-dependent):

- New curl process: on the order of tens of milliseconds.
- New Python process: higher than curl; reuse a persistent client for loops.
- Persistent Python request overhead: typically single-digit milliseconds once warm.

### Use a persistent Python client for loops and analysis

Best for:

- Polling a state until it changes.
- Parsing many structured results.
- Ranking or filtering extracted data.
- Reusing one process and one HTTP connection strategy.

Measured persistent Python request overhead is typically much lower than spawning a new interpreter per call once the process is warm.

Do not start a fresh Python interpreter merely to send a trivial request that curl expresses clearly.

### Use `run_script` for dependent steps

Best for:

- Navigate → wait → inspect → click → validate.
- Atomic execution under one request lock.
- Cluster mode, where individual browser actions are rejected.
- Reducing client/server round trips.

### Use script mode for one-shot jobs

Best for:

- CI.
- Cron.
- Batch extraction.
- A task that should launch a browser, execute, emit JSON, and exit.

### Use VNC for human-only or browser-chrome interactions

Best for:

- Entering passwords and MFA.
- Scanning QR codes.
- OAuth popups.
- Browser permission doorhangers.
- Visual diagnosis when page DOM inspection cannot see the issue.

## 9. HTTP basics

Set local variables:

```bash
API=http://127.0.0.1:8080
```

If authentication is enabled, avoid putting the token directly in command arguments. Create a curl configuration file with mode `600`:

```bash
TOKEN=$(awk -F= '$1=="AUTH_TOKEN"{print $2}' \
  "$HOME/.config/stealth-browser/browser.env")
umask 077
printf 'header = "Authorization: Bearer %s"\n' "$TOKEN" \
  > "$HOME/.config/stealth-browser/curl.conf"
unset TOKEN
chmod 600 "$HOME/.config/stealth-browser/curl.conf"
```

Then use:

```bash
curl --config "$HOME/.config/stealth-browser/curl.conf" \
  -fsS --max-time 60 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{"action":"ping"}'
```

For local no-auth testing:

```bash
curl -fsS --max-time 60 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{"action":"ping"}'
```

Always use:

- `-f` to fail on HTTP errors.
- `-sS` for quiet output while preserving errors.
- A client timeout such as `--max-time 60`.
- `Content-Type: application/json`.

A client timeout does not guarantee cancellation of a browser action already executing on the server. Server-side action timeouts are still needed.

## 10. Fast browsing feedback loop

Use this order:

1. Navigate.
2. Wait for a real condition.
3. Read visible text.
4. Inspect interactive elements.
5. Extract narrowly with JavaScript only when needed.
6. Interact with a selector.
7. Validate URL, text, or element state.
8. Take a screenshot only when visual evidence matters.

Avoid:

- Fixed sleeps as the primary wait strategy.
- A screenshot after every low-level action.
- Full-resolution screenshots.
- `document.querySelectorAll("*")`.
- Returning full page HTML when a small structured result is sufficient.
- Repeated independent requests for steps that depend on each other.

### Navigate

```bash
curl -fsS --max-time 60 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{
    "action":"goto",
    "url":"https://example.com",
    "wait_until":"domcontentloaded"
  }'
```

Valid `wait_until` values:

- `domcontentloaded` — good default.
- `load` — waits for the load event.
- `networkidle` — useful but can wait unnecessarily on chatty sites.

### Read visible text first

```bash
curl -fsS --max-time 30 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{"action":"get_text"}'
```

### Inspect controls

```bash
curl -fsS --max-time 30 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{
    "action":"get_interactive_elements",
    "visible_only":true
  }'
```

This is preferable to scanning every DOM node manually.

### Wait for state, not time

```bash
curl -fsS --max-time 35 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{
    "action":"wait_for_element",
    "selector":"#results",
    "state":"visible",
    "timeout":30
  }'
```

Other waits:

```json
{"action":"wait_for_text","text":"Order confirmed","timeout":30}
{"action":"wait_for_url","url":"**/dashboard","timeout":30}
{"action":"wait_for_network_idle","timeout":30}
```

### Use narrow JavaScript extraction

Good:

```json
{
  "action": "eval",
  "expression": "[...document.querySelectorAll('article')].map(x=>({title:x.querySelector('h2')?.innerText,url:x.querySelector('a')?.href})).filter(x=>x.title)"
}
```

Bad:

```js
Array.from(document.querySelectorAll("*"))
```

Scanning `*` is slower and includes `HTML`, `STYLE`, and `SCRIPT`. Parent `textContent` also contains all descendant text, CSS, and JavaScript.

### Important rule for `eval`

Playwright waits when an evaluated expression returns a Promise. Never return a Promise that may wait for human input indefinitely.

Dangerous:

```json
{"action":"eval","expression":"Notification.requestPermission()"}
```

This can hold the single browser request lock while Firefox waits for a permission decision.

If triggering an asynchronous browser API is intentional, force a synchronous return:

```json
{
  "action": "eval",
  "expression": "void Notification.requestPermission(); 'requested'"
}
```

Even then, the resulting Firefox permission prompt is browser chrome and cannot be found with page DOM selectors. Inspect the desktop screenshot or use VNC.

## 11. Screenshots and visual validation

### Browser screenshot

Captures page content without the surrounding desktop:

```bash
curl -fsS --max-time 10 \
  "$API/screenshot/browser?whLargest=512" \
  -o browser.png
```

Use for:

- Layout.
- Images.
- Canvas content.
- Visual verification of a page state.

### Desktop screenshot

Captures browser chrome, permission prompts, popups, and the mouse:

```bash
curl -fsS --max-time 10 \
  "$API/screenshot/desktop?whLargest=512" \
  -o desktop.png
```

Use for:

- Firefox Allow/Block prompts.
- Address bar or browser state.
- OAuth windows.
- OS-level focus problems.
- Coordinate-click debugging.

Measured at `whLargest=512` on a typical laptop, browser and desktop screenshot endpoints complete on the order of tens to low hundreds of milliseconds through a new curl process. Treat that as a latency budget hint, not a guarantee.

### Stage capture policy

Capture screenshots:

- Before a consequential action.
- After the action succeeds.
- When the page state materially changes.
- When a browser-chrome prompt appears.
- When text and structured DOM data are insufficient.

Do not capture:

- Every polling iteration.
- Password or MFA entry.
- Full-resolution images without a concrete need.
- Personal messages or account pages merely for convenience.

Suggested names:

```text
01-login-page.png
02-permission-prompt.png
03-permission-allowed.png
04-dashboard-loaded.png
```

For continuous monitoring, compare a hash and retain only changed frames.

## 12. Clicking and typing

### Preferred click: selector

```json
{"action":"click","selector":"button#submit"}
```

Use CSS or XPath:

```json
{"action":"click","selector":"xpath=//button[normalize-space()='Continue']"}
```

### Preferred non-secret input

Fast fill:

```json
{"action":"fill","selector":"input[name='search']","value":"electric bicycle"}
```

Character-by-character DOM typing:

```json
{
  "action":"type",
  "selector":"input[name='search']",
  "text":"electric bicycle",
  "delay":0.05
}
```

Do not use either method for secrets until the logging issue described earlier is fixed.

### OS-level input

Use only when selector-based interaction fails or the authorized target requires genuine OS events.

1. Calibrate.
2. Read interactive coordinates.
3. Click.
4. Validate.

```json
{"action":"calibrate"}
{"action":"get_interactive_elements","visible_only":true}
{"action":"system_click","x":500,"y":300}
{"action":"system_type","text":"non-secret text","interval":0.08}
{"action":"send_key","key":"enter"}
```

`system_click` accepts viewport coordinates and applies the calibrated browser offset.

`mouse_click` is documented as a direct coordinate click, but the current implementation also passes coordinates through `screen_coords`. Treat provided coordinates as viewport-relative unless clicking at the current mouse location.

### Browser chrome prompts

Page selectors cannot see browser chrome. Use:

1. Desktop screenshot.
2. VNC for manual handling, preferred.
3. OS-level click only when the target and coordinates are unambiguous.
4. Desktop screenshot after the click to verify the prompt disappeared.

Never adopt a universal “always allow” rule. Allow only permissions needed for the user-requested task and expected for the verified site.

## 13. Atomic multi-step requests

Use `run_script` to reduce round trips and keep dependent actions under one lock:

```bash
curl -fsS --max-time 90 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{
    "action":"run_script",
    "name":"search-and-read",
    "on_error":"stop",
    "steps":[
      {
        "action":"goto",
        "url":"https://example.com",
        "wait_until":"domcontentloaded"
      },
      {
        "action":"wait_for_element",
        "selector":"body",
        "state":"visible",
        "timeout":20
      },
      {
        "action":"eval",
        "expression":"document.title",
        "output_id":"title"
      },
      {
        "action":"get_text",
        "output_id":"text"
      }
    ]
  }'
```

`output_id` collects selected step outputs. Use `on_error: stop` unless independent later steps remain useful after a failure.

Do not make scripts excessively long. A single unresolved action holds the request lock and delays every queued command.

## 14. Navigation, tabs, dialogs, and page state

### Refresh

```json
{"action":"refresh","wait_until":"domcontentloaded"}
```

### Tabs

```json
{"action":"list_tabs"}
{"action":"new_tab","url":"https://example.com"}
{"action":"switch_tab","index":0}
{"action":"close_tab","index":1}
```

Firefox represents tabs as separate OS windows in this project. Switching tabs also foregrounds the matching window so screenshots and OS-level input follow it.

One container supports multiple tabs/pages. They share one browser profile, cookies, local storage, and authenticated session.

At the start of a task, call `list_tabs` once.

If the required site is already open, switch to it instead of navigating another tab away:

```json
{"action":"switch_tab","index":1}
```

If the task needs another site, create a new tab:

```json
{"action":"new_tab","url":"https://web.whatsapp.com/"}
```

For a cross-site task such as “research on Amazon, then send the result on WhatsApp”:

1. Preserve the Amazon tab.
2. Reuse an existing WhatsApp tab or create a new one.
3. Record the created tab index.
4. Switch explicitly before every site-specific action.
5. Validate the active URL/index after switching.
6. Close only assistant-created temporary tabs.

Never close or navigate away from a tab that existed before the task unless the user requested it.

One container has one active-page pointer and one global request lock. Multiple clients may connect, but their commands queue and can interfere through shared active-page state. Use one controlling agent at a time per container.

For isolated sessions or accounts, use separate containers with separate names, ports, and `/userdata` volumes. Cluster mode with Redis cookie synchronization is not account isolation.

### JavaScript dialogs

Dialogs are auto-accepted by default. Configure the next one before triggering it:

```json
{"action":"handle_dialog","accept":false}
{"action":"handle_dialog","accept":true,"text":"prompt response"}
{"action":"get_last_dialog"}
```

Browser permission doorhangers are not JavaScript dialogs and are not handled by `handle_dialog`.

### State endpoints

```bash
curl -fsS --max-time 5 "$API/health"
curl -fsS --max-time 5 "$API/state"
```

`/health` checks the service.

`/state` reports current URL, title, and window offset. It can remain responsive while the serialized POST command queue is blocked.

## 15. Cookies, storage, and sessions

### Cookies

```json
{"action":"get_cookies"}
{"action":"get_cookies","urls":["https://example.com"]}
{"action":"set_cookie","name":"theme","value":"dark","url":"https://example.com"}
{"action":"delete_cookies"}
```

Cookie values are authentication material. Do not print them into chat, commit them, or store them in ordinary logs.

### Web storage

Navigate to the correct origin first:

```json
{"action":"get_storage","type":"local"}
{"action":"get_storage","type":"session"}
{"action":"set_storage","type":"local","key":"theme","value":"dark"}
{"action":"clear_storage","type":"session"}
```

### Persistence behavior

- `docker stop` followed by `docker start` preserves the same container writable layer.
- Quitting Docker Desktop or rebooting preserves the container and named volumes.
- `docker rm` deletes unmounted profile data.
- A mounted `/userdata` profile survives container replacement.
- `docker volume rm browser-profile` destroys the persisted profile.

Persistent storage does not eliminate the need to handle site logout, session expiry, or MFA renewal.

## 16. Downloads and uploads

### Downloads

After triggering a download:

```json
{"action":"get_last_download"}
```

Copy it from the container using the returned path:

```bash
docker cp browser:/path/inside/container/file.pdf ./file.pdf
```

Validate the filename and destination before copying.

### Uploads

Copy the file into the container:

```bash
docker cp ./document.pdf browser:/tmp/document.pdf
```

Attach it:

```json
{
  "action":"upload_file",
  "selector":"input[type='file']",
  "file_path":"/tmp/document.pdf"
}
```

Uploading is consequential. Confirm the exact file and destination before calling `upload_file`, and confirm again before submitting the form if submission is separate.

## 17. Network and console diagnostics

### Network log

```json
{"action":"enable_network_log"}
{"action":"get_network_log"}
{"action":"getclear_network_log"}
{"action":"disable_network_log"}
```

Use for:

- Diagnosing failed resources.
- Identifying a site's documented API calls during authorized testing.
- Confirming request status codes.

Network logs may expose sensitive URLs and identifiers. Do not retain them by default.

### Console log

```json
{"action":"enable_console_log"}
{"action":"get_console_log"}
{"action":"getclear_console_log"}
{"action":"disable_console_log"}
```

Use for application errors and debugging. Console messages may contain user data.

### Docker activity logs and reviewer workflow

The container writes structured logs to stderr:

```bash
docker logs --since 5m browser
docker logs --follow browser
```

Use logs to establish:

- Which action started.
- Parameters supplied to the action.
- MCP action `OK` or `FAIL` outcomes.
- Browser crash and recovery diagnostics.
- Timing and ordering around a timeout or blocked request.

Current limitations:

- HTTP and MCP use different logging paths and formats.
- HTTP `log_response()` exists but is not currently called, so HTTP logs do not provide a complete action/outcome ledger.
- MCP actions log `OK`/`FAIL`, but do not share a unified task ID with an assistant request.
- Page text and action results are not durably journaled.
- `fill.value`, `type.text`, and `system_type.text` may contain unredacted data.
- In-memory network and console logs disappear on restart.

A reviewer agent may inspect Docker logs after a task, but must not assume they prove the user-visible result. Review should combine:

1. The assistant transcript or task request.
2. Docker action logs.
3. Sanitized structured result summaries.
4. Selected before/after evidence only when necessary.

The desired durable audit format is append-only JSONL with:

- `task_id`
- timestamp
- controlling model/agent
- sanitized action and parameters
- URL, title, and active tab before and after
- duration
- success/error
- referenced user authorization for external side effects
- optional screenshot or recording path and hash

Do not store passwords, cookies, message bodies, form values, or full page HTML in the audit journal by default.

Until that unified journal exists, checking `docker logs` is mandatory after the first anomaly and recommended for reviewer audits, but it is not a replacement for validating the resulting page state.

## 18. Scrolling, display, screenshots, and recordings

### Scrolling

Fast:

```json
{"action":"scroll_to_bottom","delay":0.4}
```

OS-level:

```json
{
  "action":"scroll_to_bottom_humanized",
  "min_clicks":2,
  "max_clicks":6,
  "delay":0.5
}
```

Direct wheel:

```json
{"action":"scroll","amount":-3}
```

Negative scrolls down; positive scrolls up.

### Display

```json
{"action":"get_resolution"}
{"action":"calibrate"}
{"action":"enter_fullscreen"}
{"action":"exit_fullscreen"}
```

Call `calibrate` after changing fullscreen state.

### Recordings

Start:

```json
{
  "action":"start_recording",
  "mode":"viewport",
  "fps":20,
  "show_cursor":true
}
```

Check:

```json
{"action":"recording_status"}
```

Stop:

```json
{"action":"stop_recording","slug":"task-name"}
```

Recording captures sensitive data continuously. Obtain approval before recording an authenticated session and stop as soon as the requested evidence is collected.

## 19. Common personal-assistant workflows

### Research

1. Navigate to a search or product page.
2. Set destination/location if material.
3. Apply price and category constraints.
4. Extract structured candidates.
5. Rank using both rating and review count.
6. Open the winning product.
7. Verify current price, availability, seller, delivery destination, and shipping cost.
8. Report uncertainty and provide a direct URL.
9. Do not purchase without authorization. An explicit current instruction to buy the verified item counts; ask again only if material details changed.

### Messaging

1. Navigate to the messaging service.
2. Ask the user to authenticate through VNC if required.
3. Select the intended conversation.
4. Read enough context to avoid the wrong recipient.
5. Determine whether the current instruction explicitly authorizes sending the exact message to the exact recipient.
6. If authorized, send without asking the same question again.
7. If the user asked only to draft, or the content/recipient is ambiguous, show the draft and ask once.
8. Verify the exact new outgoing message appears and the composer is empty. Do not claim the recipient read it unless the UI proves that.

### Form completion

1. Read the form and list required fields.
2. Ask only for missing non-secret information.
3. Let the user enter passwords, MFA, payment data, and highly sensitive identifiers.
4. Populate non-sensitive fields.
5. Validate every field.
6. Summarize the submission.
7. Submit when explicitly authorized; otherwise present the completed form and ask once.
8. Capture a receipt or confirmation identifier if appropriate.

### Appointment or booking

1. Search within the user's constraints.
2. Verify timezone, location, date, cancellation terms, and total price.
3. Present options.
4. Ask the user to choose.
5. Fill details.
6. Compare final booking details and total with the user's authorization.
7. Book immediately when they match; ask again only if a material detail changed.

### Account settings

1. Navigate to the exact setting.
2. Read current state.
3. Explain the proposed change and impact.
4. Use the current explicit instruction as authorization; ask only if the intended change is ambiguous.
5. Apply one change.
6. Read back the resulting state.

## 20. Failure recovery

### API health succeeds but POST commands hang

Likely cause: one browser action holds the global `_request_lock`.

Known example:

```js
Notification.requestPermission()
```

This returned an unresolved Promise and blocked all subsequent POST commands for approximately nine minutes. During the block:

- `/health` responded.
- `/state` responded.
- Screenshot endpoints responded.
- POST actions such as `ping`, `eval`, and `get_text` queued.

Diagnosis:

```bash
curl -fsS --max-time 3 "$API/health"
curl -fsS --max-time 3 "$API/state"
curl -fsS --max-time 3 \
  -X POST "$API/" \
  -H 'Content-Type: application/json' \
  -d '{"action":"ping"}'
docker logs --since 10m browser
```

Recovery:

1. Resolve the visible browser prompt if one exists.
2. Wait only if the pending action has a known finite timeout.
3. Otherwise restart the container:

```bash
docker restart browser
```

With `/userdata` mounted, the profile survives.

Required server improvement:

- Add a configurable server-side timeout around every dispatched browser action.
- Cancel the action and release `_request_lock` on timeout.
- Treat `ping` as a control-plane action that does not need the browser lock.
- Expose current in-flight action, queue depth, and elapsed time.

Client `--max-time` alone is insufficient because disconnecting the client may not cancel the server coroutine.

### Browser crash

The next browser request should trigger auto-recovery. Expect an additional 4–5 seconds. Check logs for OOM or process failures:

```bash
docker logs --since 15m browser
docker inspect browser \
  --format 'OOM={{.State.OOMKilled}} RestartCount={{.RestartCount}}'
```

### Coordinate click misses

```json
{"action":"calibrate"}
{"action":"get_interactive_elements","visible_only":true}
```

Take a desktop screenshot, verify focus, and retry only when the intended target is unambiguous.

### MCP tools do not appear

1. Verify `/health`.
2. Verify `~/.cursor/mcp.json`.
3. Refresh MCP servers.
4. Start a new chat.
5. Inspect Cursor MCP logs.

### Browser opens with a fresh identity

Inspect mounts:

```bash
docker inspect browser --format '{{json .Mounts}}'
```

Confirm `/userdata` is backed by the intended named volume or host directory.

## 21. Ending a browser task

Normal day-to-day completion:

1. Verify the requested outcome.
2. Capture only necessary evidence.
3. Close temporary tabs.
4. Clear network or console captures.
5. Delete temporary uploads and screenshots.
6. Leave the browser running if session continuity is useful.

Close a temporary tab:

```json
{"action":"close_tab"}
```

Navigate away from sensitive content when useful:

```json
{"action":"goto","url":"about:blank"}
```

Log out when:

- The user asks.
- The device or profile is no longer trusted.
- The task used a temporary or high-risk account.
- The profile will be shared or backed up.

Stop the whole browser service:

```bash
docker stop browser
```

The API `close` action shuts down the browser and causes the container to stop:

```json
{"action":"close"}
```

Prefer `docker stop browser` for operator-controlled shutdown.

## 22. Action selection cheat sheet

Use:

- `goto` — navigate.
- `refresh` — reload.
- `get_text` — first inspection after navigation.
- `get_interactive_elements` — discover visible controls and coordinates.
- `get_html` — inspect structure when text is insufficient.
- `eval` — narrow, structured extraction or synchronous page logic.
- `click` — preferred selector interaction.
- `fill` — fast non-secret input.
- `type` — character-by-character DOM input.
- `calibrate` + `system_click` — last-resort real mouse input.
- `system_type` — last-resort real non-secret keyboard input.
- `send_key` — Enter, Tab, Escape, shortcuts.
- `wait_for_element` — preferred UI wait.
- `wait_for_text` — preferred text wait.
- `wait_for_url` — navigation completion.
- `wait_for_network_idle` — dynamic loading when network eventually settles.
- `list_tabs`, `new_tab`, `switch_tab`, `close_tab` — tab lifecycle.
- `handle_dialog` — configure the next JavaScript dialog.
- `get_last_dialog` — inspect the last JavaScript dialog.
- `get_cookies`, `set_cookie`, `delete_cookies` — cookie administration; treat output as secret.
- `get_storage`, `set_storage`, `clear_storage` — origin storage.
- `get_last_download` — locate a download.
- `upload_file` — attach a file after explicit authorization.
- `enable_network_log` / `getclear_network_log` — temporary network diagnosis.
- `enable_console_log` / `getclear_console_log` — temporary console diagnosis.
- `scroll` — direct wheel movement.
- `scroll_to_bottom` — trigger lazy loading quickly.
- `scroll_to_bottom_humanized` — OS-level scrolling.
- `get_resolution` — inspect virtual display size.
- `enter_fullscreen`, `exit_fullscreen`, `calibrate` — display control.
- `save_screenshot` — script/MCP screenshot output.
- Browser screenshot endpoint — fast page image.
- Desktop screenshot endpoint — browser chrome and native prompts.
- `start_recording`, `recording_status`, `stop_recording` — approved video evidence.
- `run_script` — dependent multi-step operation.
- `ping` — command-path health.
- `sleep` — last-resort fixed wait.
- `close` — terminate the browser/container.

## 23. Recommended future improvements

Implement these before treating the browser as a production-quality personal assistant:

1. Server-side action timeout and cancellation.
2. Action-aware secret redaction.
3. A secret-reference mechanism instead of plaintext tool arguments.
4. An `observe` action returning URL, title, visible text, interactive controls, and optional screenshot metadata in one request.
5. A `wait_for_any` action for multiple selectors, texts, or URL patterns.
6. Queue status and current-action diagnostics.
7. Screenshot change detection.
8. A documented approval protocol encoded in the assistant's system prompt.
9. Automated tests proving passwords and cookies never appear in logs.
10. Secure profile backup and restore procedures.

Do not add a durable workflow platform merely to reduce local browser latency. The normal feedback loop is local request/response work. Durable orchestration becomes useful only for tasks that must survive crashes, suspend for hours, retry across restarts, or resume from external callbacks.

## 24. Minimal daily checklist

Before use:

- Docker is running.
- `docker start browser` succeeds.
- `/health` returns `ok`.
- Ports are bound to `127.0.0.1`.
- `/userdata` is mounted.
- Correct profile and timezone are active.

During use:

- Research ladder first (search/fetch before browse).
- Lowest-friction approved transport first.
- One browser owner; no parallel controllers on the same container.
- Text before screenshots.
- Selectors before coordinates.
- Wait conditions before sleeps.
- One atomic script for dependent steps.
- Manual VNC entry for secrets.
- Confirm before external side effects.

After use:

- Verify outcome.
- Delete temporary sensitive artifacts.
- Close unnecessary tabs.
- Log out if appropriate.
- Stop the container only when session availability is not needed.

