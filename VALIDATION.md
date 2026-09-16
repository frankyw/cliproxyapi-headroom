# Validation — 2026-09-16

Tested on ct-automation1 with CLIProxyAPI v7.3.4 (8335eac) and the existing Headroom 0.33.0 deployment.

- Go tests with race detector passed: protocol preservation across Chat Completions, Anthropic, Responses/Codex, Gemini; numeric precision; malformed responses; CCR rejection; missing/reordered output; timeout; pass-through without tool outputs.
- Real Headroom test reduced a synthetic repetitive request from 38,163 to 265 bytes and preserved the unique transaction error.
- An isolated CLIProxyAPI container loaded the native shared library. A mock provider received 177 bytes of tool output instead of 37,577 bytes. Both streaming and non-streaming replies passed. The system instruction, tool ID, and unique error were preserved.
- Production CLIProxyAPI loaded and registered headroom v0.1.0, and its authenticated model list returned HTTP 200.
- A production GPT-5.5 smoke request returned HTTP 200 with `TX-123 insufficient_funds`. Plugin metrics reported 10,532 -> 61 tokens for the tool-output projection and 38,707 -> 762 bytes for the full request. The provider reported 428 prompt tokens and 10 completion tokens.
- Installed binary SHA-256 matched the release build.

These savings describe a deliberately repetitive synthetic log, not an expected saving for typical requests. Only eligible tool-result text is compressed. WebSocket traffic was not independently tested. Unit tests cover the other protocol mappings; the host and production smoke tests used Chat Completions.
