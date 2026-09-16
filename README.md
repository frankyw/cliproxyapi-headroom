# CLIProxyAPI Headroom plugin

Native CLIProxyAPI plugin that compresses tool-result text with a local Headroom service before provider execution. Clients keep their existing CLIProxyAPI URL and API key.

```
Client -> CLIProxyAPI -> Headroom /v1/compress -> CLIProxyAPI -> selected provider
```

Headroom returns compressed content; it does not forward the model request. CLIProxyAPI retains provider selection, OAuth, translation and response streaming. This prevents routing loops when Headroom's own upstream points to CLIProxyAPI.

## Requirements

- CLIProxyAPI v7.3.4 (tested), native C ABI 1 / schema 6, plugins enabled.
- Headroom with `/v1/compress` and `config.mode: lossy_inline` support (tested with the existing 0.33.0 deployment).
- Go 1.26 and a C compiler, or Docker, to build. Linux amd64 tested.

## Build and test

```sh
./scripts/build.sh
# Optional real compression test (reachable from the build container):
HEADROOM_TEST_URL=http://headroom:8787/v1/compress ./scripts/test-live.sh
```

The artifact is `dist/headroom-v0.1.0.so`. It uses the C shared-library ABI, not Go's compiler-specific `-buildmode=plugin`. Build for the same architecture as the host; the provided container targets Debian Bookworm compatibility.

## Install

Copy the shared library to `plugins/linux/amd64/` in CLIProxyAPI's persistent plugin directory, and merge this configuration into its existing YAML:

```yaml
plugins:
  enabled: true
  configs:
    headroom:
      enabled: true
      priority: 10
      endpoint: http://headroom:8787/v1/compress
      timeout_ms: 10000
      min_chars: 512
      target_ratio: 0.5
      token_env: ""
```

Restart CLIProxyAPI to discover the library. Existing plugin settings must be retained. Both containers must be on a shared network. Headroom requires `HEADROOM_COMPRESS_ALLOW_REMOTE=1` for calls from another container. If Headroom requires authentication, set `token_env` to an environment variable available inside CLIProxyAPI containing its token; client/provider credentials are never forwarded by this plugin. Keep the compression service on a trusted network.

Plugin ID: `headroom`. Log lines beginning `headroom: compressed` report byte counts and Headroom's token estimates, never prompt content. `headroom: compression skipped` reports fallback reasons. Headroom's dashboard also records these as compression requests.

## What is compressed

- Chat Completions `tool` / legacy `function` message content.
- Anthropic `tool_result` strings and text blocks.
- Responses/Codex `function_call_output` strings and text blocks.
- Gemini `functionResponse.response` object string leaves.

Only outputs of at least `min_chars` bytes are eligible. Instructions, user messages, assistant messages, tool definitions, IDs, images and encrypted reasoning stay intact. Gemini numeric/structured fields and strings directly inside arrays are not compressed. Requests without eligible output pass through unchanged. HTTP streaming remains managed by CLIProxyAPI. WebSocket support depends on whether the host invokes its request interception hook and has not been independently verified.

## Behavior and limitations

The plugin sends a projection of tool outputs to Headroom and copies back only shorter text after validating message count, order and metadata. It uses marker-free `lossy_inline` mode, rejects CCR hashes, and does not implement retrieval tools. Contextual cross-message optimization and provider cache tracking are not part of this plugin. Headroom can omit content; savings and answer quality depend on workload. The configured ratio is a target, not a guarantee.

Compression has a bounded timeout (10 seconds by default). Network errors, non-200 status, invalid responses, missing token configuration, and requests larger than 32 MiB fail open: CLIProxyAPI sends the original content. No provider network timeout is changed. Pending compression calls can continue until their deadline if a client disconnects because this native RPC interface does not expose the host request context.

## Disable / rollback

Set `plugins.configs.headroom.enabled: false` and restart CLIProxyAPI. To uninstall, remove the `headroom` config entry and shared library, retaining other plugins. Back up the production config before changing it; restore it if necessary.

## Release on GitHub

This directory is a standalone repository. No runtime config, credentials or upstream checkout belongs in commits. Push it to a repository of your choice, then tag `v0.1.0`. The included GitHub Actions workflow tests and builds the Linux amd64 library and uploads the library and SHA-256 file to a tag release. Publishing to a CLIProxyAPI plugin store is a separate step requiring your final repository URL and its manifest format.

MIT licensed. Native ABI glue is adapted from CLIProxyAPI's MIT-licensed example; its original notice is retained in LICENSE.

The local build uses an explicit `OWNER` placeholder for the repository metadata required by CLIProxyAPI. GitHub Actions replaces it with your repository URL and owner. For manual builds, set `REPOSITORY_URL` and `PLUGIN_AUTHOR` before running the build script.

## Isolated host integration test

On Linux with Docker, Python 3 and PyYAML, run `python3 tests/integration.py` after building. It uses ports 18318/18319, the local `eceasy/cli-proxy-api:latest` image and Headroom at `127.0.0.1:8787`; it does not mount production credentials. It asserts that the mock provider receives shorter tool output with the unique error intact and verifies normal and streaming responses. Temporary files go in ignored `work/integration/`.
