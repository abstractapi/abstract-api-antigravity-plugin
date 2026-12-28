# Abstract API: Email, Phone & IP

Check email addresses, phone numbers and IP addresses from Google Antigravity, on your own Abstract API plan. Ask the agent to clean a list, check a contact before you send, enrich a lead or screen a sign-up, and it calls Email Intelligence, Phone Intelligence or IP Intelligence for you.

## What you can look up

Depending on your plan:

- **Email addresses:** deliverability, disposable and free providers, catch-all domains, domain age and breach data.
- **Phone numbers:** validity, format, carrier, line type, location and risk.
- **IP addresses:** location, timezone, network (ASN), company, and VPN, proxy, Tor and hosting signals.

Each lookup takes one item or a list of up to 10, and returns the same answer the API returns for your plan. The agent can also read your plan and usage, and search the Abstract API docs to explain any field.

## Tools

All five tools are read-only.

| Tool | What it does |
|---|---|
| `lookup_email` | Checks one email address or a list of up to 10. |
| `lookup_phone` | Checks one phone number or a list of up to 10. |
| `lookup_ip` | Checks one IP address or a list of up to 10. |
| `get_usage` | Shows your plans and how many requests you have used. |
| `docs_search` | Searches the Abstract API documentation at docs.abstractapi.com. |

## Install

Install the plugin from GitHub with the Antigravity CLI:

```sh
agy plugin install https://github.com/abstractapi/abstract-api-antigravity-plugin
```

- **Endpoint:** `https://mcp.abstractapi.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth with your Abstract API account
- **Plans:** every Abstract API plan, including Free. The requests and limits of your plan apply.

The first time a tool runs, a browser window opens. Sign in with your Abstract API account and choose what the agent may do. If you do not have an account, every product has a free plan: [sign up at abstractapi.com](https://www.abstractapi.com).

Using another agent? Claude Code, Cursor and other MCP clients are covered in the [connect guide](https://docs.abstractapi.com/integrations/ai-assistants).

## What this plugin runs and sends

This plugin contains no code. It only adds one remote MCP server, `https://mcp.abstractapi.com/mcp`, run by Abstract API.

- Sign-in uses OAuth with your Abstract API account. The agent never sees your API keys.
- Abstract API receives only the items the agent asks it to look up, never your conversation.
- Each item looked up uses one request from that product's plan, the same as an API call. `get_usage` and `docs_search` use none.
- Lookups are processed under the Abstract API [Terms of Use](https://www.abstractapi.com/legal/legal) and [Privacy Policy](https://www.abstractapi.com/legal/legal#privacy).

You can disconnect at any time in your agent's settings. A connection also ends after 30 days without use, and after 90 days at most.

## Repository contents

| File | What it is |
|---|---|
| `plugin.json` | Antigravity plugin manifest |
| `mcp_config.json` | The remote MCP server the plugin adds |
| `assets/logo.svg` | Plugin logo |

## Support

- Guide: [docs.abstractapi.com/integrations/ai-assistants](https://docs.abstractapi.com/integrations/ai-assistants)
- Email: [support@abstractapi.com](mailto:support@abstractapi.com)
