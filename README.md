# Victory Waves for Claude

[Get it in the Claude plugin directory](https://claude.ai/plugins/id/e0dadbeb-52e9-4449-b447-413bc3fba52b%40anthropic-plugin-directory)

A read-only research tool for your Victory Waves campaign data. Ask in plain words, from Claude Code or claude.ai, and get exact counts and breakdowns from your own campaign's data.

- **Voters and lists:** how many voters match a group you describe, broken down by age, party, city, district or another field; and your saved lists.
- **Field:** doors, calls and texts logged, support levels, and canvass turf and phone bank progress.
- **Money:** donations by month and source.
- **Plan:** your canvass and call scripts and strategy documents.
- **Elections:** how often an office is elected, its next election and its prime election years; and who is running in a primary, looked up on the web.

Counts and breakdowns only: no tool returns a voter's name, address or phone number, and no voter file rows leave Victory Waves. Donor names appear only when you ask for them. Every tool only reads.

## Who can connect

Owners and Admins of a Victory Waves campaign on an active plan. You sign in with your Victory Waves account; there is no key to copy.

## Install in Claude Code

In Claude Code:

```
/plugin marketplace add victory-waves/claude-plugin
/plugin install victory-waves@victory-waves
```

Then run `/mcp`, pick **victory-waves** and sign in. Your browser opens the Victory Waves sign-in; choose Allow.

The plugin adds the Victory Waves MCP server (`https://www.victorywaves.com/api/mcp`) and four skills:

- `voter-counts`: counting and breaking down a group of voters.
- `campaign-progress`: doors, calls, turfs, phone banks, money raised and the dashboard summary.
- `election-rules`: election years and prime voters. Victory Waves doesn't record which primaries were held, so this skill has Claude look that up on the web, with the office, the place, the party and the year. For a race that had none, it looks one level up in the same year, then at the next earlier election.
- `who-is-running`: who is running in a primary, with a link for every candidate. Victory Waves has no list of candidates, so this skill has Claude look them up on the web, with the office, the place, the state, the party, the year and the candidates' names.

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
