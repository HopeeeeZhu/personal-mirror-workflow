# Personal Mirror

[中文](README.md) · **English**

## In one sentence

Every day, it reviews your real AI conversations and helps you see what you did, what your thinking missed, and the one thing worth testing tomorrow.

## When it helps

- You spend all day working with AI but cannot explain what truly moved forward.
- You want reflection that reveals a thinking pattern, not a task diary.
- You have saved many books but only want the chapter that matters now.
- You want one takeaway and one next action, not another information backlog.

## What it is

Personal Mirror reads the AI conversations that actually happened that day and optionally combines them with a morning AI digest. It creates one interactive daily card around five questions:

1. Which morning input was worth keeping?
2. Did that input enter real work or life?
3. What structural blind spot appeared in today’s conversations?
4. Which chapter of one book can patch that blind spot?
5. What small action can test the new judgment tomorrow?

Every Sunday, it can turn the week’s cards into an interactive weekly review.

## What you get each day

| Section | Question | Boundary |
| --- | --- | --- |
| Morning input | What one signal matters today? | Keep one personally relevant thread, not the whole digest |
| Daytime translation | How did the input enter real work or life? | Requires evidence from today; otherwise leave it blank |
| Blind spot | What habit kept a type of truth out of view? | One structural pattern, not a missing fact |
| Reading patch | Which chapter directly addresses the blind spot? | One chapter, with verifiable title, link, and quote when available |
| Tomorrow’s test | How can reality test the judgment? | One small action with a pass or stop condition |

## Core principles

1. Use only material that was actually read.
2. Treat a blind spot as a thinking pattern, not a knowledge gap.
3. Fix one thing per day.
4. Connect reading to one observable action.
5. Do not force every day into a complete story.
6. End with a takeaway that lets the day finish.

## Before you start

You need:

- Codex Desktop with access to your own task history and automations.
- A local folder such as:

```text
PersonalMirror/
├── daily/       # Interactive daily cards
├── weekly/      # Monday-to-Sunday reviews
├── source/      # Structured JSON and data limitations
└── README.md    # Your generation and visual rules
```

Optional sources:

- A daily AI digest for the morning-input section.
- WeRead or another verifiable book source for chapter titles, links, and quotes.

The workflow does not require Google Calendar. Codex automations handle the schedule.

## Easiest setup

Tell Codex:

```text
Set up a Personal Mirror workflow for me.

Root folder: {{PERSONAL_MIRROR_ROOT}}
Optional AI digest folder: {{DAILY_DIGEST_PATH}}
Time zone: Asia/Shanghai
Run every day at 17:30.

First create the daily, weekly, and source folders and generate one sample daily
card for my review. Do not create the recurring automation until I confirm the
sample.

For every run:
- Read only the conversations and sources you can actually access.
- Create five sections: morning input, daytime translation, blind spot, reading
  patch, and tomorrow's test.
- Choose one evidence-backed blind spot, one relevant book chapter, and one
  small test with a clear success or stop condition.
- Save source/YYYY-MM-DD.json and daily/YYYY-MM-DD.html without overwriting
  other dates.
- State any missing coverage instead of inventing content.
- On Sundays, build a weekly card from the available Monday-to-Sunday files.
```

## First calibration

Review one manually generated card before scheduling it:

1. Are all facts present in the source conversations?
2. Is the blind spot a real thinking pattern?
3. Can the recommended chapter change tomorrow’s action?
4. Is tomorrow’s test small enough to complete and easy to judge?

Missing evidence should remain visible. A blank section is better than a polished invention.
