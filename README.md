# Signal-to-Action

> One Agent. Many Skills.

A Workday agent that turns a meeting transcript into structured, typed action
items and records them in Workday after a single confirmation. Built by Kainos
at the Workday DevCon 2026 Hackathon (Table 42).

**Listen** (read a transcript) → **Interpret** (extract typed actions) →
**Action** (record them in Workday) → **Play** (a leaderboard for adoption).

## What it does

Paste a manager/employee meeting transcript into the agent. It:

1. **Ingests** the transcript (pasted text, or an uploaded `.txt`).
2. **Drafts** action items, classifying each by type and assigning an owner and a score.
3. **Records** the meeting and its actions in Workday after you explicitly confirm.

Nothing is written without a confirm-before-write step: the agent shows every
drafted action (summary, type, owner, score) and waits for an explicit "yes".

## Action types

Each action item has an `actionType`. The agent extracts and classifies all of
them; what gets written natively to a worker's Workday profile differs by type:

| Type | Recorded as an Action | Native Workday write |
|------|:---:|------|
| **Recognition** | yes | Native anytime-feedback entry on the worker's profile |
| **Meeting** | yes | Calendar invite via the Google Calendar connector |
| **Goal** | yes | Confirmed verbally (native Performance-goal write is built but not wired) |
| **Time Off** | yes | Confirmed verbally |
| **Task / Open Position** | yes | none |
| **Skill** | extracted only | coming soon |

A built-but-unwired native goal-write orchestration (`createWorkerGoal`) ships in
the repo: it opens a worker goal event, adds the goal, and submits the event via
the Performance Enablement API. It was de-risked during the hackathon but held
back from the live demo pending a Manage Goals domain grant.

## Structure

```
app/
  appManifest.json                          app id / referenceId / org
  agents/
    transcript-to-actions.agent             system prompt + skill list
    ingest-transcript.agentskill            pull / upload a transcript
    draft-actions.agentskill                LLM extracts typed actions (no tool call)
    create-actions.agentskill               confirm-before-write; records to Workday
  orchestration/
    ScheduleMeetingFromTranscript.orchestration   Google Calendar connector (Meeting)
    createWorkerGoal.orchestration                native Performance goal write (built, unwired)
  appconnectors/app.connectors              connector bindings
  presentation/                             UI cards
```

One Custom Agent (App Builder) exposing three skills, mirroring the structure of
the Workday `peerRecognition` sample.

## Deploy

Requires [`wdcli`](https://developer.workday.com) and a Workday tenant with
App Builder and the Agent Registry enabled.

```bash
wdcli auth login          # developer-site creds (browser)
wdcli tenant login <tenant>
cd app
wdcli app upload
wdcli app deploy
```

Then activate the agent in the Agent Registry (ASOR). The agent writes via an
ISU / Application System User; the write target domains must be granted to it.

## Notes

- **Fake data only.** The demo uses sample workers (e.g. Logan McNeil,
  Employee ID `21001`). Do not point this at real employee data.
- The app `referenceId` is `transcripttogoals_gywlqg` (immutable from an earlier
  name); the display name is "Transcript to Actions".

## Team

Kainos — Silviu Nedea, Sarah Quinn, Peter James Lappin, Shivam Shinde.
