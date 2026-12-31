# Search live jobs from your AI assistant with the Sawell MCP server

The lists on this GitHub page show a limited number of roles. Connect Sawell to Claude, ChatGPT or another AI assistant to search the full job catalog in a chat, filter by place, pay or seniority, and save the roles you like.

**Server URL**

```text
https://mcp.sawell.app/mcp
```

**You need an active [Sawell membership](https://sawell.app/pricing?utm_source=github&utm_medium=org&utm_campaign=mcp-guide).** Anyone can connect and sign in, but without a membership each request returns a membership notice instead of jobs.

[Claude](#claude) · [Claude Code](#claude-code) · [ChatGPT](#chatgpt) · [VS Code](#vs-code) · [Other clients](#other-clients) · [Example prompts](#example-prompts) · [Tools](#tools) · [Troubleshooting](#troubleshooting)

## Claude

1. Open [Sawell in Claude's directory](https://claude.ai/directory/sawell) and choose **Connect**.
2. Sign in to Sawell, review the permissions and choose **Allow**.
3. In a chat, select **+**, then **Connectors**, and check that Sawell is on.

To add it by URL instead:

1. Open [Claude's connectors page](https://claude.ai/customize/connectors) and choose **Add**, then **Add custom connector**.
2. Paste `https://mcp.sawell.app/mcp` and continue. Choose **OAuth** as the sign-in method if asked.
3. Choose **Add**, then **Connect**, and sign in to Sawell.

On Claude Team and Enterprise plans, an organization owner may need to add the connector first.

## Claude Code

Add the server for all your projects:

```bash
claude mcp add --transport http --scope user sawell https://mcp.sawell.app/mcp
```

Then sign in through your browser:

```bash
claude mcp login sawell
```

You can also type `/mcp` in a Claude Code session and select **sawell** to sign in.

## ChatGPT

Your account or workspace must allow custom MCP servers.

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins) on the web, select the plus button, then **Add custom MCP server**.
2. Name it `Sawell`, paste `https://mcp.sawell.app/mcp` as the server URL and choose **OAuth**.
3. Review the notice, then select **Create as a plugin**.
4. Install the plugin and sign in to Sawell when asked.
5. In a chat, type `@` and select Sawell.

## VS Code

1. Open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP**, paste `https://mcp.sawell.app/mcp` and name the server `sawell`.
3. Accept the trust prompt and sign in to Sawell in your browser.

## Other clients

Your client must support remote MCP servers over Streamable HTTP with OAuth sign-in. Many clients accept this configuration; check your client's documentation for the file location and exact field names:

```json
{
  "mcpServers": {
    "sawell": {
      "type": "http",
      "url": "https://mcp.sawell.app/mcp"
    }
  }
}
```

There is no API key to copy. Sign in on Sawell's own page, and never paste your password into a chat.

## Example prompts

Change the role, place or dates to match your search.

- Use Sawell to find new grad software engineer jobs in the US posted in the past three days.
- Use Sawell to find marketing internships in Toronto. Show up to ten with pay if listed.
- Use Sawell to find remote product designer jobs in the UK that pay at least £50,000.
- Open the first two jobs and compare the daily work and required experience. Include the employer links.
- Save the first role to my Sawell Saved Jobs.
- Which jobs have I applied to on Sawell?

## Tools

| Tool | What it does |
|---|---|
| `search_jobs` | Searches by title or keywords. Filters: city, country, remote, seniority, employment type, posting date and minimum salary. |
| `get_job` | Shows the full description, location, salary when known and the employer's application link. |
| `save_job` | Adds a job to your Saved Jobs. |
| `unsave_job` | Removes a job from your Saved Jobs. |
| `list_saved_jobs` | Lists your Saved Jobs. |
| `list_applications` | Lists the applications tracked in your Sawell account, with their status. |
| `get_auto_apply_progress` | Shows where your Auto Apply jobs stand. |

The server cannot submit applications, spend credits, start Auto Apply or edit your resume. Do those in the Sawell app or at [sawell.app](https://sawell.app/?utm_source=github&utm_medium=org&utm_campaign=mcp-guide).

## Troubleshooting

**"A Sawell membership is required"**: Check that you signed in with the account that holds the membership. If you just subscribed, wait a minute and try again.

**Request limit reached**: Each member has a daily and a per-minute limit across all connected assistants. See your usage and reset time under [AI assistants](https://sawell.app/app/profile/ai-assistants) in your profile.

**You signed up with Apple**: Set a password with **Forgot password** on the Sawell sign-in page, then sign in with your email.

**The assistant doesn't use Sawell**: Check that the connector is on for that chat, and start your request with "Use Sawell to…".

**No results**: Searches cover the past month by default. Remove a filter or try a broader job title.

Before you apply, check on the employer's site that the role is still open.

[What Sawell shares and stores](https://sawell.app/ai-assistants?utm_source=github&utm_medium=org&utm_campaign=mcp-guide) · [Privacy policy](https://sawell.app/privacy) · [Get help](mailto:customerservice@sawell.ai)
