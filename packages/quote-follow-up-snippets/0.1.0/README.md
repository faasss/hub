# Quote Follow-Up Snippets

Short messages for the awkward part of freelancing: sending a quote, then following up without sounding pushy. Every trigger opens an Espanso form, so you fill in the name, project and amount once and the finished message is typed for you. No placeholders are left behind to edit by hand.

## Triggers

| Trigger | When to use it | Form fields |
| --- | --- | --- |
| `:qsend` | Sending the quote itself | name, project, amount, scope, valid until |
| `:qd2` | Two days after sending, a light check-in | name, project |
| `:qd5` | Five days after sending, offer a start slot | name, project, amount, start option |
| `:qd9` | Nine days after sending, final polite note | name, project, valid until |
| `:qclose` | Closing the loop when there is no reply | name, project |
| `:qpay` | An invoice is past its due date | name, project, invoice, amount, due date |
| `:qscope` | Clarifying what is and is not included | project, included, excluded |
| `:qdeposit` | Asking for a deposit to book the slot | name, project, deposit, balance |

## How the rhythm works

The day numbers are a starting point, not a rule. Day 2 only checks the quote arrived. Day 5 adds something useful (a held start slot) instead of repeating the ask. Day 9 gives the client an easy way to say no or later, which is usually when the honest answer comes back. If there is still no reply, `:qclose` ends it cleanly and leaves the door open.

## Example

Type `:qd5`, fill in name `Alex`, project `the landing page refresh`, amount `$1,200`, start option `next Monday`, and you get:

> Hi Alex, following up on the landing page refresh quote ($1,200). If timing is the issue, I can hold a start slot for next Monday — just say the word.

Tip: keep the project field short, like `landing page refresh`, so the sentence reads naturally.

## Notes

- Plain YAML, no scripts, no network access, nothing stored.
- Works anywhere Espanso forms work: email, chat, invoicing tools.
- Edit the wording in `package.yml` to match your own voice; the form fields are the `[[field]]` markers inside each `form:` block.
