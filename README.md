# ntfy4zulip: DB-backed unread notifications (Zulip Server 12.2)

A stateless external service for self-hosted Zulip Server 12.2 that sends unread-message notifications through self-hosted ntfy, without modifying Zulip Server or Zulip clients.

## Behavior

Once per minute, the service queries the Zulip PostgreSQL database for `UserMessage` rows whose messages were sent in the closed minute bucket approximately 3–4 minutes ago and whose `read` flag is still unset. Each `(message_id, user_id)` row is sent to that user's deterministic ntfy topic.

Immediately before publishing each scan's notifications, the service performs a second, batched, read-only PostgreSQL query for the exact `(message_id, user_id)` candidates. If a message was marked read between the two queries, its push is suppressed. Read or missing rows are counted as `skipped_not_unread`; a failed recheck aborts the scan without publishing any unchecked notifications. This narrows the race window but cannot prevent reading a message just after the recheck, or delayed delivery by ntfy. Rechecking adds one SQL round trip per nonempty scan, not one per notification.

The service deliberately does **not** catch up after downtime and does **not** reconstruct missing `UserMessage` rows for `long_term_idle` users. It is intended to run as a single instance.

Covered by the same query:

- 1:1 direct messages;
- group direct messages;
- public and private channels;
- mentions and ordinary channel messages when a `UserMessage` exists.

No Zulip Server or client modifications are required. The poller is scoped to the organization (realm) of the configured bot, so another organization hosted by the same Zulip Server is not scanned.

## Why `UserMessage`

In Zulip Server 12.2, `zerver_usermessage` stores per-user state for a message. Bit 0 of `flags` is `read`, so the raw SQL unread predicate is:

```sql
(um.flags & 1) = 0
```

The implementation is pinned conceptually to Zulip Server 12.2; re-check the upstream model before supporting another major version.

References:

- https://github.com/zulip/zulip/blob/12.2/zerver/models/messages.py
- https://github.com/zulip/zulip/blob/12.2/docs/subsystems/sending-messages.md

## Stateless user topics

A topic is derived from a stable Zulip user ID and a server secret:

```text
HMAC-SHA256(TOPIC_SECRET, "zulip-user:<user_id>")
```

The numeric user ID is not exposed in the topic. The current token keeps 192 bits of HMAC output. `TOPIC_SECRET` must be backed up; changing it changes every user's topic.

## Notification priorities and global folder escalation

Notification priority is selected **first by message type**, then (for channel
messages) by the channel's global Zulip folder. The final priority is the
**maximum** of the type priority and the configured folder priority, so a folder
can only make an alert *more* important, never silence or downgrade a mention.

```dotenv
# Defaults — all are global for the organization
NTFY_DEFAULT_PRIORITY=2
NTFY_MENTION_PRIORITY=4
NTFY_WILDCARD_MENTION_PRIORITY=3
NTFY_DM_PRIORITY=4
NTFY_GROUP_DM_PRIORITY=3
NTFY_TEST_PRIORITY=3

# Optional priorities by shared Zulip folder name
NTFY_FOLDER_PRIORITIES='{"Дежурство":5,"Новости":2,"Работа":3}'
```

The priorities 1–5 mean minimal, low, normal, high, and maximum:

- Ordinary channel message: `NTFY_DEFAULT_PRIORITY` (2)
- Direct `@user` mention or group `@group` mention: `NTFY_MENTION_PRIORITY` (4)
- Channel-wide/topic-wide `@all` / `@everyone` mention:
  `NTFY_WILDCARD_MENTION_PRIORITY` (3)
- 1:1 direct message: `NTFY_DM_PRIORITY` (4)
- Group direct message: `NTFY_GROUP_DM_PRIORITY` (3)
- Enrollment test push: `NTFY_TEST_PRIORITY` (3)

Zulip 12.2 stores mention flags in `zerver_usermessage.flags` for each
recipient (bit 3 direct mention, bits 4/5 wildcard, bit 6 group mention).
If multiple mention types are present, the higher of the applicable
configured priorities wins. Classification uses those flags, not message text.

For channel messages, a configured folder priority is applied **after**
classification: `priority = max(type_priority, folder_priority)`.
For example, an ordinary message in «Дежурство» receives priority 5,
while an `@user` mention in «Новости» receives priority 4, not 2.
Direct messages have no channel folder; no folder rule applies.

Zulip stores channels' shared folders in `zerver_stream.folder_id` →
`zerver_channelfolder`. Folder configuration is **global for all users**;
names match case-insensitively. When a folder is renamed, update the JSON
mapping. Every configured priority must be an integer from 1 to 5;
invalid values abort startup. No state database or user preferences are added.

**Upgrade:** existing PostgreSQL read-only roles need `SELECT` on
`zerver_channelfolder` before deploying:

```sql
GRANT SELECT ON TABLE zulip.zerver_channelfolder TO ntfy4zulip;
```

Replace `zulip` with `ZULIP_DB_SCHEMA` and `ntfy4zulip` with
your actual PostgreSQL reader role. Startup permission validation checks
the additional table.


## Onboarding bot

Any 1:1 DM to the configured Generic bot causes the bot to:

1. derive the sender's personal topic;
2. publish a test notification to it immediately;
3. send setup instructions in Zulip;
4. send the public ntfy server URL as a separate message containing only the URL;
5. send the personal topic/token as a separate message containing only that token.

The instructions tell the user to add a subscription in the ntfy mobile app, first paste the secret topic/token from the third message into the Topic field, then enable "Use another server", and finally paste the server URL from the second message. Keeping the URL and token in separate plain messages makes both values easy to copy without editing surrounding text.

Publishing does not require a public ntfy FQDN. `NTFY_PUBLISH_URL` is the endpoint used by the service itself and may be an internal Docker URL such as `http://ntfy:80`. `NTFY_PUBLIC_URL` is optional and is only shown to users. If it is not configured yet, the bot still sends the test notification to the internal ntfy server, but it does not expose the internal publish URL or the secret topic to the user and instead explains that the mobile client cannot be configured yet.

Channel messages and group DMs to the bot are ignored. Repeating a new DM returns the same topic and sends another test push, making the bot a simple self-service diagnostic endpoint. Duplicate delivery of the same Zulip DM message ID is suppressed in memory for the lifetime of the process. The bot can remain a normal Generic bot; organization-admin privileges are not required in DB-backed mode.

## Install

Python 3.11+ is supported.

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install .
cp .env.example .env
cp zuliprc.example zuliprc
```

`ntfy4zulip` loads `.env` and the default `zuliprc` from the current working directory (the example systemd unit uses `/srv/ntfy4zulip` and `/etc/ntfy4zulip.env`), or you can set `ZULIPRC_PATH` explicitly. Keep the bot's normal `zuliprc` there. At startup the service calls `GET /users/me` once to obtain the bot `user_id`; the DB query uses that ID only to determine the bot's realm.

Create a dedicated PostgreSQL account with **SELECT-only** privileges. See `sql/readonly_role.example.sql`. Set `ZULIP_DB_SCHEMA` to the schema that actually contains the Zulip tables (for example, some Docker deployments use `zulip`; the default remains `public`). The application sets its transaction-local `search_path` itself, so no role-level search-path workaround is required. Startup fails fast if required SELECT/USAGE privileges are missing or if the role has table-write/CREATE privileges on the configured Zulip schema. `DB_TIMEOUT_SECONDS` (15 seconds by default) bounds both connection establishment and SQL statement execution so a stalled database cannot indefinitely block subsequent minute buckets.

Validate local configuration without connecting to any service:

```bash
ntfy4zulip --check-config
```

Run:

```bash
ntfy4zulip
```

`python3 run_db.py` remains as a compatibility entry point.

## ntfy endpoints

Recommended same-host Docker deployment:

```dotenv
NTFY_PUBLISH_URL=http://ntfy:80
# Set later when external clients can reach ntfy:
# NTFY_PUBLIC_URL=https://ntfy.example.com
```

Attach the `ntfy4zulip` container to the existing ntfy Docker network and use that network's stable service/DNS alias. Do not publish an additional ntfy host port merely for this bridge.

`NTFY_HOST` remains accepted for backward compatibility. When used and neither new variable is set, it acts as both the publish endpoint and the public URL. New deployments should use the split variables.

## ntfy ACL

The recommended stateless security model is:

```text
auth-default-access = deny-all
anonymous/everyone: zulip_* -> read-only
push_bridge_user:   zulip_* -> write-only
```

Thus a high-entropy topic is a capability secret: a phone needs only the topic to subscribe, anonymous users cannot publish forged notifications, and the bridge cannot read users' cached notifications.

Exact setup commands and security tradeoffs are in [docs/ntfy-acl.md](docs/ntfy-acl.md). If you change `NTFY_TOPIC_PREFIX`, change the ntfy ACL wildcard accordingly. Do **not** use the legacy pattern of one shared employee account with read access to all topics.

A short ntfy cache such as 15 minutes is suitable for this project: it lets the onboarding test push survive the few seconds before a user subscribes and tolerates brief phone disconnects without replaying hour-old notifications.

## Failure model

There is intentionally no Redis, local state database, watermark, persistent queue or catch-up.

- If the service is down during a minute bucket, those push notifications are missed.
- A failed PostgreSQL scan is logged; that bucket is lost and the next minute is still attempted.
- A failed ntfy publish is logged and not persistently retried.
- One malformed notification candidate does not block the rest of the bucket.
- On startup/restart, the poller waits for the next minute boundary rather than rescanning the current bucket.
- Running multiple copies will create duplicate pushes; deploy one instance.

These choices intentionally favor a simple timely-notification service over delayed recovery. The messages themselves remain in Zulip.

## Notification taps

Normal unread-message notifications include a JSON `click` URL built from the
configured HTTPS Zulip origin and the existing narrow-URL encoder. The link
identifies the channel/topic or DM participants and the specific message.
Custom Zulip can use this contract for in-app navigation; a standard ntfy
client may open the Zulip web UI in a browser.

If the origin or message addressing is invalid or incomplete, the notification
is still sent without `click`. Enrollment test and demo pushes remain without
`click`. Notification eligibility, priority, and unread rechecks are unchanged.

## Demo without Zulip

Start the included mock ntfy server:

```bash
python testing/mock_ntfy_server.py
```

Then, in another shell:

```bash
TOPIC_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx \
NTFY_PUBLISH_URL=http://127.0.0.1:8081 \
ntfy4zulip-demo --user-id 42
```

This exercises topic derivation, notification formatting and ntfy HTTP transport without Zulip or PostgreSQL.

## Tests

Unit tests:

```bash
python -m unittest discover -s tests -v
```

The GitHub Actions workflow additionally:

- executes the production SQL against a real PostgreSQL 16 service using synthetic Zulip-compatible tables;
- tests the closed 3–4 minute bucket and recipient filters;
- runs Ruff and `compileall`;
- builds wheel/sdist;
- verifies the installed CLI's offline config check.

The remaining real-environment validation is tracked in [docs/deployment-checklist.md](docs/deployment-checklist.md).

## Authorship

The implementation code in this repository was written by OpenAI ChatGPT under the direction of the human project owner. The human project owner was responsible for the product work: problem framing, requirements, priorities, deployment constraints, validation criteria, and final acceptance.

## Security and references

- [SECURITY.md](SECURITY.md)
- [ntfy ACL model](docs/ntfy-acl.md)
- [deployment validation checklist](docs/deployment-checklist.md)
- [architecture](docs/architecture.md)
- [references and prior art](docs/references.md)
