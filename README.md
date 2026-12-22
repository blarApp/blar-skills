# Blar for Claude, Codex and Antigravity

This plugin connects your AI assistant to your company's Blar account and adds Blar's skills. With
it, the assistant can read how your customer accounts activate, what Blar's nudges and AI agent
achieve, and what your users ask. It first agrees with you on what counts as an activated account,
measures your activation on that definition, and suggests what to change. With your confirmation it
corrects your Blar documentation, curates your feature catalog, and builds or changes your
activation pipeline.

## Skills

| Skill | Use it to |
| --- | --- |
| `blar-activation` | Measure activation, health, nudges and support, and correct documentation and features |
| `blar-pipelines` | Design, build and publish an activation pipeline: its start, end, stages and time limits |
| `blar-events` | Configure the product events activation runs on and tie them to features |
| `blar-milestones` | Write the steps of a pipeline, choose their thresholds and arrange them on the board |
| `blar-messages` | Write the fixed messages and forms Blar sends, and shape what it writes on its own |
| `blar-whatsapp` | Review WhatsApp templates and messages against Meta's policies: categories, prohibited content, opt-out, limits and blocks |

You need a Blar account. Everything the connector reads or changes belongs only to your company.

## Install

**Claude (web and desktop, paid plans)**

1. Download `blar-plugin.zip` from the [latest release](https://github.com/blarApp/blar-skills/releases/latest).
2. Go to Customize > Plugins > Add > Upload plugin and choose the zip.
3. Open the plugin's Connectors tab, connect Blar, and sign in with your Blar account.
4. On Team and Enterprise plans, an owner can publish the plugin to the organization, as available,
   installed by default or required. Each member then connects Blar with their own account.

To update, upload the zip from the newest release the same way.

**Claude Code**

```
/plugin marketplace add blarApp/blar-skills
/plugin install blar@blar
```

The plugin brings the connector and the skills. Run `/mcp` and sign in to the Blar connector.

**Codex**

```bash
codex plugin marketplace add blarApp/blar-skills
codex plugin add blar@blar
codex mcp login blar
```

The plugin brings the connector and the skills. The last command opens the browser to sign in.

**Antigravity CLI**

```bash
agy plugin install https://github.com/blarApp/blar-skills
```

The plugin brings the connector and the skills. Run `/plugin` inside `agy`, expand **blar** under
Installed and choose **Sign in**.

**Other agents (Cursor, GitHub Copilot and more)**

```bash
npx skills add blarApp/blar-skills
```

This installs only the skills. Add the Blar MCP server to your agent as a remote HTTP server at
`https://api.blar.io/api/mcp` and sign in with your Blar account.

## Permissions

Reading is granted by default. Editing documentation, reading or editing features, and changing the
activation setup (pipelines, events, milestones and messages) are separate permissions, approved on
Blar's consent screen when you connect. Features and the activation setup also require a Blar admin
account. Changes to milestones and boards stay in draft until you tell the assistant to publish them.

## Try

- "How is our activation going?"
- "Show the activation curve by weekly cohort, by segment."
- "How many accounts created 100 products within their first 30 days?"
- "Why did the AI agent hand conversations to the team this month, and what should we fix?"
- "Build a 14-day free trial pipeline that ends on the first payment."
- "Add a step for importing customers to set-up, and show me the board before publishing."
- "Review our WhatsApp templates: which ones risk being moved to marketing?"
