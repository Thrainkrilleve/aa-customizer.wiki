# Discord Role-Filtered Member Widget (How-To)

A guide for showing a live, **role-filtered, online-only** Discord member
list on your Alliance Auth login-page SPA (or anywhere else on your site),
using `aadiscordbot`. This is *not* possible with Discord's own widget
iframe or `widget.json` API — neither exposes role data at all — so this
builds a small custom pipeline instead:

```
aadiscordbot (cog)  →  writes filtered JSON  →  static file  →  page JS fetches + renders it
```

## Why not just use Discord's official widget?

Discord's embeddable widget (`https://discord.com/widget?id=...` iframe, or
its `https://discord.com/api/guilds/<id>/widget.json` API) will show you
*every* member currently online, with no way to filter by role — the JSON
response doesn't even include a `roles` field. If you want "only show
members with the Member/Officer role," you need real guild data, which
means using a bot with actual Discord API access instead of the public
widget.

## Prerequisites

- `allianceauth-discordbot` (`aadiscordbot`) already installed and running
  in your stack, connected to your guild.
- Ability to volume-mount/override a file into the bot's `cogs/` folder
  (Docker deployments: see below. Bare-metal: drop the file directly into
  `aadiscordbot/cogs/`).
- The Discord role ID(s) you want to filter by (Discord app → enable
  Developer Mode → right-click a role → Copy Role ID).

## Step 1 — Enable the Presence Intent (commonly missed)

Discord has **two separate privileged intents**, easy to conflate:

- **Server Members Intent** — lets the bot see the member list/roles at all.
- **Presence Intent** — a *separate* toggle required for `member.status`
  (online/idle/dnd/offline) to report anything other than `offline`.

Enable **both** at Discord Developer Portal → your application → **Bot** →
Privileged Gateway Intents.

That alone isn't enough, though: `aadiscordbot`'s own bot client
(`aadiscordbot/bot.py`) only requests `intents.members = True` — it never
requests `intents.presences = True`. Without that, every member reports as
offline regardless of portal settings, because the bot's gateway
connection never asked Discord to send presence updates.

**Fix** — override `bot.py` with one line added:

```python
intents = discord.Intents.default()
intents.members = True
intents.presences = True   # <- add this line
intents.message_content = app_settings.DISCORD_BOT_MESSAGE_INTENT
```

Get the exact upstream file first so you're not hand-transcribing a
critical file (adjust the URL/version if you're not on the `master`/latest
release):

```bash
curl -fsSL -o bot.py \
  https://raw.githubusercontent.com/pvyParts/allianceauth-discordbot/master/aadiscordbot/bot.py
sed -i '/intents.members = True/a\        intents.presences = True' bot.py
diff <(curl -fsSL https://raw.githubusercontent.com/pvyParts/allianceauth-discordbot/master/aadiscordbot/bot.py) bot.py
# should show only the one added line
```
Create a folder under your /conf/ section of your Auth install:

It should look like this 

```conf/auth-scripts/aadiscordbot_presence_fix/bot.py```

Docker Compose volume mount (adjust the Python version path to match your
image):
```yaml
- ./path/to/your/bot.py:/home/allianceauth/.local/lib/python3.12/site-packages/aadiscordbot/bot.py
```

Something like this in your docker-compose.yml
```
    - ./conf/auth-scripts/roster_widget/roster_widget.py:/home/allianceauth/.local/lib/python3.12/site-packages/aadiscordbot/cogs/roster_widget.py
```    

## Step 2 — The cog that writes the filtered roster

Create `roster_widget.py`:

```python
import json
import logging
import os

from discord.ext import commands, tasks

from django.conf import settings

logger = logging.getLogger(__name__)


class RosterWidget(commands.Cog):
    """Writes a role-filtered guild member roster to a static JSON file."""

    def __init__(self, bot):
        self.bot = bot

    def cog_unload(self):
        self.refresh_roster.cancel()

    @commands.Cog.listener()
    async def on_ready(self):
        if not self.refresh_roster.is_running():
            self.refresh_roster.start()

    @tasks.loop(seconds=getattr(settings, "ROSTER_WIDGET_REFRESH_SECONDS", 60))
    async def refresh_roster(self):
        guild_id = getattr(settings, "DISCORD_GUILD_ID", None)
        role_ids = {str(r) for r in getattr(settings, "ROSTER_WIDGET_ROLE_IDS", [])}
        output_path = getattr(
            settings, "ROSTER_WIDGET_OUTPUT_PATH", "/var/www/myauth/media/roster.json"
        )
        if not guild_id or not role_ids:
            logger.warning(
                "RosterWidget: DISCORD_GUILD_ID or ROSTER_WIDGET_ROLE_IDS not configured, skipping"
            )
            return

        guild = self.bot.get_guild(int(guild_id))
        if guild is None:
            logger.warning("RosterWidget: bot is not in guild %s", guild_id)
            return

        members = []
        online_count = 0
        for member in guild.members:
            if member.bot:
                continue
            member_role_ids = {str(r.id) for r in member.roles}
            if not member_role_ids & role_ids:
                continue
            status = str(member.status)
            if status == "offline":
                continue  # list is online-only
            online_count += 1
            members.append(
                {
                    "name": member.display_name,
                    "avatar": str(member.display_avatar.url),
                    "status": status,
                }
            )

        payload = {
            "online_count": online_count,
            "total_count": len(members),
            "members": members,
        }

        try:
            os.makedirs(os.path.dirname(output_path), exist_ok=True)
            tmp_path = output_path + ".tmp"
            with open(tmp_path, "w") as f:
                json.dump(payload, f)
            os.replace(tmp_path, output_path)  # atomic swap, avoids partial reads
        except OSError:
            logger.exception("RosterWidget: failed to write roster file to %s", output_path)


def setup(bot):
    bot.add_cog(RosterWidget(bot))
```

Volume-mount it into the bot's cogs folder (same pattern as the intents
fix above):
```yaml
- ./path/to/your/roster_widget.py:/home/allianceauth/.local/lib/python3.12/site-packages/aadiscordbot/cogs/roster_widget.py
```
Like this

```
- ./conf/auth-scripts/aadiscordbot_presence_fix/bot.py:/home/allianceauth/.local/lib/python3.12/site-packages/aadiscordbot/bot.py
```

Register it and configure settings in your settings (local.py) file:
```python
DISCORD_BOT_COGS = [
    # ...your existing cogs...
    "aadiscordbot.cogs.roster_widget",
]

ROSTER_WIDGET_ROLE_IDS = [123456789012345678, 123456789]  # your real role ID(s)
ROSTER_WIDGET_OUTPUT_PATH = "/var/www/myauth/media/roster.json"
ROSTER_WIDGET_REFRESH_SECONDS = 60
```

Write to your Django **media** root, not static root — `collectstatic`
wipes/regenerates the static root, which would delete this file on every
deploy. Make sure your web server actually serves that media path (nginx
example):
```nginx
location /media {
    alias /var/www/myauth/media;
    autoindex off;
}
```

## Step 3 — Frontend: fetch and render

In your login-page body HTML/JS (wherever your branded widget lives):

```html
<div id="my-discord-widget">
  <div id="my-discord-status">Loading...</div>
  <div id="my-discord-members"></div>
</div>

<script>
fetch('/media/roster.json')
  .then(function (r) { return r.json(); })
  .then(function (data) {
    document.getElementById('my-discord-status').textContent =
      data.online_count + ' Members Online';

    document.getElementById('my-discord-members').innerHTML =
      data.members.map(function (m) {
        return '<div class="member-row">' +
          '<img src="' + m.avatar + '" alt="" width="22" height="22" style="border-radius:50%">' +
          '<span>' + m.name + '</span>' +
          '</div>';
      }).join('');
  })
  .catch(function (e) { console.error('Roster fetch error', e); });
</script>
```

No CSP `connect-src` changes are needed for this fetch — it's same-origin
(`/media/roster.json`).

## CSP considerations (if you use django-csp)

If your site doesn't enforce a Content-Security-Policy at all, skip this
section — nothing here is required. If you do run `django-csp` (or plan
to add it), a few hard-won lessons:

- **`img-src` needs `cdn.discordapp.com`** (or a bare `https:` wildcard)
  for the avatar images in `roster.json`, otherwise they'll be silently
  blocked and just show as broken images.
- **An omitted directive is not "unrestricted."** django-csp ships its own
  built-in default of `default-src: 'self'` that applies even if you never
  set `CONTENT_SECURITY_POLICY` yourself, and every other unset directive
  (`script-src`, `style-src`, etc.) falls back to that default. If your
  site relies on inline `<style>`/`<script>`/`onclick=...` (most Alliance
  Auth templates and hand-built SPA login pages do) or loads assets from a
  CDN, you must explicitly allow-list every resource type you actually
  use — don't assume anything is permitted just because you didn't
  mention it.
- **`CONTENT_SECURITY_POLICY_REPORT_ONLY` does not disable that implicit
  default.** Setting only the report-only variant (to test safely before
  enforcing) still leaves the built-in enforced default-src active
  underneath it — confirmed by it silently blocking an iframe even though
  only a report-only policy had been configured. Setting
  `CONTENT_SECURITY_POLICY = None` explicitly does *not* fix this either;
  django-csp treats `None` the same as unset. The only reliable way to
  control an enforced directive (like `frame-src` for an embed) is to set
  `CONTENT_SECURITY_POLICY` itself, directly.
- **Check for a second CSP header from your reverse proxy.** If nginx (or
  similar) already has its own hardcoded
  `add_header Content-Security-Policy "...";` line, it will be sent
  *alongside* Django's header, and browsers enforce the **intersection**
  of every `Content-Security-Policy` header present in a response — the
  stricter one wins per directive. A working Django-side policy can look
  completely broken if an old, separate nginx-level policy is quietly
  fighting it. Pick one place to own this header, not both.
- **Test with the real content before enforcing.** Load every page/section
  that uses this widget (and anything else on the site) with devtools open
  while running report-only, fix whatever the console flags, and only
  then switch to the enforced setting.

## Restart requirements

- New/changed cog file, or the `bot.py` intents patch → restart the
  **aadiscordbot** container/process (new gateway connection).
- Settings-only changes (role IDs, refresh interval) → restart is only
  needed if the setting is read once at import/decoration time (e.g. the
  `@tasks.loop(seconds=...)` interval above) — role ID changes are read
  fresh on every loop tick, so those apply without a restart.

## Optional: show members grouped by role

The cog in Step 2 treats `ROSTER_WIDGET_ROLE_IDS` as "show anyone with *any*
of these roles" — one flat, combined list. If you want separate sections
per role instead (e.g. "Officers" shown above "Members"), change the
settings shape to an **ordered** list of `(role_id, label)` pairs and
assign each member to the *first* matching group only, so nobody shows up
twice if they hold more than one of the configured roles:

```python
# settings — order matters: first match wins for members with multiple roles
ROSTER_WIDGET_ROLE_GROUPS = [
    (111111111111111111, "Officers"),
    (222222222222222222, "Members"),
]
```

```python
@tasks.loop(seconds=getattr(settings, "ROSTER_WIDGET_REFRESH_SECONDS", 60))
async def refresh_roster(self):
    guild_id = getattr(settings, "DISCORD_GUILD_ID", None)
    role_groups = getattr(settings, "ROSTER_WIDGET_ROLE_GROUPS", [])
    output_path = getattr(
        settings, "ROSTER_WIDGET_OUTPUT_PATH", "/var/www/myauth/media/roster.json"
    )
    if not guild_id or not role_groups:
        logger.warning(
            "RosterWidget: DISCORD_GUILD_ID or ROSTER_WIDGET_ROLE_GROUPS not configured, skipping"
        )
        return

    guild = self.bot.get_guild(int(guild_id))
    if guild is None:
        logger.warning("RosterWidget: bot is not in guild %s", guild_id)
        return

    assigned = set()  # member IDs already placed in an earlier (higher-priority) group
    groups = []
    online_count = 0

    for role_id, label in role_groups:
        group_members = []
        for member in guild.members:
            if member.bot or member.id in assigned:
                continue
            if not any(r.id == role_id for r in member.roles):
                continue
            status = str(member.status)
            if status == "offline":
                continue  # list is online-only
            assigned.add(member.id)
            online_count += 1
            group_members.append(
                {
                    "name": member.display_name,
                    "avatar": str(member.display_avatar.url),
                    "status": status,
                }
            )
        groups.append({"label": label, "members": group_members})

    payload = {"online_count": online_count, "groups": groups}

    try:
        os.makedirs(os.path.dirname(output_path), exist_ok=True)
        tmp_path = output_path + ".tmp"
        with open(tmp_path, "w") as f:
            json.dump(payload, f)
        os.replace(tmp_path, output_path)
    except OSError:
        logger.exception("RosterWidget: failed to write roster file to %s", output_path)
```

Frontend — render one section per group instead of one flat list:

```html
<script>
fetch('/media/roster.json')
  .then(function (r) { return r.json(); })
  .then(function (data) {
    document.getElementById('my-discord-status').textContent =
      data.online_count + ' Members Online';

    var container = document.getElementById('my-discord-members');
    container.innerHTML = data.groups.map(function (group) {
      if (!group.members.length) return '';
      return '<div class="member-group">' +
        '<div class="member-group-label">' + group.label + '</div>' +
        group.members.map(function (m) {
          return '<div class="member-row">' +
            '<img src="' + m.avatar + '" alt="" width="22" height="22" style="border-radius:50%">' +
            '<span>' + m.name + '</span>' +
            '</div>';
        }).join('') +
        '</div>';
    }).join('');
  })
  .catch(function (e) { console.error('Roster fetch error', e); });
</script>
```

A role with zero currently-online matching members is skipped entirely
(empty groups are filtered out via the `if (!group.members.length)` check)
rather than showing an empty, awkward heading.


## Optional: detect stale data and hide the widget

If the bot loses its connection, gets rate-limited, or the container is
down, `roster.json` just stops updating — the file (and whatever counts
it last held) stays on disk untouched, and the widget will keep
confidently displaying old, wrong data forever with no indication
anything is wrong. Stamp every write with a timestamp, and have the
frontend refuse to trust data that's too old.

Cog — add a `generated_at` field on every write:

```python
from django.utils import timezone

# ...inside refresh_roster(), when building payload:
payload = {
    "generated_at": timezone.now().isoformat(),
    "online_count": online_count,
    "members": members,  # or "groups": groups, if using the grouped variant
}
```

Frontend — treat data older than a threshold (e.g. 3× the refresh
interval, to tolerate a couple of missed cycles) as stale and hide the
widget instead of showing it:

```html
<script>
var MAX_AGE_MS = 3 * 60 * 1000; // 3x a 60s refresh interval — match your ROSTER_WIDGET_REFRESH_SECONDS

fetch('/media/roster.json')
  .then(function (r) { return r.json(); })
  .then(function (data) {
    var generatedAt = Date.parse(data.generated_at);
    var isStale = !generatedAt || (Date.now() - generatedAt) > MAX_AGE_MS;

    var widget = document.getElementById('my-discord-widget');
    if (isStale) {
      widget.style.display = 'none';
      return;
    }

    document.getElementById('my-discord-status').textContent =
      data.online_count + ' Members Online';
    document.getElementById('my-discord-members').innerHTML =
      data.members.map(function (m) {
        return '<div class="member-row">' +
          '<img src="' + m.avatar + '" alt="" width="22" height="22" style="border-radius:50%">' +
          '<span>' + m.name + '</span>' +
          '</div>';
      }).join('');
  })
  .catch(function (e) {
    console.error('Roster fetch error', e);
    var widget = document.getElementById('my-discord-widget');
    if (widget) widget.style.display = 'none'; // fetch itself failed — hide rather than show nothing useful
  });
</script>
```

This fails silently from the visitor's perspective (the widget just isn't
there) rather than embarrassingly showing "0 Members Online" or a roster
from three days ago. Worth also alerting yourself separately (e.g. a
Celery/monitoring check on the file's mtime) since the frontend hiding it
is a user-facing safety net, not a notification that something's broken.

## Extending this

- Filter out specific member IDs (e.g. alts/bots not caught by
  `member.bot`) by adding an exclude-list setting.
- Group members by role instead of a flat list, if you use multiple role
  IDs and want separate sections.
- Add a `last_seen` field to `roster.json` if you want to detect stale
  data on the frontend and hide the widget instead of showing outdated
  counts.
