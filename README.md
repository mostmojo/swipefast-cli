# Swipefast CLI and agent skill

[![Claude builds a checkout in Swipefast as a draft, and a live price change waits for approval](docs/demo.gif)](https://swipefast.io/agents)

[![Swipefast MCP connector](https://glama.ai/mcp/connectors/io.github.mostmojo/swipefast/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.mostmojo/swipefast)

[Swipefast](https://swipefast.io) is the checkout your AI builds: a branded checkout with order bumps, one-click upsells, payment plans and courses, which Claude, ChatGPT and other AI apps can set up for you. You approve anything that touches money on a live checkout; other changes apply straight away and can be rolled back. [What the tools can do](#what-the-tools-can-do) lists every tool that publishes, sends, deletes, pays or changes access.

This repo has two things:

- **`swipefast`**, a command-line tool for your checkouts and sales.
- **A skill** that teaches AI agents (Claude Code, and any agent that reads Agent Skills) how to use Swipefast safely.

Both talk to the same [Swipefast MCP server](https://swipefast.io/developers/mcp) the AI apps use. This repo is only the client; Swipefast itself is hosted at swipefast.io.

**Try it with a 7-day free trial: [swipefast.io/agents](https://swipefast.io/agents)**

## Install

Node 18 or newer:

```bash
npm install -g swipefast
```

Or run it without installing: `npx swipefast --help`.

The agent skill is one folder you copy: see [The agent skill](#the-agent-skill) below.

## Sign in

```bash
swipefast login
```

Paste your API key when asked. It's in Swipefast under **Settings, Your connection key**. The key is saved in `~/.config/swipefast/config.json`, readable only by you. Prefer an environment variable? Set `SWIPEFAST_API_KEY` instead.

## Commands

```bash
swipefast whoami                  # your account in one look
swipefast products                # every checkout, live and draft
swipefast product the-offer-maker # one checkout, with its bump, upsell and links
swipefast orders --limit 20       # recent orders
swipefast revenue --days 30       # revenue, orders and refunds
swipefast stats the-offer-maker   # visits, conversion, bump and upsell take rates
swipefast findings                # what your performance rules flagged
swipefast publish the-offer-maker # ask to publish; you confirm it in Swipefast
swipefast tools                   # every tool, and whether it reads or writes
swipefast call create_coupon --code LAUNCH20 --kind percent --value 20
```

Add `--json` to any command for compact output, for scripts and agents.

`swipefast call <tool>` runs any tool on the MCP server, so new tools work here the day they ship. Pass arguments as `--name value` pairs, or all at once with `--args '{"days": 30}'`.

## What the tools can do

Most tools only read (sales, orders, stats, bookings, findings) and change nothing. The rest change things in your Swipefast account. This is everything they can do, in plain words.

### Money: waits for your approval

- On a **live** checkout, anything that touches money (a price, currency, billing, a delivery link, a payment plan, an early-bird price, a new order bump or upsell, a retention discount or pause) doesn't happen straight away. It becomes a request on your Approvals page in Swipefast, and you get an email.
- Affiliate commission tiers (`set_commission_tiers`) wait for your approval once your program has an approved affiliate.
- **Two tools pay or move money:** paying your affiliates by PayPal (`create_payout_run`) and moving a subscriber to a pricier plan (`change_subscription_plan`). Both always wait for your approval in Swipefast, and only work with an API key. Claude, ChatGPT and other apps that connect by signing in don't get them.
- Nothing here can refund a buyer.

### Publish and take down

- New checkouts are **drafts** until you publish them. `publish_checkout` only **asks**: you confirm with one tap in Swipefast.
- `unpublish_checkout` takes a live checkout offline **straight away**, without asking you in Swipefast. Buyers can't open it until you publish it again.
- `set_link_page` changes your public link-in-bio page. If it's already published, changes show straight away.

### Changes that apply straight away

These apply on a live checkout without an approval. Each is listed on your Approvals page, where you can roll it back:

- Wording, design and the sales page (`update_checkout`, `set_sales_page`, `edit_sales_page`)
- Switching, reordering or removing offers (`remove_order_bump`, `remove_upsell`, `set_offer_chain`)
- Lessons in a live course (`add_lesson`, `update_lesson`, `delete_lesson`)

Coupons (`create_coupon`) work at checkout as soon as they're made. You can switch them off in Swipefast.

### Delete

- `delete_lesson` deletes a lesson with its text, video and download. On a live course you can roll it back; on a draft course it's gone for good.
- `remove_order_bump`, `remove_upsell` and `remove_email_rule` remove an offer or an automation.

### Send emails and notify people

- `add_email_rule` adds buyers to a tag or sequence in your email tool (Kit, Mailchimp, ActiveCampaign, beehiiv, MailerLite, Kajabi or HighLevel) when they buy, refund, cancel, book or abandon a checkout. **Joining a sequence can start emails to your buyers.** It applies straight away, also on a live checkout.
- `cancel_booking` cancels a booked call **straight away, and it can't be undone**. The buyer is told by their calendar or by email. A paid call isn't refunded.
- `reschedule_booking` moves a booked call straight away, and the buyer is told the new time.

### Change who has access

- `add_coaching_clients` gives people access to book calls in your coaching package, and by default emails each of them an invite link.
- Every tool takes an optional `account`, so it can work in your other accounts (a second brand, or a client's account you manage), not only your own.

### What the agent skill tells AI apps

The skill in this repo tells agents to ask you before anything on this list that publishes, sends, deletes or notifies someone, and to name the checkout, lesson, booking or person first.

## The agent skill

`skills/swipefast/SKILL.md` tells an agent when to reach for Swipefast and the rules to follow: never invent prices or links, money changes on a live checkout go to approvals, publishing is your decision.

**Claude Code plugin** (the MCP server and the skill together):

```text
/plugin marketplace add mostmojo/swipefast-cli
/plugin install swipefast@swipefast
```

Then run `/mcp` and sign in to Swipefast when Claude Code asks.

**Any agent with Agent Skills** (Claude Code, Codex, Cursor, Cline and others), in one line:

```bash
npx skills add mostmojo/swipefast-cli
```

**Claude Code by hand:** copy the folder into your skills.

```bash
mkdir -p ~/.claude/skills && cp -r skills/swipefast ~/.claude/skills/
```

**Other agents** that read Agent Skills: point them at `skills/swipefast`. Agents without skills can read the same file as instructions.

The skill works with either the MCP server (best: [connect your AI app](https://swipefast.io/agents)) or this CLI.

## Connect an AI app instead

Step-by-step setup for [20 AI apps](https://swipefast.io/agents), including [Claude](https://swipefast.io/claude), [ChatGPT](https://swipefast.io/chatgpt), [Claude Code](https://swipefast.io/claude-code), [Cursor](https://swipefast.io/cursor), [Codex](https://swipefast.io/codex), [Gemini](https://swipefast.io/gemini), [VS Code](https://swipefast.io/vscode), [Grok](https://swipefast.io/grok), [Manus](https://swipefast.io/manus) and [OpenClaw](https://swipefast.io/openclaw). Automations: [Zapier](https://swipefast.io/zapier), [Make](https://swipefast.io/make), [n8n](https://swipefast.io/n8n).

## Links

- [Swipefast](https://swipefast.io): the checkout your AI builds, from $29 a month with a 7-day free trial, 0% of your sales except 0.2% on Stripe Tax orders
- [MCP server docs](https://swipefast.io/developers/mcp)
- [REST API](https://swipefast.io/developers/api)
- [Status](https://swipefast.io/status)

MIT licensed. Issues and ideas welcome.
