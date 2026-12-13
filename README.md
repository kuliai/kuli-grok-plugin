# Kuli for Grok Build

Connect Grok Build to your [Kuli](https://kuli.one/) workspace. Kuli is an influencer marketing platform for brand and agency teams: it analyses what creators actually post, not just their follower counts.

This plugin contains no code. It points Grok Build at Kuli's hosted remote MCP server.

## What you can do

- Find and vet creators on TikTok, Instagram and YouTube for a brief
- Organise shortlists and creator lists
- Run and review Scouts (recurring creator discovery)
- Track campaigns, creator rosters and posts
- Read and refine analysis reports
- Draft and revise outreach emails

## Install

```bash
grok plugin install kuli --trust
```

On first use Grok Build opens a browser window to sign in to Kuli.

## Requirements

- An existing Kuli account. Features depend on your workspace permissions.
- Multi-factor authentication enrolled on your Kuli account. Connections require it.

## How it connects

| | |
| --- | --- |
| MCP endpoint | `https://mcp.kuli.one/mcp/` (streamable HTTP) |
| Authentication | OAuth 2.1 with dynamic client registration and PKCE (S256); consent screen on kuli.one |
| Credentials stored by the plugin | None. Tokens are issued per user by Kuli's OAuth server |
| Data access | Only the signed-in user's company workspace |

## Safety

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`). Most tools only read. Write tools change data inside your Kuli workspace (lists, campaigns, Scouts, drafts).

Sending email is the only action that leaves your workspace: `send_outreach_message` and `send_outreach_batch` are marked destructive and must only run after you approve the exact recipient, subject and body. Kuli does not process payments.

## Links

- Website: https://kuli.one/
- Privacy policy: https://kuli.one/privacy-policy/
- Terms: https://kuli.one/termsandconditions/
- Support: https://kuli.one/contact/

## License

MIT
