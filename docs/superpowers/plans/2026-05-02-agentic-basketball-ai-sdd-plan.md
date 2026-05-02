# Agentic Basketball AI Tool Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an agentic basketball AI tool that helps Little Rock head coach Travis Ford and his staff optimize player performance while accelerating his transition into a new program.

**Architecture:** The product should act as a staff-facing AI performance command center. It combines player data, practice notes, film tags, roster context, and coaching priorities into agent workflows that produce actionable recommendations for development, lineups, scouting, and staff communication.

**Tech Stack:** Planning-stage SDD. Recommended implementation stack: Next.js dashboard, TypeScript, Python analytics services, PostgreSQL, vector search for notes and film metadata, LLM-powered agents, role-based auth, and integrations for stat/video/wearable data when available.

---

## 1. Context

Travis Ford was announced as Little Rock men's basketball head coach on March 26, 2026 and introduced on March 31, 2026. Public Little Rock Athletics materials describe him as an experienced program builder with nearly three decades of head coaching experience, seven NCAA Tournament appearances, and a transition vision centered on toughness, development, relationships, community engagement, and sustained excellence.

This matters because the tool should not be a generic analytics toy. It should help a new coach quickly learn the roster, align the staff, establish standards, identify development priorities, and create a shared operating rhythm before the season.

Sources:
- Little Rock Athletics hiring announcement: https://lrtrojans.com/news/2026/3/26/mens-basketball-trojans-name-veteran-travis-ford-to-lead-mens-basketball-program.aspx
- Little Rock Athletics introduction recap: https://lrtrojans.com/news/2026/3/31/mens-basketball-ford-era-begins-little-rock-introduces-proven-winner-to-lead-trojan-basketball.aspx
- Little Rock staff profile: https://lrtrojans.com/staff-directory/travis-ford/2382
- ESPN report on Ford's hiring background: https://www.espn.com/mens-college-basketball/story/_/id/48252073/sources-little-rock-finalizing-deal-coach-travis-ford

## 2. Product Thesis

The best version of this product is a transition accelerator for a new head coach.

Instead of only showing stats, the system should answer practical staff questions:

- Who needs immediate development attention?
- Which players are trending up or down?
- What does each player need from the staff this week?
- What lineup combinations fit Coach Ford's style?
- Where are toughness, discipline, conditioning, and execution breaking down?
- What should assistants focus on before the next practice, meeting, or game?

The AI should behave like an organized basketball operations analyst that never replaces the coach. Its job is to surface patterns, prepare staff decisions, and make the coaching staff faster.

## 3. Primary Users

**Head Coach**

Needs a fast, honest picture of roster strengths, weaknesses, culture signals, development priorities, and staff execution.

**Assistant Coaches**

Need player-specific assignments, drill recommendations, film clips, scouting notes, and weekly development plans.

**Director of Basketball Operations / Analyst**

Needs a single place to manage data, reports, staff tasks, and trend summaries.

**Strength and Performance Staff**

Need readiness, workload, fatigue, injury-risk signals, and conditioning recommendations.

## 4. Core Agent Workflows

### 4.1 Roster Transition Agent

Purpose: Help a new head coach learn the team quickly.

Inputs:
- Player bios
- Returning production
- Practice notes
- Previous season stats
- Staff observations
- Player meeting notes

Outputs:
- Player transition profiles
- Coach-facing roster brief
- Trust and readiness flags
- Suggested first 30-day staff priorities

Example prompt:

```text
Create a 30-day transition brief for Coach Ford. Identify which players need role clarity, which need confidence-building, which need accountability, and which can anchor the team's style immediately.
```

### 4.2 Player Performance Agent

Purpose: Turn player data into development plans.

Inputs:
- Box score stats
- Advanced stats
- Practice grading
- Film tags
- Strength and conditioning metrics
- Coach notes

Outputs:
- Weekly player development plan
- Skill priorities
- Practice drill suggestions
- Film review focus
- Risk alerts for fatigue, confidence, or role confusion

Example output:

```text
Player: Guard A
Current issue: Turnovers against pressure and late-clock shot quality.
This week's focus: Pressure decision-making, two-foot paint stops, weak-side reads.
Recommended drills: 4-on-4 disadvantage, trap release reads, late-clock advantage creation.
Film clips: possessions tagged turnover-pressure, late-clock, missed weak-side read.
Coach note: Keep feedback direct but confidence-forward. Player responds well to specific correction.
```

### 4.3 Lineup and Style Fit Agent

Purpose: Help the staff evaluate combinations that match the desired identity.

Inputs:
- Player archetypes
- Plus-minus by lineup
- Offensive and defensive efficiency
- Pace
- Rebounding
- turnover rate
- matchup data

Outputs:
- Recommended lineup experiments
- Style-fit explanation
- Rotation questions for staff discussion
- Practice scrimmage group suggestions

The tool should not simply say "play these five." It should explain tradeoffs: shooting, toughness, defense, rebounding, pace, ball security, and player development.

### 4.4 Practice Optimization Agent

Purpose: Connect player needs to daily practice design.

Inputs:
- Upcoming opponent
- Recent weaknesses
- Player workload
- Staff priorities
- Coach Ford identity goals

Outputs:
- Practice emphasis
- Drill blocks
- Player-specific reps
- Assistant coach assignments
- End-of-practice evaluation checklist

Example:

```text
Practice Goal: Improve defensive rebounding toughness and transition defense.
Block 1: Shell defense into live rebounding.
Block 2: 3-shot possession drill.
Block 3: Turnover-to-transition sprint recovery.
Evaluation: Track first-hit box outs, guard rebounding, and communication on cross-matches.
```

### 4.5 Staff Alignment Agent

Purpose: Help a new staff stay coordinated.

Inputs:
- Meeting notes
- Player assignments
- Practice outcomes
- Recruiting and roster notes
- Weekly objectives

Outputs:
- Staff meeting agenda
- Follow-up tasks
- Player ownership map
- Weekly risk report
- End-of-week progress summary

This workflow is especially important for a new head coach because early staff alignment creates trust and consistency.

## 5. MVP Scope

Build the first version around decisions the staff needs every week.

MVP features:
- Player profile pages
- Manual upload/import for stats and notes
- Coach/staff notes with tagging
- Weekly player development report
- Practice planning assistant
- Roster transition dashboard
- Staff task summary
- Exportable PDF or markdown reports

Defer:
- Fully automated video clipping
- Wearable integrations
- Predictive injury modeling
- Recruiting portal integrations
- Real-time bench recommendations

## 6. Data Model

Core entities:

```text
Player
- id
- name
- position
- year
- height
- weight
- roster_status
- role_projection

PlayerMetric
- player_id
- date
- source
- metric_name
- value
- context

CoachNote
- id
- player_id
- author_id
- date
- tags
- note_text
- visibility

PracticeSession
- id
- date
- focus
- drills
- attendance
- workload_notes

FilmTag
- id
- player_id
- game_or_practice_id
- timestamp
- tag
- description

AgentRecommendation
- id
- agent_type
- generated_at
- input_summary
- recommendation_text
- confidence_level
- reviewed_by
- accepted_status
```

## 7. User Experience

The first screen should be a coach dashboard, not a landing page.

Recommended dashboard sections:
- Today: practice focus, staff tasks, urgent player flags
- Roster Pulse: player trend cards
- Development Priorities: top five player needs this week
- Lineup Questions: combinations worth testing
- Staff Brief: meeting agenda and follow-ups

Tone should be direct, coach-friendly, and practical. Avoid academic analytics language unless the user asks for it.

## 8. Event Pitch Narrative

Use this framing at the event:

```text
Coach Ford is not just taking over a team. He is taking over a transition: new relationships, new standards, new player roles, and a new competitive identity.

Our tool gives him and his staff an AI-powered basketball operations assistant that turns scattered information into weekly action. It learns the roster, summarizes player development needs, recommends practice priorities, supports lineup conversations, and keeps the staff aligned.

The goal is not to replace coaching judgment. The goal is to give a new staff better signal, faster.
```

## 9. Success Metrics

Product success:
- Coach can understand the roster faster
- Staff meetings become more organized
- Player development plans become more specific
- Practice plans connect directly to observed weaknesses
- Recommendations are reviewed, accepted, or rejected by staff

Basketball success proxies:
- Improved player role clarity
- Reduced repeated mistakes in practice
- Better staff follow-through
- More consistent development documentation
- Improved lineup evaluation process

## 10. Risks and Guardrails

**Risk: AI overclaims certainty.**

Guardrail: Every recommendation must show its supporting evidence and confidence level.

**Risk: Coaches distrust black-box outputs.**

Guardrail: Show the "why" behind each recommendation using stats, notes, clips, and staff observations.

**Risk: Sensitive player data is mishandled.**

Guardrail: Use role-based access, audit logs, and strict privacy boundaries.

**Risk: Tool becomes extra work for staff.**

Guardrail: Start with manual uploads and simple note capture, then automate only where it reduces workload.

**Risk: Generic basketball advice.**

Guardrail: Tie recommendations to Little Rock's roster, Ford's transition goals, and weekly staff priorities.

## 11. Implementation Tasks

### Task 1: Discovery and Data Inventory

**Files:**
- Create: `docs/discovery/data-inventory.md`
- Create: `docs/discovery/staff-workflows.md`

- [ ] Interview or simulate interviews with head coach, assistant coach, operations, and performance staff.
- [ ] List available data sources: stats, film tags, notes, practice plans, player bios, injury/workload notes.
- [ ] Identify which data is available now and which data requires future integration.
- [ ] Document the top five weekly staff decisions the tool must support.
- [ ] Commit with message: `docs: add basketball ai discovery notes`

### Task 2: Product Requirements Document

**Files:**
- Create: `docs/product/prd.md`

- [ ] Write the product problem statement.
- [ ] Define user personas.
- [ ] Define MVP features and explicitly deferred features.
- [ ] Define acceptance criteria for each MVP feature.
- [ ] Commit with message: `docs: define basketball ai product requirements`

### Task 3: System Architecture

**Files:**
- Create: `docs/architecture/system-architecture.md`
- Create: `docs/architecture/agent-workflows.md`

- [ ] Define frontend, backend, database, agent, and integration boundaries.
- [ ] Map each agent workflow to inputs, outputs, and review states.
- [ ] Define how recommendations are stored and audited.
- [ ] Commit with message: `docs: outline agentic basketball ai architecture`

### Task 4: UX Wireframe Plan

**Files:**
- Create: `docs/ux/dashboard-wireframe.md`
- Create: `docs/ux/report-templates.md`

- [ ] Define dashboard sections for head coach and staff users.
- [ ] Define player profile layout.
- [ ] Define weekly report format.
- [ ] Define practice plan assistant flow.
- [ ] Commit with message: `docs: add basketball ai ux wireframe plan`

### Task 5: Prototype Build

**Files:**
- Create or modify after framework selection.

- [ ] Build static dashboard with sample players.
- [ ] Add sample player development report generation.
- [ ] Add sample practice plan generation.
- [ ] Add staff task summary.
- [ ] Run local verification.
- [ ] Commit with message: `feat: build basketball ai prototype dashboard`

### Task 6: Demo Script

**Files:**
- Create: `docs/demo/event-demo-script.md`

- [ ] Write a three-minute event demo narrative.
- [ ] Include the Ford transition framing.
- [ ] Include one sample player profile.
- [ ] Include one practice optimization example.
- [ ] Include one staff alignment example.
- [ ] Commit with message: `docs: add event demo script`

## 12. Recommended First Demo Dataset

Use a small fictional dataset unless real team data is explicitly approved.

Demo players:
- Returning lead guard
- Transfer wing
- Developing big
- Defensive specialist
- Freshman shooter

Demo scenarios:
- New coach first 30 days
- Week one practice priorities
- Player role clarity meeting
- Staff meeting agenda
- Lineup experiment recommendation

## 13. Open Questions

- What is the exact event format: pitch, hackathon, class presentation, meeting with athletics, or product demo?
- Will real Little Rock roster/player data be available?
- Is the intended deliverable a live prototype, slide deck, written proposal, or all three?
- Should the tone be technical, athletics-focused, business-focused, or investor-style?
- Are we optimizing for Coach Ford specifically, or building a reusable tool for college basketball programs generally?

## 14. Next Step

Before implementation, choose the first deliverable:

1. Event pitch deck
2. Clickable prototype
3. Written proposal
4. Full web app MVP

Recommended choice: clickable prototype plus a short event pitch deck. This gives the audience something concrete to see while keeping the scope realistic.
