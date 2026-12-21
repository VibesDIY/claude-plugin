# Vibes DIY — Claude Code plugin

Vibes DIY is a Claude Code plugin that bundles the `vibes-diy` CLI so Claude can
turn a prompt into a deployed, shareable React mini-app. It adds the `vibes`
skill, which triggers ambiently and suggest-first — Claude proposes building a
small shareable app when your request fits, and only proceeds once you say yes.

## Vibes DIY connector

Vibes DIY: an agent that coordinates group plans and builds shared apps,
acting securely on behalf of whoever asks. Add the connector at
`https://mcp.vibes.diy/mcp` and ask for a sign-up sheet or poll for your
group. Setup guide:
https://good.vibes.diy/docs/claude-connector?utm_source=github-mcp-registry&utm_medium=listing&utm_campaign=ft-list-github-mcp-registry

The connector is a hosted service. This repository holds its public manifest
(`server.json`, listed in the MCP registry as `diy.vibes/mcp`), the Claude Code
plugin, and the setup guide.

## Install the plugin

```
/plugin marketplace add VibesDIY/claude-plugin
/plugin install vibes-diy@vibes-diy
```

## Usage

```
/vibes-diy:vibes <what you want>
```

or just describe a small shareable app and accept the suggestion.

## Contributing

This repository is generated and published automatically, so changes made
here are replaced on the next release. Questions, ideas and bug reports are
welcome at https://vibes.diy/help or help@vibes.diy, and the docs live at
https://good.vibes.diy/creator-documentation/.
