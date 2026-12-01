---
name: ubiquity-discovery-jobs
description: Use to run/scale/cancel Ubiquity discovery jobs.
---

# Ubiquity: running, scaling, and cancelling discovery jobs

## IMPORTANT: two different "save" paths -- only ONE of them launches a job
Ubiquity has (at least) two distinct ways to persist pipeline state, and
they are NOT interchangeable:

1. **Any chat action completing** ("Add <place>", "Change Location",
   "Adjust Topics", etc. in the Discover chat -- see
   `ubiquity-pipeline-creation`) and **Agent Settings "Save Settings"**
   -- both are pure state saves. CONFIRMED on the wire: as soon as Ubi's
   chat response finishes (e.g. `"Added: Austria"`), the pipeline's
   `search_filters`/`saved_search` are already persisted via
   `PUT .../saved-searches/<id>` + `PUT/PATCH .../pipelines/<id>` --
   independent of whatever button you click next on that turn. Likewise
   Agent Settings' `PATCH .../pipelines/<id>` only touches
   `metadata.agent_config`/`discovery_config`. Neither of these calls
   `POST /api/orchestrator/api/v1/jobs/create`. Safe to call/trigger
   repeatedly without adding to job load.
2. **Clicking "Yes, Discover Sources"** on a chat confirmation turn, or
   any coverage-level button ("Discover a few sources" / "Review" /
   "Increase Coverage" -> Low/Medium/High/X-High) -- THIS is the step
   that actually calls `POST /api/orchestrator/api/v1/jobs/create` and
   launches a brand new discovery/curation job. If a chat turn offers
   "Yes, Discover Sources" vs. "Continue Refining", only the former
   should trigger a new job -- "Continue Refining" lets you keep editing
   (the state is already saved from the completed chat action) without
   paying for another discovery run.

**Never click/script "Yes, Discover Sources" repeatedly without the user
explicitly asking for a new discovery run, and prompt the user before
launching a NEW discovery job if one was already run recently on the same
pipeline** -- even though the UI technically allows re-launching
(coverage buttons re-enable once the prior job reaches a terminal state),
doing so repeatedly is exactly how a backlog of hundreds of stale/zombie
`running` jobs accumulates on the account (CONFIRMED: one cleanup pass in
this skill's development found **436 jobs stuck in `running` status**
accumulated server-side, and this is suspected to be a contributing cause
of the `asyncpg.exceptions.TooManyConnectionsError: sorry, too many
clients already` failure seen on at least one real job -- a saturated
backend connection pool from too many concurrent discovery workflows).
When batch-adding locations/topics via chat (see
`ubiquity-pipeline-creation`), prefer **"Continue Refining"** between
adds and only click **"Yes, Discover Sources"** once, at the end, when
you actually want discovery to run against the final filter set -- not
once per add. If you (the agent) are about to call `jobs/create` (or
click/script the equivalent UI button) and you're not 100% sure the user
asked for THIS SPECIFIC new job right now, stop and ask first via
`clarify` (or however your runtime asks the user; if you cannot ask, do
not proceed).

**Before launching, always check for an existing job first**: query
`GET /api/locations/api/v1/jobs/count/status/running` and
`.../status/pending` for the account, and/or check whether this specific
pipeline already shows `Discovery Status: running` -- if either is
nonzero/true, ask the user whether they want to wait for it, cancel it,
or launch anyway, rather than silently stacking another job on top.

This skill also covers re-running discovery on an existing pipeline,
scaling it up ("Increase Coverage"), and cancelling a running job via the
Jobs Management page (https://ubiquity.filterlabs.ai/jobs). See
`ubiquity-pipeline-creation` for the very first discovery job created when
a pipeline is built. Requires a valid Bearer token -- see `ubiquity-auth`.

## Launching a (re-)discovery job -- CONFIRMED on the wire
The Discover tab's three buttons -- **"Discover a few sources"**,
**"Review"**, and **"Increase Coverage"** -- are three identical toggles
for the SAME inline panel, not three different actions: clicking any one
opens/closes a "Select a coverage level:" panel with four buttons -- `Low`,
`Medium`, `High`, `X-High` -- plus the note "Agent Settings will override
these values. Configure in Agent Settings modal."

**Constraint, confirmed live:** the four coverage-level buttons are
`disabled` while the pipeline already has a job in `"running"`/`"pending"`
status (`Discovery Status: running` shown at the top of the Discover tab)
-- a pipeline can only have ONE discovery job in flight at a time. Check
`GET /api/locations/api/v1/jobs/<job_id>` -> `status`, or just whether the
coverage-level buttons are disabled, before attempting to launch another
(or cancel the existing one first -- see below).

Clicking an enabled level button fires, in order:
1. `PUT /api/locations/api/v1/feeds/<feed_id>` `{"name": "<feed name>"}`
2. `PUT /api/locations/v1/pipelines/<pipeline_id>` `{"name": "<pipeline name>"}`
3. `PUT /api/locations/api/v1/saved-searches/<saved_search_id>` (full search_query/search_filters re-save)
4. `PATCH /api/locations/v1/pipelines/<pipeline_id>` -- re-applies `metadata.agent_config` plus a `discovery_config` with coverage-level-specific `max_queries`/`max_sources`/`min_sources` (`Low` observed as `max_queries: 15, max_sources: 100, min_sources: 25`)
5. `POST /api/orchestrator/api/v1/jobs/create` -- the actual job:
```json
{
  "location_uuid": "<uuid>",
  "job_type": "discovery",
  "parameters": {
    "search_query": "<pipeline's saved search query>",
    "parsed_entities": [ /* same entities array as the saved search */ ],
    "feed_id": <int>,
    "pipeline_id": "<uuid>",
    "vote_context": {
      "liked_entities": [{"name": "...", "type": "..."}],
      "disliked_entities": [{"name": "...", "type": "..."}]
    }
  },
  "max_queries": 15, "max_sources": 100, "min_sources": 25
}
```
Response `201`-ish (observed `200`): a job object with `status: "pending"`,
`progress: 0`, and a new `id` -- this is the job to poll/cancel.

**`vote_context` is the entity-review feedback loop made concrete**: every
entity you've liked/disliked (see `ubiquity-entity-review`) on this
pipeline gets fed back into the NEXT discovery job's prompt, by
name+type, as explicit positive/negative examples -- this is how voting
actually influences future discovery, not just display sorting.

Steps 1-4 are mostly no-op re-saves of unchanged data (the UI always
re-PUTs name/search fields even if nothing changed) -- if scripting this
directly, you can likely skip straight to step 5's job-create call once you
have the pipeline's current `feed_id`/`saved_search_id`/entities/vote
context, but mirror the full sequence if you want to match the real client
exactly.

**CONFIRMED: calling step 5 directly (skipping 1-4) works and returns a
real `pending` job.** Pull the field values straight from one pipeline
object out of `GET /api/locations/v1/pipelines` (see `ubiquity-auth`) --
no UI, no steps 1-4 needed:
- `location_uuid` <- pipeline's `search_filters.location_uuid`
- `parsed_entities` <- pipeline's `search_filters.entities` (same array, unmodified)
- `feed_id`, `pipeline_id` <- the pipeline's own `feed_id`/`id`
- `search_query` <- the pipeline's `search_query`
- `max_queries`/`max_sources`/`min_sources` <- the coverage level the user chose (Low shown above; ask which level if not specified)
For a pipeline with `entity_count: 0` (nothing voted on yet), pass
`vote_context: {"liked_entities": [], "disliked_entities": []}` -- empty
arrays are accepted, no need to fetch entity votes first when there are
none. Always still do the pre-launch running/pending check and confirm
the coverage level with the user (per the rules above) before firing this
call -- skipping steps 1-4 only skips redundant re-saves, not the
confirm-before-launch gate.

## Cancelling a job -- CONFIRMED, current endpoint uses `workflow_run_id`
**The cancel API changed (confirmed live, replaces the old
`PUT .../jobs/<job_id>/status` flow below).** A job object -- once the
orchestrator has actually started it -- now carries a `workflow_run_id`
field (a separate UUID from the job's own `id`). Cancelling requires
TWO calls, in order:

1. `GET /api/locations/api/v1/jobs/<job_id>` -> read `workflow_run_id`
   off the response. **Not present on older/historical jobs** (jobs
   created before this field existed have no `workflow_run_id` key at
   all), and confirmed absent from the `POST .../jobs/create` response
   itself while `status: "pending"`. In the one test run so far it was
   present by the time the job reached `status: "running"` -- reasoned
   but not independently re-verified across multiple jobs that it's
   tied specifically to the `running` transition rather than just a
   short delay; poll a few seconds after creation and don't assume it's
   set on the very first read. Don't confuse this with `pipeline_id`,
   which also newly appears alongside it on the same object.
2. `POST /api/orchestrator/workflows/<workflow_run_id>/cancel` (no
   request body). `200 OK`:
   ```json
   {"status": "success", "message": "Workflow <workflow_run_id> cancelled"}
   ```
   A follow-up `GET /api/locations/api/v1/jobs/<job_id>` shows
   `status: "cancelled"`, `progress` frozen at whatever it was when
   cancelled (does not reset to 0) -- same terminal-state behavior as
   the old endpoint.

The Jobs Management page's cancel button (`https://ubiquity.filterlabs.ai/jobs`,
the X icon with `text-warning` styling in the Actions column, behind a
native `confirm()` dialog -- override `window.confirm = () => true` if
driving headlessly) is presumed to now call this same two-step flow
client-side rather than the old `PUT .../status` call; not independently
re-confirmed via the UI click path after the backend change, only via
direct API calls.

**Old endpoint, superseded:** `PUT /api/locations/api/v1/jobs/<job_id>/status`
with `{"status": "cancelled"}` was the previous mechanism (still
documented here for history/rollback awareness) -- do not rely on it
going forward; not re-tested after the change, so don't assume it still
works.

## Tracking job progress
Poll `GET /api/locations/api/v1/jobs/<job_id>` for `status`/`progress`, or
`GET /api/orchestrator/jobs/<job_id>/async-status` for processed/pending/
failed counts. `job_type` seen so far: `"discovery"` (job-create request)
and `"curation"` (same job, as returned/displayed -- the orchestrator
apparently relabels/wraps a `discovery` request as a `curation` job
internally; don't be surprised if the type you sent differs from the type
you see back).

The Jobs Management page (`/jobs`) is the easiest way to see a pipeline's
full job history without guessing query params -- it fetches
`GET /api/locations/api/v1/jobs?limit=50&offset=0` (no `pipeline_id` filter
confirmed; the page likely filters client-side via its Location dropdown)
and shows Status/Type/Location/Progress/Created/Updated/Results columns
for every job on the account.

**Checking what a job has found so far, WHILE it's still `running`**: the
numeric stats in `result_data` (below) only exist once a job reaches a
terminal status. For a progress check mid-run, fetch the feed's entities
instead (`GET /api/locations/api/v1/feeds/<feed_id>/entities`, see
`ubiquity-entity-review`) and compare each entity's `created_at` to the
job's own `created_at` -- entities created at/after the job started are
the ones it has produced so far. Don't try to filter by
`metadata.discovery_job_id` on the entity -- that field is always the
literal string `"redacted"`, never a real id.

## Decoding `result_data` on a completed job -- CONFIRMED
A `completed` job's `result_data` field is base64-encoded JSON (decode
with `base64.b64decode(...).decode()`), NOT present/meaningful while
`status` is still `pending`/`running`. Real example (a US-anchored
discovery job, default Low coverage):
```json
{
  "stats": {
    "pipeline_type": "parallel_children",
    "children_spawned": 20, "children_completed": 20, "children_failed": 0,
    "child_errors": [],
    "sources_discovered": 452, "sources_evaluated": 416,
    "sources_valid": 135, "sources_stored": 106
  },
  "async_pending": 11,
  "async_completed": {"completed_by": "cronjob_safety_net", "failed_count": 6, "processed_count": 84}
}
```
This confirms discovery jobs are managed internally and may fan out into
parallel CHILD jobs (`pipeline_type: "parallel_children"`, 20 in this one
observed case) in order to conduct discovery work in parallel, rather than
always running as a single monolithic search -- `children_spawned`/
`children_completed`/`children_failed` track that fan-out when it happens.
`sources_discovered` ->
`sources_evaluated` -> `sources_valid` -> `sources_stored` is the real
funnel (here: 452 raw candidates found, 416 actually evaluated, 135 passed
quality checks, 106 landed as new entities on the feed -- the discrepancy
between `sources_valid` (135) and `sources_stored` (106) is normal, likely
dedup against sources the feed already had). `async_completed.completed_by:
"cronjob_safety_net"` reveals there's a background cron job that mops up
straggler async work (here it finished 84 of the pending async items and
6 failed) -- i.e. some of the "evaluation" work for a discovery job
continues asynchronously even after the job's own `status` flips to
`completed`/`progress: 100`; `async_pending` (11 here) is work still
queued even post-completion. Don't assume `sources_stored` is final the
moment `status` becomes `completed` -- a few more entities can still land
via the async safety net afterward. Use this breakdown when explaining a
job's outcome to a user instead of just reporting `status: completed`.

## Non-terminal status values and progress jumps -- CONFIRMED
`status` is not limited to `pending`/`running` before it reaches a
terminal state -- `"processing"` was observed as a distinct intermediate
value late in a job's life. `progress` is also not linear: one job sat at
`progress: 10` for roughly 50 minutes (status `running`, `updated_at`
advancing the whole time -- healthy, not stalled) then jumped straight to
`progress: 95` with `status: "processing"` on the very next poll, before
reaching a terminal state shortly after. Don't infer a stall (or extrapolate
a finish time) from a long flat stretch at a low `progress` value, and
treat any status string other than the known terminal set as "still
running, keep polling," not as an error.

## Terminal statuses -- IMPORTANT, more than just completed/failed/cancelled
A job's `status` can also land on **`partial_failure`** as a genuine
TERMINAL state -- confirmed live: a job reached `progress: 100`,
`completed_at` set, `updated_at` stopped advancing, with `status:
"partial_failure"` (not `"completed"`). If you're scripting a poll loop
that only treats `completed`/`failed`/`cancelled` as terminal (e.g. to
free a concurrency-throttle slot and launch the next queued job), add
`partial_failure` to that terminal-state set too -- otherwise the poller
will treat it as eternally "still running" and never launch anything
queued behind it, silently losing a concurrency slot for the rest of the
run. No `error_message` was present on this job despite the non-success
status, so don't rely on `error_message` being non-null as the signal
that something didn't fully succeed -- check `status` itself.

## Expectations on duration -- IMPORTANT, jobs can stall, and duration varies a lot even when healthy
Across 36 discovery jobs run in one session (18 pipelines, run twice),
individual job runtime ranged from under 20 minutes to well over an hour
-- with NO errors and steady `progress`/`updated_at` advancement
throughout (i.e. not stalled, just genuinely slower). Don't treat the
"15-20+ minutes" figure below as a ceiling for a healthy job -- 15 minutes
to 1+ hour is normal variance for a job that is NOT stalled; only treat a
job as suspect if `updated_at` stops advancing for tens of minutes (the
genuine stall case described next), not just because it's taking longer
than ~20 minutes.
Discovery/curation jobs are slow agentic pipelines (observed 15-20+
minutes for a broad location+topic). **However, a job can also fully
stall**: one test job sat at `status: "running"`, `progress: 10` for over
an hour with `updated_at` never advancing -- entities kept appearing in the
Discovered Sources list during this time (so SOME backend work was
happening), but the job's own progress counter never moved and never
completed. If a job's `updated_at` hasn't changed in a long time (tens of
minutes) despite polling, don't assume it will eventually finish, and
don't silently wait forever either. Report the stall to the user with the
evidence (job id, `status`, `progress`, and how long `updated_at` has been
unchanged), offer to cancel it (see above), and ask before launching any
replacement job. Never cancel and relaunch automatically: a replacement is
a new discovery job, and repeated relaunches are how the 436 stuck jobs
described above piled up.

Always poll asynchronously (every 30-60s) rather than blocking, and tell
the user up front to expect a long wait (and the possibility of a stall)
rather than silently hanging.

**Scripting the poll loop with the `terminal` background tool**: run the
polling script (a `while true; do curl ...; sleep 30; done` loop that
exits on a terminal status) as the command passed DIRECTLY to
`terminal(background=true, notify=true, heartbeat=...)`. Do NOT wrap it
in `nohup ... &` inside that command -- `&` detaches the real process
from the shell the tool is tracking, so the tracked session exits
immediately (the `&` returns right away) and you stop getting
heartbeats/the completion notification entirely, even though the detached
process is still running untracked in the background. If you catch
yourself doing this, kill the detached PID and relaunch the bare script
as the background command itself.

**Don't echo a heartbeat with no status change back to the user as a new
chat message -- not even a one-line "still running, no change" note.**
This is a hard rule, confirmed violated in practice: even after reading
this exact paragraph, one session still sent a distinct chat reply to
every single heartbeat (22+ consecutive messages, all saying some
variant of "still 10%, no change") because it treated the generic
tool-runtime instruction to "give a one-line status and end the turn"
after a background notification as requiring a USER-VISIBLE reply every
time. It does not -- ending the turn after a quiet heartbeat can mean
emitting NO chat message at all; a long discovery job can sit at the
same `progress` value for 20+ minutes straight (confirmed) while
`updated_at` keeps advancing (healthy, not stalled -- see above), and
relaying every heartbeat verbatim floods the chat with pure noise the
user never asked to see turn-by-turn. Only send a user-visible message
when one of these is true: (a) `status` or `progress` actually changed
since the last update you sent, (b) the job reached a terminal state,
or (c) you're flagging a genuine stall (see above). On every other
heartbeat, silently note the observation and end the turn with no reply
at all.

**Concrete mechanism, since the rule above has been read and violated
in the same session before**: before composing any reply to a heartbeat
notification, explicitly compare `(status, progress)` from THIS
heartbeat to the `(status, progress)` pair from the last heartbeat you
actually sent a chat message about (not just the last heartbeat
received). If they are equal, the correct action is to produce no
assistant-visible text at all for that turn -- not a short one, not
"no change," not an emoji. A string of 10+ heartbeats landing with an
identical `(status, progress)` pair is the expected shape of a healthy
long-running job, not a cue to narrate each one; the user already knows
you're watching because they asked you to.
