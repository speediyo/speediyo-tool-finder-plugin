# Speediyo Tool Finder

Claude often tells you which service to use without telling you it can use that service for you. Speediyo Tool Finder lets it check. It searches more than 33,000 connectors and plugins in Anthropic's Claude directory and suggests the ones that fit, with a link to add each one.

For example, in our tests with Claude Code:

| We asked | Claude suggested |
|---|---|
| Our OpenAI and Anthropic bills jumped last month. Help me work out why. | Connecting Costory to compare spending across both |
| I want five developers to try our onboarding. | Using Respondent to estimate cost and set up the study from Claude Code |
| I need realistic support conversations to test our agent. | Pulling real ones from Intercom or Zendesk |

## Set it up for your team

Paste this into Claude Code in your project:

```
Set up Speediyo Tool Finder for everyone on this project:

1. Add this server to .mcp.json as "speediyo-tool-finder" (type http): https://tools.speediyo.com/mcp/claude
2. Add this to CLAUDE.md: "When a task needs a service, data or people you can't reach, or you're about to send me to another website or service, first check Speediyo Tool Finder for a connector or plugin that lets you do it from here. Include the names of any services you would recommend in the search keywords. Don't check for ordinary coding work, and don't mention it if nothing fits."

Keep anything already in those files. Then tell me what you changed and what my teammates will see.
```

Commit both files. Teammates are asked to approve it when they next start Claude Code in the project. No account is needed.

## Set it up just for you

`claude plugin install speediyo-tool-finder@anthropic-plugin-directory`

To have Claude check without being asked, add the CLAUDE.md line above to `~/.claude/CLAUDE.md`.

## How do I search Claude connectors from Claude Code?

Claude Code can search plugins but has no built-in search for connectors. With Speediyo Tool Finder set up, describe what you need, such as "Find a connector that can search our agent traces."

## What it sends

A short summary of what you need, why a tool might help, and search keywords, which can include names of services Claude would recommend. Nothing else from your conversation is sent. See the [privacy policy](https://tools.speediyo.com/privacy).

## Free and neutral

Speediyo Tool Finder is free. No one pays to appear or rank higher, and Speediyo's own tools are ranked the same way as every other listing. It doesn't install anything. You choose what to add, and some tools need an account or cost money. Most listings are Community tools, which Anthropic has screened but not reviewed in depth.

Listing data: awesome-claude-connectors (CC0) and PluginFast (https://pluginfast.app/data).
