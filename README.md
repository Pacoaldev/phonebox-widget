# PhoneBox NOX9GO panels

A [PhoneBox](https://github.com/ersinkoc/phonebox) add-on: live NOX9GO gateway state on a desk panel — routing
topology, requests in flight, combo flow, connection health and provider state.

Part of PhoneBox's [community add-ons](https://github.com/ersinkoc/phonebox#community-add-ons). Written and
maintained here; PhoneBox does not review or ship it.

## Panels

Captured on a phone, against a live gateway.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/connections.png" width="100%" alt="Topology-Routing: sources into the gateway core, out to the routing targets"><br>
<b>Topology-Routing</b> · <code>pages/connections.json</code></td>
<td width="50%"><img src="docs/screenshots/panel.png" width="100%" alt="NOX9GO panel: today's requests and tokens, the active combo and every member's latency"><br>
<b>NOX9GO_Panel</b> · <code>pages/panel.json</code></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/combo-bottleneck-fallback-watcher.png" width="100%" alt="Combo Bottleneck and Fallback Watcher: the slowest step and the failure rank"><br>
<b>Combo Bottleneck &amp; Fallback Watcher</b> · <code>pages/combo-bottleneck-fallback-watcher.json</code></td>
<td width="50%"><img src="docs/screenshots/live-pipeline-combo-chain.png" width="100%" alt="Live Pipeline and Combo Chain: in-flight streams beside the combo member list"><br>
<b>Live Pipeline &amp; Combo Chain</b> · <code>pages/live-pipeline-combo-chain.json</code></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/connection-stream-inspector.png" width="100%" alt="Stream Inspector and Token Ratio: active streams, the connections needing attention and the token ratio"><br>
<b>Stream Inspector &amp; Token Ratio</b> · <code>pages/connection-stream-inspector.json</code></td>
<td width="50%"><img src="docs/screenshots/context-ratio.png" width="100%" alt="Context and Ratio: prompt in, completion out and the ratio between them"><br>
<b>Context &amp; Ratio</b> · <code>pages/context-ratio.json</code></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/pipeline.png" width="100%" alt="Latency and Incident Radar: in-flight streams beside the step latency radar and the active route"><br>
<b>Latency &amp; Incident Radar</b> · <code>pages/pipeline.json</code></td><td width="50%"></td>
</tr>
</table>

## How it works

Two parts, one bridge and the panels that read it:

| Part | What it does |
|---|---|
| [`bridge/phonebox-push.mjs`](bridge/phonebox-push.mjs) | Reads the gateway's own read-only dashboard API and its usage stream, then writes the result to the PhoneBox agent with `POST /api/push/<key>` |
| [`widgets/`](widgets) | Custom HTML widgets. Each one subscribes to `phonebox.on('push')` and renders what the bridge pushed |
| [`pages/`](pages) | Importable PhoneBox pages that lay the widgets out |

The gateway knows nothing about panels and PhoneBox knows nothing about the gateway; the bridge is the only link.

## Requirements

- A PhoneBox agent that serves `POST /api/push` (any current release), with a paired phone
- A running NOX9GO dashboard whose API the bridge can reach
- [Bun](https://bun.sh) 1.x

## Install

1. Read the [privacy note](#privacy) first.
2. In the NOX9GO dashboard, create a **device token** for the bridge. It is read-only, which is all the bridge
   needs, and it can read exactly the routes below. An operator who would rather not pair a phone can pass the CLI
   token instead.
3. Run the bridge:

   ```sh
   NOX9GO_DEVICE_TOKEN=<token> bun bridge/phonebox-push.mjs
   ```

4. On the phone, add a page, drop in a **Custom HTML** widget and paste the content of the widget you want from
   [`widgets/`](widgets). That is the whole install: each file is a self-contained widget that subscribes to
   `phonebox.on('push')` and renders whatever arrives.

   The [`pages/`](pages) exports are there as a layout reference — the widget id, its `x`/`y`/`w`/`h` and its HTML.
   Whether your PhoneBox version can import them depends on its editor; pasting the HTML always works.

### Environment

| Variable | Default | Meaning |
|---|---|---|
| `NOX9GO_DEVICE_TOKEN` | — | Paired device token from the dashboard (preferred) |
| `NOX9GO_CLI_TOKEN` | — | CLI token, used when no device token is set |
| `NOX9GO_URL` | `http://127.0.0.1:20130` | Dashboard base address |
| `PHONEBOX_URL` | `http://127.0.0.1:8765` | PhoneBox agent base address |
| `PUSH_INTERVAL` | `15` | Seconds between snapshot pushes |
| `STALE_TTL` | `90` | Seconds a pushed value survives without a refresh |
| `NOTIFY_ALERTS` | `1` | `0` disables phone notifications for new dashboard alerts |

One of the two tokens is required; the bridge exits with status 2 when neither is set.

## Pushed keys

Every key carries its own TTL, so a bridge that dies leaves a gap on the panel instead of a number that looks live
forever.

| Key | Content | Widgets that read it |
|---|---|---|
| `nox9go.health` | Gateway, database and tunnel state | — (pushed value widget) |
| `nox9go.today` | Requests and tokens since midnight | — (pushed value widget) |
| `nox9go.requests` | Requests in flight right now | `describe-connection`, `flow-panel`, `latency-incident`, `op-providershud`, `topology-routing` |
| `nox9go.flow` | The combo in use, its members and their latencies | `bottleneck-watcher`, `flow-panel`, `latency-incident`, `op-providershud`, `topology-routing` |
| `nox9go.connections` | Connections that need attention | `connections-panel`, `op-providershud` |
| `nox9go.panel` | All of the above in one payload | every widget in [`widgets/`](widgets) |

`nox9go.health`, `nox9go.today`, `nox9go.requests` and `nox9go.connections` are small summaries for PhoneBox's own
**Pushed value** widget; the Custom HTML widgets read `nox9go.panel`.

## Widgets

| Widget | Panel |
|---|---|
| `nox9go-topology-routing.html` | Sources into the gateway core and out to the routing targets |
| `nox9go-flow-panel.html` | The active combo and its member latencies |
| `nox9go-connections-panel.html` | Connections in error or disabled, with their reason |
| `nox9go-op-providershud.html` | Every provider's state in one HUD |
| `nox9go-latency-incident.html` | Where the latency went on the last incident |
| `nox9go-bottleneck-watcher.html` | The member that is holding the combo back |
| `nox9go-describe-connection.html` | One connection in detail |
| `nox9go-context-ratio.html` | Prompt and completion ratio for the current combo |
| `nox9go-panel.html` | The full panel, everything at once |

The files in [`pages/`](pages) record how each panel is laid out — the widget, its `x`/`y`/`w`/`h` and its HTML:

| Page | Widgets |
|---|---|
| `connections.json` — Topology-Routing | `nox9go-topology-routing.html` |
| `live-pipeline-combo-chain.json` — Live Pipeline & Combo Chain | `nox9go-flow-panel.html` |
| `pipeline.json` — Latency & Incident Radar | `nox9go-latency-incident.html` |
| `connection-stream-inspector.json` — Stream Inspector & Token Ratio | `nox9go-describe-connection.html`, `nox9go-context-ratio.html` |
| `context-ratio.json` — Context & Ratio | `nox9go-context-ratio.html` |
| `combo-bottleneck-fallback-watcher.json` — Combo Bottleneck & Fallback Watcher | `nox9go-bottleneck-watcher.html` |
| `panel.json` — NOX9GO_Panel | `nox9go-panel.html` |

`nox9go-connections-panel.html` and `nox9go-op-providershud.html` have no bundled page yet: add them as a Custom
HTML widget, or export the page from the editor and open a pull request.

## Optional: phone notifications

With `NOTIFY_ALERTS` on (the default), the bridge reads the dashboard's own alert bell and turns each new alert into
one toast on the phone, through `POST /api/notify`. Alerts already present on the first read are not announced: an
install with many connections in error would otherwise buzz the phone the moment the bridge starts.

Send one test toast with:

```sh
bun bridge/phonebox-push.mjs --notify-test
```

## Privacy

**What it sends outside the PC: nothing.**

- The bridge talks to your own NOX9GO dashboard (`NOX9GO_URL`) and your own PhoneBox agent (`PHONEBOX_URL`) and
  nothing else. The device token is sent only to the dashboard, on the same host.
- The widgets make no network requests of their own. They render only what the bridge pushed onto the local agent.
- This add-on never calls `PUT /api/settings`; it changes no PhoneBox setting.
- Nothing is written to disk. The bridge holds its state in memory and exits when you stop it.

The bearer of a token is whoever can run this process: keep `NOX9GO_DEVICE_TOKEN` out of shell history and out of
any file you commit.

## License

MIT. See [LICENSE](LICENSE). The bridge and the widgets come from the [NOX9GO](https://github.com/Pacoaldev/Nox9Go)
project, which is MIT licensed; that copyright notice is kept here.
