# Inkloom MCP Server

Use **Inkloom** to generate images, video and audio from your MCP client. Describe what you want, attach reference media if needed, and review the credit price before starting a generation.

> Product: [https://inkloom.im](https://inkloom.im) · MCP landing: [https://inkloom.im/mcp](https://inkloom.im/mcp)

The production application source is **private**. This public repo exists for MCP directory listings (mcp.so, Glama, Smithery, Cline, awesome-mcp-servers, and the official MCP Registry).

## MCP endpoint

| | |
| --- | --- |
| **URL** | `https://inkloom.im/api/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (browser sign-in + consent). No API keys. |
| **Scopes** | All tools require `mcp:read`. Starting a generation and creating or completing an upload also require `mcp:write`. |

OAuth discovery follows the usual MCP / RFC 9728 paths on `inkloom.im`:

- `/.well-known/oauth-protected-resource`
- `/.well-known/oauth-authorization-server`

## Connect in clients

### Cursor

Add to MCP settings (or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "inkloom": {
      "url": "https://inkloom.im/api/mcp"
    }
  }
}
```

Then authenticate when prompted — your browser opens inkloom.im for sign-in and Allow access.

### Claude (desktop / app)

Settings → Connectors → Add custom connector → paste `https://inkloom.im/api/mcp` → Authenticate.

### Claude Code

```bash
claude mcp add --transport http inkloom https://inkloom.im/api/mcp
```

### Codex

```bash
codex mcp add inkloom --url https://inkloom.im/api/mcp
codex mcp login inkloom
```

### ChatGPT

Settings → Connectors → custom connector with `https://inkloom.im/api/mcp` (enable developer mode if required) → Authenticate.

### Agent setup prompt

You can also paste this into a coding agent:

```text
Please add the Inkloom MCP server to this client.
Type: remote HTTP (Streamable HTTP). URL: https://inkloom.im/api/mcp.
When it is added, start Inkloom's sign-in flow: open my default browser to inkloom.im so I can log in and click Allow access.
```

## Exposed tools

The server identifies itself as `Inkloom` version `1.2.0`. If any of the eight tools are missing, restart or reload your client to refresh its tool list.

All tools require `mcp:read`. Rows marked `mcp:write` require both scopes. Browsing models, quoting and checking results are free. Generations cost the same credits as on the website.

| Tool | Scope | Capability |
| --- | --- | --- |
| `inkloom_list_models` | `mcp:read` | Find recommended models, supported modes, reference support and credit prices. |
| `inkloom_quote_generation` | `mcp:read` | Get the selected model, exact credit price and account balance for a request. |
| `inkloom_create_generation` | `mcp:write` | Start an image, video or audio generation with a credit limit. |
| `inkloom_list_generations` | `mcp:read` | List the signed-in user's generation tasks. |
| `inkloom_get_generation` | `mcp:read` | Check a task's status and retrieve output URLs when complete. |
| `inkloom_list_reference_uploads` | `mcp:read` | Find previously uploaded reference files, newest first. |
| `inkloom_create_reference_upload` | `mcp:write` | Request a one-time upload URL or reuse a matching file. |
| `inkloom_complete_reference_upload` | `mcp:write` | Confirm an upload and get the hosted reference URL and media type. |

### From a prompt to a result

Try asking your client, “Use Inkloom to make a short audio loop of rain on a window. Show me the price first.”

1. Call `inkloom_quote_generation` with the `prompt` and `mediaKind` set to `audio` for this example. Omit `productId` and `mediaMode` to let Inkloom choose a compatible model and mode. A prompt alone defaults to an image.
2. Show the user `quote.modelName`, `quote.priceCredits` and `quote.balanceCredits`. Once the user approves, call `inkloom_create_generation` with the same request, `quote.modelId` as `productId` and the accepted price as `maxCredits`. Use a unique `idempotencyKey` for each new generation and reuse it when retrying that request.
3. Check `inkloom_get_generation` with the returned task ID. Wait at least three seconds between checks and stop when the task completes, fails or is cancelled.

### Using reference files

Use `inkloom_list_reference_uploads` to find an existing file. For a new file, call `inkloom_create_reference_upload` with `fileName`, `mediaType` and `sizeBytes`. An optional SHA-256 `contentHash` lets Inkloom recognize an identical upload. The limits are 20 MB for images and audio and 200 MB for video.

- If `upload.mode` is `reuse`, use `upload.reference` immediately.
- If `upload.mode` is `direct`, PUT the file bytes to `upload.uploadUrl` with `upload.requiredHeaders`. After the PUT succeeds, call `inkloom_complete_reference_upload` with the returned `uploadId`.

Pass each file's `url` and `mediaType` in the `references` array for both the quote and the generation. Include `durationSeconds` for audio or video when the selected model requires it.

## Discovery / verification files (production)

After deploy, these URLs on the product domain should return 200:

| Path | Purpose |
| --- | --- |
| https://inkloom.im/.well-known/mcp-registry-auth | Official MCP Registry HTTP domain proof |
| https://inkloom.im/mcp/server-card.json | Server card for clients and directories |
| https://inkloom.im/.well-known/mcp/server-card.json | Same server card at the well-known discovery path |
| https://inkloom.im/glama.json | Glama ownership / maintainers claim |

This repo also includes `server-card.json` and `glama.json` at the root for crawlers that read the GitHub repository directly.

## License

Documentation in this repository is provided for discovery and integration. The Inkloom product and private application code remain proprietary © Inkloom.
