# Deploy & directory notes

## Production verification files

Served from the Inkloom web app (`apps/web/public/…` in the private monorepo):

- `/.well-known/mcp-registry-auth` — plain text `v=MCPv1; k=ed25519; p=…`
- `/mcp/server-card.json` and `/.well-known/mcp/server-card.json` — same payload as `server-card.json` in this repo
- `/glama.json` — same payload as `glama.json` in this repo

## Sync a release

1. Fetch both server cards from `https://inkloom.im` and verify that the JSON payloads match.
2. Copy the verified card to [server-card.json](server-card.json). Check that `version` and `serverInfo.version` agree.
3. Update the [README tool table](README.md#exposed-tools) and version in the same commit. Check each tool's name and required scopes against the server. Review the diff for stale entries before publishing.

## Cloudflare / Smithery crawlers

Smithery scans with User-Agent `SmitheryBot/1.0 (+https://smithery.ai)` from Cloudflare Workers.

If scan returns **403**:

1. Check that both static server card URLs above return HTTP 200 with the same JSON.
2. Ensure unauthenticated MCP requests return **401** (not 403) so OAuth discovery works.
3. Cloudflare Free + Bot Fight Mode cannot be skipped with WAF custom rules. Options:
   - Security → WAF → Tools → IP Access Rules → Allow (only if you have a stable Smithery IP range — often unavailable for Workers egress)
   - Or disable Bot Fight Mode (site-wide)
   - Or upgrade to Pro and add Custom Rule: `(http.user_agent contains "SmitheryBot")` → Skip → Super Bot Fight Mode

No Cloudflare API credentials were available in this environment; apply the dashboard steps manually if Bot Fight Mode blocks Smithery.
