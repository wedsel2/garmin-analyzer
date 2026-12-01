# Architecture

Target design. What exists today is the pipeline, the database schema, the
collector, the scheduled worker, and the foundation of the web interface:
setting up the first account, signing in, inviting and managing users, linking
Garmin, the base layout and styling, the dashboards, goals and the coach. See the [roadmap](roadmap.md) for
the order of work and the [decision records](adr/README.md) for the reasoning.

## Goal

A self-hosted web app where a small group (the owner and friends) can each link
a Garmin account, have all available metrics collected automatically, and explore
them in a clean web interface that also installs as an app on Android, set
goals, and have Claude write training advice from both. Others should be able
to self-host their own instance with little effort.

## Components

```text
                     Internet
                        │
              Cloudflare (Access, tunnel)          optional, per instance
                        │
        ┌───────────────┼──────────────── Docker host (compose) ──┐
        │               ▼                                          │
        │   web  ── garmin-analyzer serve ──┐                      │
        │           FastAPI: pages + JSON API│                     │
        │                                    ├──►  PostgreSQL      │
        │   worker ─ garmin-analyzer collect ┘                     │
        │           scheduled sync per linked user                 │
        └───────────────│──────────────────────────────────────────┘
                        ▼
                 Garmin Connect (unofficial API)

        web ──► Claude API (Anthropic)      only for a user who turned the coach on
```

| Component | Responsibility |
|---|---|
| **web** | Login, user and invite management, Garmin link flow, dashboards, goals, the coach, JSON API |
| **worker** | Backfill on link, then incremental sync per user; rate-limited and resumable |
| **PostgreSQL** | Users, encrypted Garmin tokens, raw payloads, normalised metrics, goals, coach reports |

`web` and `worker` are the same image started with different commands, so there
is one artifact to build, scan and release.

## Web interface

Server-rendered pages (Jinja templates) with HTMX for partial updates, Tailwind
CSS with a component kit for styling, and ECharts for charts. Chart data comes
from the same JSON API a future native client would use. A web app manifest and
service worker make the site installable on Android. No Node toolchain: front-end
libraries are vendored static files and the stylesheet is compiled with the
standalone Tailwind binary during the image build. See [ADR 7](adr/0007-web-app-fastapi-server-rendered.md).

The build stage fetches the Tailwind binary and the DaisyUI plugin from their
GitHub releases at a pinned version and checksum, and compiles `styles/app.css`
against the templates. It fetches ECharts and HTMX the same way. None of these
files is in the repository ([ADR 19](adr/0019-chart-library-fetched-in-the-image-build.md)).
The pages follow the light or dark setting of the device.

### Installing as an app

`static/manifest.webmanifest` names the site and its icons, so Android offers to
install it. The PNG icons are drawn from the shape of `icon.svg` by
`scripts/make_icons.py` and committed. The service worker is served as `/sw.js`,
as it only covers paths below its own, and is registered by `static/install.js`.

The service worker stores three things: the page at `/offline`, which is the
same for everyone, the stylesheet and the icon. It shows that page when a page
cannot be loaded. It never stores a page with data or an answer of the API, so
no health data stays on the device and nothing is left to clear at sign-out.
Everything else goes to the network as before. The script ends with a
fingerprint of the offline page, so a release that changes that page makes the
browser install the worker again and store the new one.

### Dashboards

A page renders its numbers on the server and marks where a chart goes with
`data-chart` and the API address to read. `static/charts.js` draws every such
element with ECharts and asks each address once. The API lives under `/api/v1`,
uses the session cookie, and returns daily metrics as columns: a list of dates
and a list of values per metric, `null` where a day has none. The metrics are
listed in `metrics.py`. See [ADR 18](adr/0018-series-api-for-charts.md).

The **overview** shows per main metric the latest value, Garmin's word for it,
how it compares with the average of the 4 weeks before, and a trend line of
those weeks; below that the most recent activities.

**Recovery** (resting heart rate, HRV against Garmin's balanced range, stress,
body battery) and **Sleep** (stages, score, bed and wake times) show a period
the user picks: 7 days, 4 weeks, 3 months, 1 year or everything. Up to 3 months
a chart has a point per day and a 7-day average; longer periods show an average
per week. Both averages are computed on the server (`/api/v1/daily?rolling=`,
`/api/v1/weekly`). Bed and wake times come as moments (`/api/v1/nights`) and
are drawn in the time zone of the device, which the server does not know.
Picking a period fetches the page again through HTMX and replaces only the
dashboard; without scripts the same links load the whole page.

The **day view** shows one day: what Garmin summed up for it, and heart rate,
stress, body battery, steps, respiration and HRV through the day, one chart
under the other on the same hours, with their pointers moving together. Sleep
and activities are shaded. `/api/v1/intraday` gives the samples between two
moments in buckets (5 minutes; 15 for steps, which Garmin gives per quarter),
averaged or, for steps, added up in the database, together with the sleeps and
activities in that time. The browser asks for the hours between two midnights
in its own time zone, as the server does not know the zone of the user. The
intraday metrics are listed in `intraday.py`.

Text from the API is put into a tooltip as text, never as markup: the name of
an activity is whatever the user typed in Garmin Connect.

**Training** shows, over the period picked: acute and chronic load with the
range in which acute load is optimal (0.8 to 1.5 times chronic, as Garmin
defines the ratio), Garmin's 4-week load per intensity, training readiness,
VO2 max, and hours of activities per week by sport. Next to the charts it
shows as text what needs no chart: the latest predicted race times with their
change in the period, and the factors of the latest readiness. A calendar of
the last year colours each day by its minutes of activities.
`/api/v1/activity-weeks` and `/api/v1/activity-days` give activity time;
`training.py` holds what this page reads beyond daily metrics. An activity
counts on the day it began in UTC, and the legs of a multi-sport activity
count instead of the whole.

**Activities** is a list, newest first, that can be narrowed to one sport and
is paged, and a page per activity: its figures, the route, heart rate, speed,
elevation, power and cadence against the time since the start, time in heart
rate and power zones, and the laps. The series and the route are read from the
stored details response when the page asks for them
(`/api/v1/activities/{id}/samples`, see ADR 12), averaged down to at most 600
values and 1000 positions. The route is drawn as a line on an empty
background, on one scale in both directions: there is no map under it, as its
tiles would come from a third party. A chart of something that was not
recorded is left out. An activity of someone else does not exist for a user.

### Goals

A user keeps two kinds of goal on the **Goals** page, each added, changed and
removed through a form. A **weekly goal** is a number of hours, kilometres or
activities to reach every week, for one sport or all: the page shows this week
so far and in how many of the 8 weeks before it the target was reached. An
**event** is a day to train for, with a sport and a note in the user's own
words, which the AI analysis will read. An event of running, walking, cycling,
hiking or swimming can have a distance and a target time; one of strength or
of another sport is described by its note alone. The page shows how long it is
until then and the pace the target asks for, and for a run of a distance that
Garmin predicts, its predicted time against the target. Under an event that has been, the page
names the activity of that day. The overview shows the weekly goals and the
next three events when there are any.

A sport of a goal is one of a short list and covers the kinds Garmin tells
apart: a trail run counts as running. Progress is not stored but worked out
from the activities when a page asks, with weeks from Monday to Sunday in UTC
as on the training page. The goal of someone else does not exist for a user.
See [ADR 20](adr/0020-goals-as-two-tables-progress-computed.md) and `goals.py`.

### Coach

On the **Coach** page a user asks for a report: how recovery and training look,
how each goal stands, and what to do on each of the coming seven days. Claude
writes it from the figures of that user. This is the only place where data
leaves the instance, so it is off until the user turns it on, on a page that
lists what is sent: daily metrics of 28 days, weekly averages of the 12 weeks
before, Garmin's latest status and estimates, the activities of 28 days as
summary figures, and the goals with the names and notes of events. A name, an
email address, the names of activities, places and positions are never sent.
`coach.py` puts this together as text, and `claude.py` is the only module that
talks to Anthropic.

A report is paid for by the key of the instance (`ANTHROPIC_API_KEY`), limited
per user per day, or by a key the user stored, which is kept encrypted like the
Garmin tokens. Without either, or instead, a user takes the same text with
the coaching instructions to a chat with Claude themselves: the page offers
it to copy or save, and the instance sends nothing. Asking stores the report as
underway and answers at once; the web service writes it after the request and
the page asks again until it is there, as writing can take longer than a tunnel
keeps a request open. The answer has a fixed shape and is shown as text. See
[ADR 21](adr/0021-coach-reports-by-claude-opt-in.md).

## Users and access

- Built-in accounts: password hashes (argon2) and server-side sessions. The
  cookie holds a random token and the database only its hash.
- The first account created becomes the administrator: on a fresh instance the
  web interface asks for it. Others join by invite link.
- Forms posted from another site are refused, failed sign-ins are limited per
  email address and per client address, and pages may not be framed or cached.
- The administrator invites someone by email address. That creates the account
  without a password and a link, shown once, with which its holder sets the
  password. The same kind of link resets a lost password. A link works once
  and for 7 days.
- A user changes their own name, email address and password on the Account
  page. Another email address or password asks for the current password.
- The administrator can remove a user, which removes everything stored for
  them, but sees only accounts: never another user's health data.
- `user-password` on the command line sets a password, for an account made with
  `user-add` or when the administrator has lost theirs.
- Every row of user data carries a `user_id`; all queries are scoped to the
  session user.
- An instance exposed to the internet should sit behind an extra layer such as
  Cloudflare Access, but the app does not depend on it.

See [ADR 8](adr/0008-built-in-accounts-and-invites.md),
[ADR 15](adr/0015-sessions-forms-and-sign-in-limits.md) and
[ADR 16](adr/0016-invites-and-resets-as-password-links.md).

## Garmin link

1. The app shows a Garmin sign-in link. The user opens it in their own browser
   and signs in there, including MFA. The app never sees the password.
2. The user pastes the resulting address, which contains a single-use ticket,
   back into the app.
3. The app exchanges the ticket for tokens and stores them encrypted with a key
   supplied to the container (`TOKEN_ENCRYPTION_KEY`), so a database dump alone
   does not expose them.
4. The worker refreshes tokens as needed. If Garmin rejects them, the link is
   marked as needing re-linking and the user is told in the UI.

Scripted sign-in is never used: Garmin blocks it and bans the IP address.

In the browser this is the Link Garmin page, reached from the Garmin status on
the Account page. The overview points to it only when there is no link or the
link needs signing in again. The
lock that allows one sync per user is taken only for the ticket exchange, not
while the user signs in; when a sync of that user is running, linking is
refused before the ticket is spent. A user gets 5 attempts in 15 minutes, as
every attempt is a request to Garmin's sign-in site from the server's address.
`link` on the command line does the same from a terminal.

A link stays bound to the Garmin account it was first synced with. Tokens of
another account are refused before anything is fetched, so two people's data
cannot end up under one user. The encryption key can be replaced by listing
the new key before the old one until every link has been synced once.

See [ADR 9](adr/0009-garmin-client-and-token-storage.md),
[ADR 13](adr/0013-link-bound-to-one-garmin-account.md),
[ADR 14](adr/0014-token-key-rotation.md) and the
[spike findings](garmin-spike.md).

## Collection

`collect` syncs one user in this order, pausing between requests:

1. account-wide data (profile, devices, zones, records, thresholds);
2. today and yesterday, always fetched again because Garmin keeps adding to them;
3. activities in the requested period: the list, then for each new activity its
   details, laps, zones, weather and the original file;
4. older days in the period, newest first, skipping what is already stored.

Once a week per user, and on the first sync after linking, the sync is a
**catch-up**: the last 14 days are fetched again even though they are stored. A
watch that was away from its phone uploads days late, after those days were
stored as empty; the catch-up picks them up without anyone having to act. A gap
longer than 14 days needs `collect --since` by hand.

An empty answer is stored, so it is not asked for again; a failed request is
not, so the next sync retries it. A sync that is interrupted or rate-limited
keeps what it fetched and the next one continues from there. If Garmin rejects
the tokens, the link is marked as needing a new sign-in and nothing retries.
Only a 401 answer counts as a rejection: when Garmin is unreachable or busy the
link stays active and the next sync tries again.

Refreshed tokens are stored with every commit of a sync, not only at its end,
so a sync that is killed does not lose them. A PostgreSQL advisory lock allows
one sync per user at a time; a second one is skipped. A failure for one user
does not stop the sync of the others.

The `worker` service does this without anyone asking. Once a minute it looks
for users with an active link whose last completed sync is more than an hour
ago (`SYNC_INTERVAL_MINUTES`) and syncs them in turn, whoever was never synced
first. A user whose sync failed is tried again an interval later. `collect`
stays for syncing by hand and for history: `collect --since` fetches what lies
before the catch-up. See [ADR 17](adr/0017-worker-as-a-polling-loop.md).

A user who does not want to wait chooses a period, up to four weeks, and
presses "Collect now" on the account page. That only stores the request on
their link; the worker then fetches every day of the period again, and syncs
them on its next round instead of after the interval, but not within five
minutes of their last sync or attempt, and clears the request when it starts.
See [ADR 22](adr/0022-sync-on-request-through-the-worker.md).

## Data

Two layers, see [ADR 10](adr/0010-raw-payloads-plus-normalised-tables.md):

- **Raw**: every Garmin response as JSONB, keyed by user, endpoint and date.
- **Normalised**: typed tables per metric family, derived from the raw layer by
  the parsers in `normalise.py`. So far: daily summaries, sleep sessions, HRV
  summaries, and intraday samples for heart rate, stress, body battery,
  respiration, HRV and steps, plus training readiness, training status, VO2
  max, race predictions, fitness age and power thresholds, and activities
  with their laps and time in zones.
- **Original files**: the recording of each activity as downloaded from Garmin,
  in `raw_files`.

Activities are stored in full but only summarised in typed tables. A table of
per-second samples (heart rate, pace, power, position) is deliberately left for
later: the single-activity chart reads the stored details response, and the
table can be filled from the original files when analysis across activities
needs it. See [ADR 12](adr/0012-activities-stored-in-full.md).

Garmin's activity list leaves out the legs of a multi-sport activity, such as
its run or its strength block. The collector reads their ids from the stored
response for the whole activity and fetches each leg like an activity of its
own; its summary row comes from the response for that one activity (endpoint
`multisport_leg`). Every sync looks at all stored multi-sport activities, so
the legs of earlier ones are filled in too. See
[ADR 25](adr/0025-multisport-legs-fetched-through-the-parent.md).

Still raw-only, because the sample account had no data to build against: pulse
ox, endurance score, hill score, and lactate threshold heart rate and speed.
  Garmin marks unmeasured points with negative numbers; parsers drop them.

Goals are not derived from Garmin: `goal_events` and `weekly_goals` hold what
the user entered. `coach_settings` holds whether a user turned the coach on and
their own API key, encrypted; `coach_reports` holds what Claude wrote.

Schema changes are Alembic migrations, applied on start-up of the `web` service.
The worker starts once `web` is healthy and refuses to run on an older schema.

## Deployment

Reference deployment, see [ADR 11](adr/0011-compose-deployment-behind-cloudflare-tunnel.md):

- Docker Compose on a Linux host (the owner runs it in an Ubuntu VM on Proxmox).
- Configuration through a `.env` file: database password, token encryption key,
  where the web interface listens, and optionally an Anthropic API key for the
  coach.
- Published through an existing Cloudflare tunnel as its own hostname, with
  Cloudflare Access in front. The tunnel runs in the Cloudflared add-on of Home
  Assistant, on another machine, and reaches the web service over the network. Home Assistant can link to it but not show it in
  a panel, as pages may not be framed ([ADR 15](adr/0015-sessions-forms-and-sign-in-limits.md)).
- The steps are in the [self-hosting guide](self-hosting.md).

Behind a proxy the web service needs the scheme, host and client address that
the visitor used. The server takes them from the forwarded headers of a proxy
whose address is in `FORWARDED_ALLOW_IPS`; the host header is passed on as it
is. From these follow the `Secure` mark on the session cookie, the address in
links to set a password, and the address that failed sign-ins are counted for.
When a request has forwarded headers from a proxy that is not in that list, the
web service names the address of that proxy in its log, once per address.
