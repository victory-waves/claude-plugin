# Victory Waves for Claude

Ask about your campaign's voters and progress in plain words, from Claude Code or claude.ai. Victory Waves answers with exact counts and breakdowns from your own campaign's data.

- **Voters and lists:** how many voters match an audience you describe, broken down by age, party, city, district or another field; your saved lists; save a new audience as a list.
- **Field:** doors, calls and texts logged, support levels, and canvass turf and phone bank progress.
- **Money and ads:** donations by month and source, and Meta ad spend and reach.
- **Plan:** your canvass and call scripts and strategy documents.

Counts and breakdowns only: no tool returns a voter's name, address or phone number, and no voter file rows leave Victory Waves. Donor names appear only when you ask for them. Every tool only reads, except saving a list.

## Who can connect

Owners and Admins of a Victory Waves campaign on an active plan. You sign in with your Victory Waves account; there is no key to copy.

## Install in Claude Code

In Claude Code:

```
/plugin marketplace add victory-waves/claude-plugin
/plugin install victory-waves@victory-waves
```

Then run `/mcp`, pick **victory-waves** and sign in. Your browser opens the Victory Waves sign-in; choose Allow.

The plugin adds the Victory Waves MCP server (`https://www.victorywaves.com/api/mcp`) and two skills:

- `voter-counts`: counting and breaking down an audience, and saving it as a list.
- `campaign-progress`: doors, calls, turfs, phone banks, money raised, ad spend and the dashboard summary.

## Use it in claude.ai or the Claude desktop app

No plugin needed. In Claude, open Settings › Connectors › Add custom connector, name it Victory Waves, paste `https://www.victorywaves.com/api/mcp` and sign in.

## Try asking

- How many voters in my district are under 30, broken down by party?
- Give me this week's campaign update: supporters against our win number, doors and calls in the last 7 days.
- How much have we raised by month since July, and from which sources?
- Which canvass turfs are less than half done?

## Limits

Voter and interaction counts share a budget of 50 calls every 5 minutes for each campaign. Ask for one breakdown instead of many separate counts.

## Help, privacy and terms

- Setup guide: https://www.victorywaves.com/help/mcp
- Support: info@victorywaves.com
- Privacy policy: https://www.victorywaves.com/legal/privacy-policy
- Terms of service: https://www.victorywaves.com/legal/terms

## License

MIT. See [LICENSE](LICENSE).
