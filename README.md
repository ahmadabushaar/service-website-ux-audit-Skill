# Service Website UX Audit

UX audit for trade and service websites, from first visit to quote request, on 6 devices, with a scored report.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic; the agent answers in your language.

## Features

- Tests a service or trades website the way a real customer uses it: from landing to asking for a quote.
- Checks every screen size, real performance (Core Web Vitals) and a slow-3G connection.
- Uses customer personas and a conversion-funnel audit to find where visitors drop off.
- Covers navigation, content, forms, contact options, trust signals and mobile.

## Example prompts

Just ask in plain language, in any language. For example:

> Audit the UX of https://example.com

> Why doesn't anyone contact me through my website?

> Review my quote request form

> How does my site look and perform on a cheap phone?

## What you get

A UX report with the leak points ranked by impact, and concrete fixes for each.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/service-website-ux-audit-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/service-website-ux-audit-Skill.git ~/.claude/skills/professional-service-ux-audit   # Claude Code
git clone https://github.com/ahmadabushaar/service-website-ux-audit-Skill.git .agents/skills/professional-service-ux-audit     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [service-website-quote-wizard-architect-Skill](https://github.com/ahmadabushaar/service-website-quote-wizard-architect-Skill)
- [seo-and-local-seo-audit-Skill](https://github.com/ahmadabushaar/seo-and-local-seo-audit-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتفحص موقع خدمات متل زبون حقيقي، من أول زيارة لطلب عرض السعر، وبتلاقي وين عم يضيع الزبون وكيف تصلحه.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/service-website-ux-audit-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
