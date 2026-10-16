---
name: verify-emails
description: Use when the user wants to check whether email addresses are real and deliverable, clean a list before sending, review past verification jobs or statistics, check their BillionVerify credit balance, or manage BillionVerify webhooks.
---

# Verify emails with BillionVerify

The BillionVerify connector checks whether an email address can receive mail. It looks at syntax, the domain's mail servers, and optionally the mailbox itself over SMTP.

## Pick the right tool

- One address: `verify_single_email`. Set `check_smtp` to true only when the user wants a mailbox-level check; it is slower.
- Two to 50 addresses: `verify_batch_emails` with all addresses in one call. Split larger lists into chunks of 50 and tell the user how many chunks you ran.
- Credit balance: `get_account_balance`.
- Past results: `get_verification_history` for a list, `get_verification_stats` for totals over `7d`, `30d`, `90d` or `1y`.
- Asynchronous jobs: `get_task_status`, then `get_download_url` once the job is complete. Use the result filters (`valid`, `invalid`, `catchall`, `role`, `disposable`, `unknown`) when the user wants only some rows.
- Webhooks: `list_webhooks`, `create_webhook` (events `file.completed`, `file.failed`), `delete_webhook`. Confirm the webhook ID with the user before deleting.

## Report results

- Lead with the verdict for each address: valid, invalid, catch-all, disposable, role account or unknown.
- For a batch, give counts per verdict first, then list the addresses that should not be sent to.
- Say "unknown" plainly when the mail server did not give a definite answer. Do not guess.
- Verification uses the account's credits. Before verifying a large list, tell the user how many addresses you are about to check.

## Limits

- The connector verifies addresses the user provides. It does not find, guess or generate email addresses, and it does not send email.
