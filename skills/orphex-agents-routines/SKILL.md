---
name: orphex-agents-routines
description: >-
  Set up or run Orphex's own agents and routines — the recurring checks a workspace
  subscribes to, such as pacing against a goal, disapproved ads, fired alerts, changes made
  outside Orphex or a peak-sale watch, and the agents that work through a mission step by
  step. Use it when the person asks which routines or agents to set up, what a routine
  checks, or to run what is due now, and when a scheduled task starts a run or you are
  working as an Orphex agent or coordinating several. It names which guide to open: the
  runner, each routine's procedure, the run and coordinator protocols, the setup questions
  and the setup advisor. A one-off question about the numbers is orphex-analyst, and
  creating or changing an agent, a routine or a subscription goes through orphex-actions.
---

# Orphex agents and routines

## When this applies

A routine is a recurring check a workspace is subscribed to; an agent works through a mission,
alone or as one step of an orchestrator. This file is for setting them up and for running
them: a scheduled task that asks what is due, a run that has claimed a routine, a run made as
an agent, or a person asking which of them their workspace should have. It answers one
question: **which guide holds this part of the work.**

The `orphex-analyst` skill carries the method around every read a run makes — finding a
capability, naming the workspace, reading the vocabulary first, the window, the evidence
loop and the arithmetic — and none of it is repeated here. A one-off question about the
numbers belongs there too, even when a routine watches the same subject.

## Open the guide before the run

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

The routing map below lets you pick a guide without a round-trip. It is not the authority:
the guides are updated server-side without this package moving, so `skill_catalog` is what
exists and `skill_read` is what it says. **Always `skill_read` the live guide before
following it.** When a due row or an agent's mission names its own guide, open that one;
the row and the mission come before this map.

## A run keeps the write discipline

> Write: action_propose per write_protocol.

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

The rest of that discipline is `orphex-actions`, which also routes the procedures for writing
an agent or a routine. How far a scheduled run may act with nobody present is set by its
subscription, and the runner guide says how to read it.

## Routing map

<!-- generated: routing -->

Each line is one `guide` entry: its id, then a sample of the Turkish and English phrases that indicate it.

- `agent_carried_lines_v1` — ajanlar arası taşınan satırların biçimi; which guard holds this lever and until when
- `agent_coordinator_protocol_v1` — koordinatör ajan nasıl çalışır; which lever does no step own
- `agent_one_question_v1` — koordinatör ajana tek soru sormak; does a question start every step
- `agent_run_protocol_v1` — ajan koşusu nasıl başlar ve biter; budget agent or bid agent for this campaign
- `agent_setup_questions_v1` — ajan hangi kurulum sorularını soruyor; where is a setup answer saved
- `routine_budget_ceiling_check_v1` — bütçe sınırı rutini; google account budget running out check
- `routine_disapproved_ads_check_v1` — reddedilen reklam rutini; scheduled check for rejected ads
- `routine_experiment_result_watch_v1` — deney sonucu izleme rutini; watch my platform experiments
- `routine_external_change_check_v1` — platform dışı değişiklik rutini; daily change history check
- `routine_fired_alerts_triage_v1` — tetiklenen alarmlar rutini; which alerts fired since yesterday
- `routine_impact_analysis_review_v1` — etki analizi rutini; did my impact analysis find an effect
- `routine_pacing_goal_check_v1` — hedefe göre tempo rutini; roas target pacing routine
- `routine_peak_sale_campaign_readiness_v1` — black friday kampanya hazırlık rutini; peak sale campaign setup check
- `routine_peak_sale_live_watch_v1` — black friday canlı izleme rutini; cyber monday live campaign watch
- `routine_peak_sale_tracking_readiness_v1` — black friday ölçüm hazırlık rutini; peak sale measurement readiness check
- `routine_scorecard_off_track_check_v1` — scorecard hedef rutini; check my kpi targets every week
- `routine_weekly_sheet_report_v1` — haftalık tablo raporu rutini; weekly sheets export
- `routines_runner_v1` — rutinlerimi çalıştır; what routines are due now
- `setup_advisor_v1` — hangi rutinleri kurmalıyım; setup advisor for routines and agents

`skill_catalog` — not this list — is the authority on what exists here, and it returns each entry's summary and the capabilities its flow uses. Always `skill_read` the live entry before executing its flow.

<!-- /generated: routing -->

## What this file deliberately does not carry

- **No procedures.** Each routine's steps and each protocol live in `skill_read` and update
  server-side.
- **No write discipline of its own.** Proposing, deciding and confirming a change are
  `orphex-actions`.
- **No schedule and no list of what is due.** Both are read live from the connection.
- **No eligibility.** Which routines and agents a workspace may use is decided per
  connection, never here.
