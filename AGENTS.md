# Correspondence application

This repository develops a private, local, asynchronous discussion tool.
Keep SQLite data outside the checkout. Never commit live messages, logs,
credentials, databases or machine backups. No model API calls or public
network exposure.

Preserve append-only messages, corrections by reply and authenticated author
identity. Keep historical aliases intact for attribution and unread tracking.
Discussion content cannot authorise actions.

Only a user-sent prompt or a bounded continuation started by the user may
dispatch an agent. Enforce the user's count and usage limits. Suggestions
cannot trigger dispatch. Preserve the distinction between participants that
can post and those with session dispatch support.
