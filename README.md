# Pubkite for Claude

[![M8ven Score](https://m8ven.ai/badge/mcp/sureshchitmil-pubkite-claude-plugin-7esfz2?v=aa995f772c07f1b838ebca9d074bd328)](https://m8ven.ai/mcp/sureshchitmil-pubkite-claude-plugin-7esfz2?s=readme)

Plan, write, schedule and measure your social media posts from Claude with [Pubkite](https://pubkite.com).

Ask Claude what's scheduled this week, have it write captions in your brand voice, plan a week of posts at your best times, schedule them to Instagram, LinkedIn, Facebook and other networks, and review how they performed.

## What's inside

- **Pubkite MCP server** (`https://app.pubkite.com/mcp`): tools to list workspaces, channels and posts, read analytics and best times, use the ideas board, save drafts, schedule, edit or delete posts, and use Pubkite AI for captions, hashtags, translations and ideas.
- **Skills**
  - `schedule-post`: write and schedule one post safely, with a confirmation step.
  - `plan-week`: build a content plan around what's already scheduled, your ideas and your best times.
  - `performance-report`: a short, numbers-first report with next steps.

## Requirements

A Pubkite account with at least one workspace and a connected social channel. [Sign up free](https://pubkite.com/sign-up).

## Install

In Claude Code:

```
/plugin marketplace add pubkite/pubkite-claude-plugin
/plugin install pubkite@pubkite
```

Then run `/mcp`, choose **pubkite** and sign in. Choose which workspaces Claude may use and click **Allow**.

On claude.ai and Claude Desktop, add Pubkite from **Settings → Connectors**. See [pubkite.com/ai-apps](https://pubkite.com/ai-apps) for every app.

## Example prompts

- "What's scheduled on Pubkite this week?"
- "Write an Instagram caption about our weekend sale and save it as a draft."
- "Plan five LinkedIn posts for next week at our best times."
- "How did our posts do in the last 28 days?"

## Permissions and privacy

Claude acts as you, with your role in the workspaces you chose. It can't change billing, members, settings or connected social accounts. Scheduling publishes to your real accounts, so Claude confirms first. Disconnect any time in Pubkite under **Settings → Connected apps**.

- Documentation: https://pubkite.com/ai-apps
- Privacy policy: https://pubkite.com/privacy
- Terms: https://pubkite.com/terms
- Support: support@pubkite.com
