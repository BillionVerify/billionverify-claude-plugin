# BillionVerify for Claude

Verify email addresses from Claude before you send to them. This plugin connects Claude to BillionVerify's hosted MCP server and adds a skill that tells Claude which verification tool to use and how to report the results.

Need to verify an email without Claude? The [BillionVerify Email Checker](https://billionverify.com/email-checker) is free and needs no sign-up: paste one address for a live SMTP mailbox and catch-all check (up to 20 a day), or paste or upload unlimited lists of up to 1,000 addresses each to screen format, domain mail records, disposable domains, role names and typos.

## Install

In Claude Code:

```
/plugin marketplace add BillionVerify/billionverify-claude-plugin
/plugin install billionverify@billionverify
```

In Claude (web, desktop, mobile), install BillionVerify from the plugin directory.

## What it does

- Verify one address, or up to 50 addresses in a single request, and get a verdict for each: valid, invalid, catch-all, disposable, role account or unknown.
- Review past verifications and totals for the last 7, 30 or 90 days or the last year.
- Check your remaining credit balance.
- Track asynchronous verification jobs and get download links for their results.
- Create, list and delete webhooks for job completion events.

## What it contains

- `.mcp.json`: the remote MCP server `https://mcp.billionverify.com/mcp` (Streamable HTTP).
- `skills/verify-emails/SKILL.md`: guidance for choosing tools and reporting results.

The plugin has no scripts, hooks or local binaries.

## Example prompts

- "Is support@billionverify.com a deliverable email address?"
- "Check these emails and tell me which ones will bounce: anna@example.com, sales@example.org, nobody@this-domain-does-not-exist-bv.com"
- "How many verification credits do I have left?"
- "Summarize my email verification results for the last 30 days."

## Sign-in and data

When you first use a BillionVerify tool, Claude asks you to connect the BillionVerify connector. You sign in with your BillionVerify account at billionverify.com over OAuth; no API key is stored in the plugin.

The plugin talks to one service: BillionVerify's MCP server at mcp.billionverify.com. It sends the email addresses you ask it to verify, and the requests you make for your balance, history, statistics, job results and webhooks. It does not read your files, chat history or environment variables, and it stores nothing itself. Verifying an address uses credits from your BillionVerify account.

## Links

- [BillionVerify Email Checker](https://billionverify.com/email-checker): free email checker with no sign-up, to check if an email address is valid and the mailbox exists
- Documentation: https://billionverify.com/docs/ai-guides/mcp
- Support: https://billionverify.com/contact
- Privacy policy: https://billionverify.com/privacy
- Terms of service: https://billionverify.com/terms
