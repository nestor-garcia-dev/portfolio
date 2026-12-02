# Portfolio publishing rules

This repository is public-facing. Keep content factual, concise, and useful to someone evaluating Nestor Garcia's engineering work.

- Working plans, career strategy, unpublished drafts, and publication checklists belong in the separate sibling `portfolio-planning` repository, which must remain private.
- Do not copy application source, customer records, logs, credentials, or production exports into this repository.
- Feature a project only when its write-up explains implemented behavior and has working exploration links.
- Use `templates/project-writeup.md` for new projects. Keep detailed content in the project's own repository; this repository is the index.
- Use Dinaryo as the public product name. Ledgerly is an internal identifier.
- Dinaryo reconciles money; it does not process payments. Business volumes are approximate and business-reported, not product revenue.
- No invented performance, uptime, customer, defect, or adoption claims.
- Preserve the user's professional experience alongside independent projects.
- Do not publish a job level (Senior, Staff, Principal, and similar). Describe the work and ownership so the copy stays accurate if the title changes. Do not state a years-of-experience count; it goes stale.
- Before publication, review the exact staged files and their history. Git ignore rules do not make tracked content private.

## Build for the next maintainer

Work for a person, or an agent session, that starts 4 or 9 months from now with only this repository and the places it points to. They must be able to find what exists, why it is that way, and how to change, verify, and undo it. Nothing may depend on chat history, agent memory, or one person's recollection.

- Anything set up outside the repository (an account, a service, a published page) is recorded here: what, why, where, and how to undo it. Never record passwords, keys, or private data; point to where they are kept.
- A recurring or recovery task has written steps and the expected result.
- A decision that is costly to reverse is recorded with its reasons and the options rejected.
- Update the docs in the change that makes them wrong. State what is planned and what exists separately.
- Prefer the plainer, standard tool that is easier to hand over.
