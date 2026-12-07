---
layout: post
title: "Turning Down Claude Code's Token Burn"
description: "Claude Code started drafting bug reports for Anthropic on my dime. Here's how to turn that off, plus the settings that actually cut token use."
date: 2026-12-06
tags: [ai, claude, tools]
---

This morning a [Hacker News thread](https://news.ycombinator.com/item?id=50788769) went by titled "Claude now burns your own tokens preparing bug reports for Anthropic." That's a bit dramatic, but it's not wrong.

Recent versions of Claude Code have a `SendFeedback` tool. When Claude decides something went wrong (a tool failed, you sound annoyed, it made a mistake), it writes up a feedback draft. Nothing gets sent without you: the draft sits on your machine and you get a card at the end of the turn to send or dismiss it. But writing the draft costs tokens, and those are your tokens. It's on by default.

The thread said you could turn it off and then didn't say how. So here's how, plus everything else I changed while I was in there.

## Turning Off Feedback Drafts

Everything below goes in `~/.claude/settings.json`, which applies to every project. The [documented setting](https://code.claude.com/docs/en/settings-reference#feedbackdrafts) is:

```json
{
  "feedbackDrafts": "off"
}
```

You can also just deny the tool outright, the same way you'd deny any other tool:

```json
{
  "permissions": {
    "deny": ["SendFeedback"]
  }
}
```

I did the second one first, then found the first one. Having both doesn't hurt. If you already have a `permissions.deny` list, add to it instead of making a second `permissions` block.

If you'd rather kill feedback entirely, including `/feedback`, `/bug` and `/share`, there's an environment variable, `DISABLE_FEEDBACK_COMMAND=1`.

## Use a Cheaper Model

This one matters more than everything else in this post combined. I had `"model": "opus"`. Anthropic's own [cost guidance](https://code.claude.com/docs/en/costs) says Sonnet is fine for most coding and to save Opus for the hard stuff, so:

```json
{
  "model": "sonnet"
}
```

When I actually need Opus, `/model opus` switches for the session.

Subagents are the other place this adds up. Claude Code spins them up to search code or read pages, and by default they run on whatever you're running. Most of that work is simple enough for Haiku.

## Environment Variables

Some of the useful knobs are [environment variables](https://code.claude.com/docs/en/env-vars) rather than settings. You don't need to touch your shell profile, because `settings.json` has an `env` key for them. Here's what I ended up with:

```json
{
  "model": "sonnet",
  "feedbackDrafts": "off",
  "permissions": {
    "deny": ["SendFeedback"]
  },
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_EFFORT_LEVEL": "medium"
  }
}
```

`CLAUDE_CODE_SUBAGENT_MODEL` is the Haiku thing. An agent that asks for a specific model still gets it.

`CLAUDE_CODE_EFFORT_LEVEL` controls how hard the model thinks before answering, and thinking tokens are tokens. Valid values are `low`, `medium`, `high`, `xhigh` and `max`. There is also an `effortLevel` setting, but in user settings it's ignored for the current models (Opus 5.5, Sonnet 5.5 and Haiku 5.5), which is a fun thing to discover after you've set it. The catch with the environment variable is that it overrides `/effort`, so to crank it up for one gnarly problem you have to edit the file.

Restart Claude Code after changing these. Environment variables are only read at startup.

A few others I didn't set but you might want:

- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, a number from 1 to 100. Lower means Claude Code summarizes the conversation earlier, so every request carries less history.
- `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` caps sessions at 200K tokens instead of a million. If you've ever let a session run all afternoon, you know why.
- `MAX_MCP_OUTPUT_TOKENS` limits how much an MCP tool can dump into the conversation. The default is 25,000.
- `BASH_MAX_OUTPUT_LENGTH` does the same for shell output. The default is 30,000 characters.

## Don't Bother

`MAX_THINKING_TOKENS=0` is the usual internet advice for turning thinking off. It does nothing on the current models, which can't turn thinking off. That's what the effort setting is for.

`DISABLE_PROMPT_CACHING` makes things more expensive. I'm only mentioning it because it sounds like it might save something.

Disabling your claude.ai connectors (`"disableClaudeAiConnectors": true`) used to be worth it, but tool definitions now load only when they're needed, so it saves less than it did. If you have some you never use, turn them off in `/mcp` instead.

## Habits

Settings only go so far. Most of the waste is a long conversation getting resent with every message. From the same [cost page](https://code.claude.com/docs/en/costs):

- `/clear` between unrelated tasks. `/rename` the session first if you want to `/resume` it later.
- `/compact` with a focus, like `/compact keep the test failures`, shrinks a long conversation without losing the part you care about.
- `/context` and `/usage` show where the tokens are actually going. Look before you guess.
- Keep `CLAUDE.md` under about 200 lines. It gets sent every time.

None of this is hard. It's just not the default.
