# Client Content Interviewer

An Agent Skill that turns existing client context, raw thoughts, and guided conversations into a verified content narrative and shoot-ready videos.

It is designed for creators, founders, consultants, and agencies whose problem is rarely “not enough ideas.” The real problem is deciding what the audience should understand next—and building that understanding over time without inventing stories or turning every post into a pitch.

## What it does

- Reuses context already available to the agent before asking questions.
- Learns foundational context once and stores it in a durable client profile.
- Separates confirmed facts from inferences, conflicts, and unknowns.
- Builds a factual client timeline backed by an evidence ledger.
- Builds a separate audience-facing publication narrative.
- Places raw ideas into the correct narrative chapter instead of publishing them randomly.
- Generates new concepts only when the narrative has a genuine gap.
- Produces natural talk tracks, scripts, proof requirements, visuals, and shoot direction.
- Separates connection, authority, proof, and conversion content.
- Helps clients sell explicitly without attaching a pitch to every useful idea.
- Coaches one rough take at a time while protecting the client’s natural voice.

## The two-timeline model

The skill maintains two different records:

1. **Factual timeline** — what actually happened, when it happened, where the information came from, and how confident the agent may be.
2. **Publication narrative** — the order in which the audience should discover those facts, tensions, decisions, processes, and results.

The publication order can differ from chronology for storytelling purposes. It may not change the underlying facts.

## Hallucination safeguards

Every potentially useful claim is classified by provenance:

- `CLIENT-SAID`
- `PROVIDED-FILE`
- `OBSERVED`
- `VERIFIED-EXTERNAL`
- `INFERRED`
- `UNKNOWN`

Only the first four may be stated as facts. Inferences require confirmation. Missing details become `[client detail needed]`, get removed, or remain postponed until evidence exists.

Before a script is finalized, the skill audits personal stories, quotations, emotions, motivations, customer examples, dates, numbers, results, sales claims, and time-sensitive facts.

This reduces hallucination risk; it cannot make any language model infallible. Human review remains important, especially for sensitive, legal, medical, financial, or reputation-critical content.

## Typical workflow

1. Recover existing context.
2. Show what is confirmed, inferred, missing, stale, or conflicting.
3. Ask for one correction pass instead of repeating a questionnaire.
4. Create or update the durable client profile.
5. Build or update the factual timeline.
6. Identify the current publication chapter and next audience belief.
7. Map existing ideas to the narrative.
8. Choose the next two to four content beats.
9. Turn those beats into shoot-ready talk tracks or scripts.
10. Update the timeline after reality changes.

## Files the skill maintains

- `client-content-profile.md` — durable goals, audience, offer, voice, authority, and boundaries.
- `client-story-timeline.md` — verified chronology and evidence ledger.
- `content-narrative-map.md` — chapters, audience belief shifts, and publishing sequence.
- `idea-vault.md` — raw ideas mapped to chapters, timing, and evidence status.
- `shoot-plan-YYYY-MM-DD.md` — the current recording plan.

Templates for the durable files are included in [`assets/`](assets/).

## Install in Claude

Claude custom skills require a ZIP whose root folder matches the skill name and contains `SKILL.md`.

Clone and package the repository:

```bash
git clone https://github.com/manishgit61332/interview-clients-for-content.git
zip -r interview-clients-for-content.zip interview-clients-for-content \
  -x 'interview-clients-for-content/.git/*'
```

Then:

1. Enable **Code execution and file creation** in Claude.
2. Open **Customize → Skills**.
3. Choose **Create skill → Upload a skill**.
4. Upload `interview-clients-for-content.zip` and enable it.
5. Create a Claude Project for the client’s content.
6. After the first session, add the generated durable files to Project Knowledge.

See [Anthropic’s guide to custom skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects).

## Install in Claude Code

From the project where the client context will live:

```bash
git clone https://github.com/manishgit61332/interview-clients-for-content.git \
  .claude/skills/interview-clients-for-content
```

Invoke it with:

```text
/interview-clients-for-content
```

## Install in OpenAI Codex

```bash
git clone https://github.com/manishgit61332/interview-clients-for-content.git \
  ~/.codex/skills/interview-clients-for-content
```

Invoke it with:

```text
$interview-clients-for-content
```

The repository follows the portable [`SKILL.md` Agent Skills specification](https://agentskills.io/specification), so other compatible agents can load it using their standard skills directory.

## First-session prompt

> Use the Client Content Interviewer. First use the context you already have about me. Separate confirmed facts from inferences, build a factual timeline, and show me what may be wrong or outdated. Then build the audience-facing narrative and help me shoot the next three beats. Do not invent missing details or generate random ideas.

## Recurring shoot-session prompt

> Use the Client Content Interviewer. I have 45 minutes and want to record three videos. Read my factual timeline and narrative map, ask what changed, and choose the next beats the audience needs. If I have raw ideas, map them to the narrative before using them.

## Client-facing introduction

A ready-to-send explanation and setup message is available at [`assets/client-start-here.md`](assets/client-start-here.md).

## Important boundary

The skill behaves like an empathetic editorial interviewer, not a mental-health therapist. It must not diagnose the client, pressure personal disclosure, or treat trauma as content material. Clients can mark anything as private, off the record, or unavailable for content.

## Repository structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── client-content-profile-template.md
│   ├── client-start-here.md
│   ├── client-story-timeline-template.md
│   └── content-narrative-map-template.md
└── references/
    ├── attention-and-distribution.md
    ├── evidence-and-narrative.md
    ├── human-voice.md
    ├── interview-method.md
    ├── selling-without-salesmanship.md
    └── shoot-coaching.md
```
