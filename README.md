# ai-info

Public reference data about LLM API providers, kept separate from any tool so
several consumers can share it.

## Contents

| File | Purpose |
|---|---|
| `provider-types.toml` | Named API URL layouts. An instance names a type plus a base URL and every endpoint is derived. |

## `provider-types.toml`

A *type* describes where a gateway puts each wire. This keeps per-provider
configuration down to a type name and a host when the gateway is conventional.

```toml
[provider_types.newapi]
chat      = "{base}/v1"
responses = "{base}/v1"
anthropic = "{base}{anthropic_base}"
models    = "{base}/v1/models"
supported_wires = ["anthropic", "chat", "responses"]
```

Consumed by an instance like this:

```toml
[instances.example]
type = "newapi"
base_url = "https://api.example.com"
secret_key_name = "example"
```

### Rules

- `{base}` is the instance's base URL with trailing slashes removed.
- `{anthropic_base}` is a per-instance prefix for the anthropic wire, default
  empty. It exists because some deployments serve Anthropic Messages under
  `/anthropic` while others serve it at the root.
- Wire values are **base URLs**, not final operation URLs. The client appends
  `/v1/messages`, `/chat/completions` and `/responses`.
- `models` is the only complete URL, because model discovery does not go through
  an API implementation.
- `supported_wires` is the capability ceiling. Enabling a wire for a key is an
  instance decision.

## Updating

Paths are verified against live endpoints before being added. A type is only
added when at least one real deployment is confirmed to match, and the evidence
is noted in a comment.

When a gateway changes paths, bump the type (for example `newapi` →
`newapi-v2`) instead of silently editing the existing entry: instances pin a
type by name, so editing in place would break them without a visible change.
