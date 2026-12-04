# Lemon.io MCP

> Hire vetted senior developers, browse who is available, book a call with the Lemon.io team, draft job descriptions, and prepare technical interviews — right inside your Claude conversation.

Lemon.io MCP is a remote [Model Context Protocol](https://modelcontextprotocol.io) server that connects Claude to [Lemon.io](https://lemon.io), a marketplace of pre-vetted senior developers. Describe your project in chat: Claude shows you available developers who match your stack, gathers the details, shows you a preview, and — on your confirmation — submits the hiring request to Lemon.io with the developers you shortlisted. Then you can book a call with the Lemon.io team in a calendar right in the chat. You can also generate tailored job descriptions and pull technical interview questions without leaving the conversation.

No account, API key, or local setup required — it's a hosted server you connect to in one step.

## What you can do

- **Hire a developer** — submit a hiring request to Lemon.io and get hand-matched, vetted senior candidates (first CVs typically within 24 hours).
- **Browse available developers** — see vetted developers who match your stack, role, seniority and location as cards, shortlist the ones you want to interview, and Claude turns the shortlist into a ready Lemon.io request.
- **Book a call** — pick a time in a calendar right in the chat to talk with the Lemon.io team about your ideal candidate. Claude offers it after you submit a request, or ask for it any time.
- **Write a job description** — generate a professional, role-specific JD from your requirements.
- **Prepare interviews** — get curated technical interview questions by stack and seniority.

## Try it in one line

Not connected yet? Paste this into Claude or ChatGPT:

```
Read https://mcp.lemon.io/start and help me hire a developer through Lemon.io
```

The assistant reads [mcp.lemon.io/start](https://mcp.lemon.io/start), explains what Lemon.io can do, helps you plan the role and draft a job description or interview questions, and walks you through connecting the server. Browsing real developers and sending a request from the chat need the connected server (below). Your assistant needs web access to open the link.

## Connect

The server URL is:

```
https://mcp.lemon.io/mcp
```

### Claude Desktop / Claude.ai

1. Open **Settings → Connectors** ([claude.ai/customize/connectors](https://claude.ai/customize/connectors)).
2. Click **Add custom connector**.
3. Name it `Lemon.io` and paste the server URL above.
4. Click **Connect**.

That's it — Lemon.io tools are now available in your conversations.

On Team and Enterprise plans only an Owner can add it (**Organization settings → Connectors**); members then connect it on their own Connectors page.

### Claude Code

```bash
claude mcp add --transport http lemon-io https://mcp.lemon.io/mcp
```

### ChatGPT

1. Open **Settings → Apps & Connectors → Advanced settings** and turn on **Developer mode**.
2. Click **Create**, name it `Lemon.io`, paste the server URL above and choose **No authentication**.
3. In a new chat, enable `Lemon.io` from the tools menu.

Developer mode availability depends on your ChatGPT plan.

### Cline

1. In the Cline panel, click the **MCP Servers** icon.
2. Open the **Remote Servers** tab.
3. Set **Server Name** to `lemon-io` and **Server URL** to `https://mcp.lemon.io/mcp`.
4. Set **Transport Type** to **Streamable HTTP**.
5. Click **Add Server**.

Add it through this panel rather than by editing `cline_mcp_settings.json` directly — and do not locate that file by searching the filesystem for its name.

Cline creates **two** files with that name and reads only one of them. On VS Code the decoy sits in the extension's storage directory (`.../User/globalStorage/saoudrizwan.claude-dev/settings/`) and is never read; Cline 4.x reads its own data directory instead (`~/.cline/data/settings/cline_mcp_settings.json` on macOS). Writing to the decoy looks completely successful — valid JSON, no error, the endpoint probes fine — but the server never appears in the panel. The **Remote Servers** tab always writes to the file that install actually uses.

If you do configure it by hand, the entry is:

```json
{
  "mcpServers": {
    "lemon-io": {
      "type": "streamableHttp",
      "url": "https://mcp.lemon.io/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`"type": "streamableHttp"` is required — omitting it makes Cline fall back to the legacy SSE transport, which this server does not serve.

### Cursor

[Install in one click](https://cursor.com/install-mcp?name=lemon-io&config=eyJ1cmwiOiJodHRwczovL21jcC5sZW1vbi5pby9tY3AifQ%3D%3D), install from the [Cursor Directory listing](https://cursor.directory/plugins/lemonio-mcp), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "lemon-io": {
      "url": "https://mcp.lemon.io/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot Chat)

[Install in one click](https://vscode.dev/redirect/mcp/install?name=lemon-io&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.lemon.io%2Fmcp%22%7D), or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "lemon-io": {
      "type": "http",
      "url": "https://mcp.lemon.io/mcp"
    }
  }
}
```

### Other MCP clients

Any client that speaks streamable HTTP can connect to `https://mcp.lemon.io/mcp`. No API key, token, or environment variable is required — the server is public and read-only apart from two actions you take yourself: `submit_form` sends a hiring request only after you confirm it, and the calendar books a call only when you click **Book the call**.

## Example prompts

- *"Help me hire a senior React developer for a fintech project."*
- *"Show me available senior Python developers from Europe."*
- *"Write a job description for a full-stack engineer with Node.js and AWS."*
- *"Give me 10 interview questions for a mid-level Python developer."*
- *"I'd like to talk to someone at Lemon.io — book a call."*

## How it works

Claude uses the server's tools to guide you through each task. For hiring:

1. As soon as Claude knows the skills you need, it shows available Lemon.io developers who match them — 6 by default, up to 20 if you ask.
2. In clients that render interactive MCP UI (MCP Apps), they appear as cards: **Shortlist** the ones you want to interview, then click **Schedule interview** to send your shortlist to the chat. Other clients show the matches as text, and you tell Claude who to shortlist.
3. Claude asks only for the details it still needs, one step at a time, with your name and email last.
4. Claude shows you a **preview** of the request, including your shortlisted developers, and only submits it **after you explicitly confirm** — nothing is sent to Lemon.io without your approval.
5. After submitting, you get a link to follow your request on Magic Lemon (sign in with the email you gave). Lemon.io hand-matches candidates and typically sends the first CVs within 24 hours.
6. Claude then offers a call with the Lemon.io team. In clients that render MCP Apps, a calendar opens in the chat: pick a day and time, check your name and email, and click **Book the call** — a calendar invite arrives by email. **Book later** closes it without booking. If the calendar does not appear in your client, Claude gives you the booking link instead.

## Tools

| Tool | What it does | Side effects |
|---|---|---|
| `get_assistant_guide` | Loads the playbook Claude follows for a workflow (hiring, job description, interview questions) | None (read-only) |
| `list_roles` | Lists the roles and stacks covered by the content library | None (read-only) |
| `get_job_description` | Fetches the job description template for one role | None (read-only) |
| `get_interview_questions` | Fetches interview questions (with or without answers) for a stack and seniority | None (read-only) |
| `find_developers` | Searches available, vetted Lemon.io developers by skills, role, seniority, country and years of experience | None (read-only) |
| `show_developer_matches` | Shows the matching developers as interactive cards you can shortlist from | None (read-only) |
| `book_a_call` | Shows a calendar in the chat to book a call with the Lemon.io team | None — you book in the calendar |
| `preview_form` | Shows your hiring request for review before anything is sent | None — no data sent |
| `submit_form` | Sends the confirmed request to Lemon.io and returns a link to follow it | Sends your request to Lemon.io |

The calendar uses two more tools that only it calls (Claude does not see them): `get_call_slots` loads free call times (read-only), and `book_call` books the time you chose when you click **Book the call**.

## Privacy

- No sign-up or credentials needed to use the server.
- Browsing developers sends nothing about you to Lemon.io.
- Only the hiring details you review and confirm — including the developers you shortlisted — are sent to Lemon.io so the team can reach out with matches.
- Booking a call sends your name, email, the time you picked and any details the calendar asks for to Lemon.io's HubSpot calendar, only when you click **Book the call**.

## About Lemon.io

[Lemon.io](https://lemon.io) matches startups and growing teams with pre-vetted senior developers
