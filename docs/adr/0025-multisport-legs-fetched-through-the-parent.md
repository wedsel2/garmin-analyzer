# 25. Fetch the legs of a multi-sport activity through the activity itself

- Status: Accepted
- Date: 2026-12-01

## Context

Pages, goals, the training charts and the coach count the legs of a
multi-sport activity instead of the whole: the whole is marked `is_parent` and
left out, so that a run and a strength block count as running and strength.
That assumed the legs arrive as activities of their own, but Garmin's activity
list leaves them out. Only the whole activity was stored, so a multi-sport
activity, such as one with a strength block, counted nowhere.

The response for one activity (`get_activity`) of a multi-sport activity names
its legs in `metadataDTO.childIds`, and the same request for a leg returns its
type and a summary (`summaryDTO`). That response is shaped differently from an
entry in the list.

## Decision

- After the activity list, the collector goes over every stored multi-sport
  activity of the user, reads the ids of its legs from the stored response for
  it, and fetches each leg that is not stored yet with `get_activity`.
- That response is stored as endpoint `multisport_leg` and normalised into
  `activities` by its own parser (`leg_rows`), with `is_parent` false.
- The other per-activity endpoints and the original file are fetched for a leg
  as for any activity, so a leg has its own page, zones, laps and exercise sets.
- Legs are fetched once, like other activity details.

## Alternatives considered

- **Count the whole activity**: no way to tell how much of it was strength and
  how much running; a strength goal would never count it.
- **Normalise the `activity` endpoint for every activity**: its fields are named
  differently from the list's and lack some (VO2 max), so it would overwrite
  good figures of ordinary activities.
- **Look only at multi-sport activities in the range of a sync**: legs of
  activities synced before this change would stay missing.

## Consequences

- Multi-sport activities count in goals, training and the coach, per sport.
- A leg costs the same requests as an activity; a sync makes one database
  query per stored multi-sport activity to see whether its legs are there.
- The field names of the leg summary were taken from Garmin's response without
  a scrubbed sample in the repository; tests use a made-up response. A scrubbed
  `activity` fixture should replace it when a sample is at hand.
