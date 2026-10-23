# Ticket Fairy developer integration skills

Connect an organiser account, use the official CLI and MCP tools, integrate the API and webhooks, and read the official guides.

Official [Ticket Fairy](https://www.ticketfairy.com) agent skills, selected from the
[canonical collection](https://github.com/theticketfairy/agent-skills). Install this collection or the individual skills you
need; their names and instructions are the same in both repositories.

## Install

```sh
npx skills add theticketfairy/developer-integration-skills
```

List the available skills without installing:

```sh
npx skills add theticketfairy/developer-integration-skills --list
```

Or select one skill:

```sh
npx skills add theticketfairy/developer-integration-skills --skill connect-organiser-account
```

The current Skills CLI requires Node.js 22.20 or later. Skills install to your
current project by default. Choose the supported agent in the CLI. See the [Skills CLI documentation](https://skills.sh/docs/cli).

## Skills

| Skill | When to use it |
| --- | --- |
| [`connect-organiser-account`](skills/connect-organiser-account/SKILL.md) | Get a Ticket Fairy organiser credential for an AI agent, with the person's approval, and use it on the organiser API. Use when an agent must act for an organiser, for example to create events, read sales or copy an event's setup. |
| [`manage-events-with-the-cli`](skills/manage-events-with-the-cli/SKILL.md) | Manage Ticket Fairy events, tickets, orders, customers, invitations, promotions, check-in and webhooks with the official ticketfairy CLI or its MCP server. Use when an organiser wants an agent or a script to work on their own Ticket Fairy account. |
| [`answer-ticketfairy-questions`](skills/answer-ticketfairy-questions/SKILL.md) | Answer how-to questions about Ticket Fairy from the official guides, with the guides MCP server. Use when someone asks how to do something on Ticket Fairy, such as add a promo code, refund an order or scan tickets at the door. |
| [`build-with-the-ticketfairy-api`](skills/build-with-the-ticketfairy-api/SKILL.md) | Use Ticket Fairy access tokens, API keys and webhooks, and sell from your own app. Use when a developer integrates with Ticket Fairy. |
| [`connect-ticketfairy-integrations`](skills/connect-ticketfairy-integrations/SKILL.md) | Connect Ticket Fairy to Mailchimp, Zapier and other tools an organiser already uses. Use when an organiser wants their ticket data in another tool. |

## Authority and recovery

A skill grants no account permission and does not authorise sending messages,
creating tickets, refunding orders or taking payment. Keep each action within the
person's approved scope and current role. Buyer discovery is public and read-only;
buyer purchases use a separately supported handler and explicit approval of the
final tickets, total and currency, or continue in the official browser checkout.
Organiser credentials do not grant purchase authority. Keep credentials out of chat
and logs. After an uncertain change, recover its original result before
retrying; never issue a new refund, send or ticket grant to resolve uncertainty.

## Documentation and maintenance

- [Official guides](https://www.ticketfairy.com/guides), read live with the public
  [guides MCP server](https://www.ticketfairy.com/docs/mcp).
- [Developer documentation](https://www.ticketfairy.com/developers).
- [Published skill index](https://www.ticketfairy.com/.well-known/agent-skills/index.json).
- [Agent rules](AGENTS.md) and [canonical source](https://github.com/theticketfairy/agent-skills).

`SOURCE.json` records the canonical revision and skill hashes. Make instruction
changes in the canonical repository, then use its
`scripts/build_skill_repositories.py` to copy the reviewed release into this
repository. Do not maintain an independent fork of a skill here.

GitHub publication does not prove skills.sh indexing. Its
[FAQ](https://skills.sh/docs/faq) describes automatic listing through anonymous
Skills CLI installation telemetry. No installation count or indexing status is
claimed by this repository.

## Licence

MIT. See [LICENSE](LICENSE).
