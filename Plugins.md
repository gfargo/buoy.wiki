# Plugin Development Guide

Buoy's plugin system lets you add custom integrations without modifying core code. Plugins are Python files that implement a simple async interface.

## Quick Example

```python
from buoy.plugins.protocol import Plugin, PluginManifest, PanelData

class WeatherPlugin(Plugin):
    manifest = PluginManifest(
        id="weather",
        name="Weather",
        icon="🌤️",
        description="Current weather conditions",
        version="1.0.0",
        config_schema={"api_key": {"type": "string", "required": True, "secret": True}},
        refresh_interval=300,  # seconds
    )

    async def collect(self) -> PanelData:
        # Your data-fetching logic here
        return PanelData(
            status="ok",
            summary="72°F, Sunny",
            detail={"temp": 72, "condition": "Sunny", "humidity": 45},
        )
```

Save this as `weather.py` in your plugins directory and mount it into the container.

## Plugin Protocol

Every plugin must subclass `Plugin` and implement:

### Required

- **`manifest`** — a `PluginManifest` instance describing the plugin
- **`collect()`** — an async method that returns `PanelData`

### Optional

- **`setup()`** — async, called once on startup (connection pooling, auth checks)
- **`teardown()`** — async, called on shutdown (cleanup)
- **`render()`** — returns a declarative panel spec for the card (see [Rendering: the panel spec](#rendering-the-panel-spec) below); falls back to a default key-value grid of `detail` if omitted
- **`render_detail()`** — returns a panel spec for the expanded detail dialog; defaults to `render()` (see [Detail view](#detail-view))
- **`demo_data()`** — returns sample `PanelData` for `--demo` mode, with no I/O; the base class already provides a generic fallback, so this is optional
- **`frontend_js()`** — deprecated escape hatch; returns custom JavaScript for rendering the plugin panel (see below)
- **`configure(config)`** — called with the plugin's config dict from `buoy.yaml`

## PluginManifest

| Field | Type | Description |
|-------|------|-------------|
| `id` | str | Unique identifier (used in API + config) |
| `name` | str | Display name |
| `icon` | str | Emoji icon |
| `description` | str | Short description |
| `version` | str | Plugin version |
| `config_schema` | dict | Schema describing required/optional config fields |
| `refresh_interval` | int | How often `collect()` is called (seconds) |

## PanelData

| Field | Type | Description |
|-------|------|-------------|
| `status` | str | `"ok"`, `"warn"`, `"error"`, or `"disabled"` |
| `summary` | str | Short text shown in compact view |
| `detail` | dict | Arbitrary data passed to the frontend renderer |

## Rendering: the panel spec

The preferred way to customise a plugin's panel is to implement `render()` and return a list of
block dicts built from the helpers in `buoy.plugins.panel`:

```python
from buoy.plugins import panel

class WeatherPlugin(Plugin):
    ...
    def render(self, data: PanelData) -> list[dict] | None:
        return [panel.keyvalue([("Temp", "72°F"), ("Condition", "Sunny")])]
```

`static/js/panel.js` is the **only** place this spec becomes HTML — every value is routed through
`escapeHtml()`/`safeUrl()`, so untrusted data (peer names, log lines, PR titles, URLs, ...) can
never inject markup or script into the page. Plugin authors never touch markup. Returning `None`
falls back to `frontend_js()` (if defined) or the default key-value renderer.

### Block reference

| Block | Helper | Notes |
|-------|--------|-------|
| Text | `panel.text(value, status=None)` | A single line — empty states, short notes |
| Heading | `panel.heading(text)` | A section title, e.g. inside a detail view |
| Log | `panel.log(lines, status=None)` | Monospace, preformatted lines; ANSI escapes are stripped, never interpreted. Slice long logs to a reasonable tail before passing them in |
| Key/value | `panel.keyvalue(rows)` | `rows` is a list of `(label, value)` tuples or dicts; a dict row may add `href` to render the value as a link |
| Table | `panel.table(columns, rows)` + `panel.cell(value, status=None, truncate=False, mono=False, wrap=False)` | Each row is a list of `cell()` dicts, one per column. `mono` uses a monospace font. `wrap` lets a long value wrap onto multiple lines; without it (or `truncate`) a cell stays on one line. **If both `wrap` and `truncate` are set, `wrap` wins.** |
| Badges | `panel.badges(items)` + `panel.badge(label, status=None, dot=True)` | A wrapped row of small pill badges |
| Bar | `panel.bar(pct, label="", status=None)` | A horizontal progress bar, 0-100 |
| Sparkline | `panel.sparkline(values, status=None)` | A small bar-chart sparkline; needs at least 2 values or it renders nothing |
| List | `panel.list_(items)` + `panel.list_item(primary, secondary="", status=None, href=None)` | A vertical list, each item with a primary line and optional secondary line/link |

`status` is always one of `"ok"`, `"warn"`, `"error"`, `"dim"`, `"info"`, or `None` — never a raw
CSS color. The frontend owns the status → color mapping so every plugin stays visually consistent
and themeable. Unknown block types are skipped rather than raising, so a plugin built against a
newer spec degrades gracefully on an older frontend.

A card typically caps what it shows (e.g. `entries[:10]`, `truncate=True`); see
[Detail view](#detail-view) for how to show the full thing in the expanded dialog.

```python
class CronHealthPlugin(Plugin):
    ...
    def render(self, data: PanelData) -> list[dict] | None:
        rows = [
            [panel.cell(e["time"]), panel.cell(e["user"]), panel.cell(e["cmd"], truncate=True)]
            for e in data.detail["entries"][:10]
        ]
        return [panel.table(["Time", "User", "Command"], rows)]

    def render_detail(self, data: PanelData) -> list[dict] | None:
        rows = [
            [panel.cell(e["time"]), panel.cell(e["user"]), panel.cell(e["cmd"], wrap=True)]
            for e in data.detail["entries"]
        ]
        blocks = [panel.table(["Time", "User", "Command"], rows)]
        if data.detail.get("backup_log"):
            blocks += [panel.heading("Backup log"), panel.log(data.detail["backup_log"])]
        return blocks
```

### Deprecated: `frontend_js()`

`frontend_js()` (raw JS executed via `new Function()`) still works but is a deprecated escape
hatch: it can't run under a strict Content-Security-Policy, and it puts the plugin author on the
hook for escaping every value by hand.

```python
def frontend_js(self) -> str:
    return """
function render_weather(data) {
  return `<div style="font-size:2rem">${data.detail.temp}°F</div>
          <div style="color:var(--text-dim)">${data.detail.condition}</div>`;
}
"""
```

The function name must be `render_{manifest.id}`. It receives the full plugin data object and
returns an HTML string. Prefer `render()` for new plugins.

## Detail view

Clicking a plugin's card in the dashboard opens a detail dialog. It calls `render_detail()`
instead of `render()` — override `render_detail()` only when the card's `render()` truncates
something (a list capped to 10 entries, a `truncate=True` cell) and the dialog should show the
full thing instead. If you don't override it, `render_detail()` defaults to `render()`'s output.
Because it's served at the same trust level as `render()` on an unauthenticated, read-only
endpoint, it must not surface anything `render()` wouldn't.

`GET /api/plugins/{id}` backs the dialog and returns:

| Field | Description |
|-------|--------------|
| `detail_panel` | The block spec from `render_detail()` |
| `manifest` | Identity fields plus the effective/override/floor refresh-interval breakdown |
| `health` | Last success/attempt timestamps, last collect duration, consecutive failures, timeout info |
| `config` | One row per `config_schema` key: effective value (redacted if secret), its origin, and whether it's required |
| `config_errors` | Validation errors, present when the plugin is disabled by bad config |
| `disabled` | Whether config validation disabled the plugin |

The dialog also has a **↻ refresh now** button that `POST`s to `/api/plugins/{id}/collect` and
re-renders from the fresh response.

Opening the dialog sets the page's URL hash to `#plugin=<id>` — so
`https://<your-buoy-host>/#plugin=<id>` is a direct, shareable deep link into a plugin's detail
view. Closing the dialog (Esc or the ✕ button) clears the hash again.

## Configuration

Plugins receive their config via the `configure()` method. Config comes from `buoy.yaml`:

```yaml
plugins:
  builtin:
    weather:
      enabled: true
      api_key: "your-key-here"
```

Access config in your plugin:
```python
async def collect(self) -> PanelData:
    api_key = self.config.get("api_key", "")
    # ...
```

Each `config_schema` entry is a dict of metadata about that key — `type`, `required`, `default`,
and optionally `secret`:

```python
config_schema={
    "url": {"type": "string", "required": True},
    "token_id": {"type": "string", "required": True, "secret": False},
    "token_secret": {"type": "string", "required": True, "secret": True},
}
```

### Secrets in `config_schema`

The detail dialog's config table redacts secret values as `***REDACTED***`. A key is treated as
secret if its schema entry sets `"secret": True` **or**, absent an explicit flag, if the key name
contains `token`, `password`, `secret`, or `key` (case-insensitive) — so `api_key` and
`token_secret` are redacted automatically. Set `"secret": False` to opt a non-sensitive key with a
matching name out of the heuristic, the way the built-in Proxmox plugin does for `token_id` (an
identifier, not a credential).

The config table's `source` column shows where each effective value came from, in precedence
order: a canonical `env:BUOY_PLUGIN_<ID>_<KEY>` environment variable, then a per-key `env` hint in
the schema, then the value from `buoy.yaml`, then the schema's `default`, then `unset`.

## User Plugins vs Built-in

| | User Plugins | Built-in Plugins |
|---|---|---|
| Location | `/plugins/*.py` (mounted volume) | `src/buoy/plugins/builtin/` |
| Config | Not yet supported | Via `plugins.builtin.<id>` in YAML |
| Lifecycle | Auto-discovered on startup | Loaded if `enabled: true` in config |
| Distribution | Drop-in file | Ships with buoy |

## Built-in Plugins

See the [Plugins table in the README](https://github.com/gfargo/buoy#plugins) for the full,
up-to-date list of built-in plugins, their config keys, and what each one shows — it's kept in
sync with the shipped plugins by a test, so it won't drift out of date the way a second copy here
would.

## Error Handling

Plugins are fully isolated:
- If `collect()` raises an exception, other plugins are unaffected
- If `collect()` takes longer than 30s, it times out
- Failed plugins show `status: "error"` in their panel
- Errors are logged to stdout

## Testing Plugins

```python
import pytest
from your_plugin import WeatherPlugin

@pytest.mark.asyncio
async def test_weather_collect():
    plugin = WeatherPlugin()
    plugin.configure({"api_key": "test-key"})
    await plugin.setup()
    
    data = await plugin.collect()
    assert data.status == "ok"
    assert "temp" in data.detail
```
