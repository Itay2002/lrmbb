# Live Game Advantage AI Implementation Plan - revison2

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a low-complexity agentic basketball AI tool that gives Coach Travis Ford and his staff rapid in-game suggestions for substitutions, matchups, and play selection using live stats, opponent scouting, and a running leaderboard of what is working.

**Architecture:** The product should act as a live game decision cockpit, not a generic analytics dashboard. It uses cached team/player/opponent data, a manually controllable live stat feed, preloaded scouting reports, and possession-level play tags to produce fast, clear, coach-safe recommendations during games or practice simulations.

**Tech Stack:** Planning-stage SDD. Recommended implementation stack: Next.js dashboard, TypeScript, Python analytics services, PostgreSQL or SQLite for the POC, local JSON seed data for cached recent games, LLM-powered scouting/report agents, deterministic rules for live game recommendations, and optional ESPN/stat-provider ingestion only as a background sync path.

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

The more original version of this product is not another postgame analytics dashboard. It is a live game advantage system that helps a staff make faster, clearer decisions while the game is moving.

During a game, the staff does not have time for complex AI explanations. The tool should answer urgent questions in seconds:

- Which substitution gives us the best advantage right now?
- Which opponent matchup should we attack?
- Which of our preloaded plays has worked best tonight?
- Which play has stopped working and should be avoided?
- Which lineup is creating the best possession quality?
- Which player is being underused relative to his strengths?
- What is the simplest next action the staff can trust?

The AI should behave like a calm bench analyst. It should not chatter, over-explain, or pretend it knows more than the staff. It should surface a short recommendation, the evidence behind it, and one clear reason.

The core creative hook:

```text
Live Game Advantage: a bench-side AI that tracks what is actually working possession by possession, ranks your most successful plays and matchups in real time, and turns scouting into quick in-game decisions.
```

## 3. Primary Users

**Head Coach**

Needs rapid, assertive, low-noise recommendations that support instinct without creating confusion.

**Assistant Coaches**

Need live matchup notes, play effectiveness, player-specific reminders, and scouting cues they can communicate immediately.

**Director of Basketball Operations / Analyst**

Needs a controlled way to load opponent scouting, cached stats, recent games, pregame assumptions, and manually verified game events.

**Strength and Performance Staff**

Need simple workload and fatigue context that can influence substitution recommendations without slowing the bench.

## 4. Core Agent Workflows

### 4.1 Live Game Decision Agent

Purpose: Produce rapid in-game recommendations based on live stats, lineups, player strengths, opponent scouting, and possession outcomes.

Inputs:
- Score, clock, half, timeout context
- Current Little Rock lineup
- Current opponent lineup when available
- Player fouls and fatigue estimate
- Live box score
- Possession tags
- Play call history
- Scouting report
- Coach-adjusted team tendencies

Outputs:
- One primary recommendation
- One backup option
- Evidence line
- Confidence level
- "Act now" or "watch one more possession" urgency

Example prompt:

```text
Game state: 8:42 left, down 5, opponent is scoring through high ball screen. Our current lineup has two guards in foul trouble. Recommend the next substitution, matchup adjustment, or play emphasis in 12 words or fewer, then give one reason.
```

Example output:

```text
Recommendation: Sub in Guard B and attack their backup 4 in drag screen.
Reason: Their backup 4 has allowed three paint touches in five possessions.
Confidence: Medium
Urgency: Act now
```

### 4.2 Play Leaderboard Agent

Purpose: Track which preloaded plays are working or failing during a game.

Inputs:
- Playbook entries loaded before the game
- Manual play call entry before or after each possession
- Possession result
- Shot quality
- Turnover result
- Foul drawn
- Matchup attacked
- Lineup on floor

Outputs:
- Best plays tonight
- Worst plays tonight
- Best plays by lineup
- Best plays by opponent coverage
- Plays to revisit in next timeout
- Plays to avoid unless conditions change

Important design rule: the tool cannot magically know the play unless the staff enters it or the system receives a reliable tag. For the POC, a bench analyst enters the play from a small list before the possession or immediately after the possession.

Example leaderboard:

```text
Best Live Plays
1. Horns Twist: 1.42 points per possession, 2 fouls drawn
2. Spain PnR: 1.18 points per possession, best with Guard A + Big C
3. Empty Corner Get: 1.05 points per possession, clean looks but no fouls

Avoid Right Now
1. Floppy Weak: 0.32 points per possession, two turnovers
2. Post Duck-In: 0.50 points per possession, opponent is digging hard from corner
```

### 4.3 Scouting-to-Game Agent

Purpose: Convert opponent scouting into simple in-game cues.

Inputs:
- Opponent name
- Cached opponent recent games
- Opponent roster and player tendencies
- Manual scouting notes
- Known coverages
- Weak defenders
- Foul-prone players
- Rebounding weaknesses
- Transition tendencies

Outputs:
- Pregame scouting report
- Attack list
- Avoid list
- Live matchup alerts
- Timeout talking points
- Opponent adjustment warnings

POC constraint: if an opponent API is unavailable, the system should still work using a stored scouting file. ESPN or another provider can refresh data before the game, but the live tool should not depend on a fragile external feed.

Example scouting output:

```text
Opponent Attack List
- Attack backup 4 in space; slow lateral recovery.
- Force left-hand drives from starting 2.
- Crash weak side when their stretch 5 contests above the break.
- Use early drag screens after misses; transition defense is slow to match.
```

### 4.4 Substitution and Matchup Agent

Purpose: Recommend substitutions and matchup targets with minimal bench complexity.

Inputs:
- Current lineup
- Player specialties
- Fouls
- Fatigue estimate
- Game flow
- Opponent lineup
- Matchup success
- Coach-defined priorities

Outputs:
- Recommended substitution
- Player to attack
- Player to protect
- Matchup change
- Reason in one sentence

Substitution recommendations should be constrained by staff-defined rules:
- Do not recommend a player with four fouls unless marked available.
- Do not recommend a player above the fatigue threshold unless emergency mode is on.
- Prefer player strengths over abstract model output.
- Prefer clear roles: shooter, rim pressure, defensive stopper, rebounder, ball security, switchability.

Example:

```text
Substitution: Bring in Wing D for Guard A.
Why: Need switchable size; Guard A has 3 fouls and opponent is hunting him.
Next action: Run Spain PnR with Wing D spacing weak corner.
```

### 4.5 Practice Simulation Agent

Purpose: Test the live decision tool in practice before trusting it in games.

Inputs:
- Mock game state
- Practice scrimmage lineups
- Manual play calls
- Scrimmage possession outcomes
- Coach-adjusted parameters

Outputs:
- Simulated live recommendations
- Play leaderboard
- Substitution suggestions
- Staff feedback log
- Recommendation accuracy review

This is the safest POC path. The staff can run a controlled mock game, enter plays manually, and test whether the tool makes fast, useful recommendations without risking a real game.

### 4.6 Roster Transition Agent

Purpose: Help a new head coach learn the team quickly, but now focused on live-game usability.

Inputs:
- Player bios
- Returning production
- Practice notes
- Previous season stats
- Staff observations
- Player meeting notes
- Player specialty tags

Outputs:
- Player transition profiles
- Coach-facing roster brief
- Trust and readiness flags
- Suggested first 30-day staff priorities
- Live-game role tags

Example prompt:

```text
Create a live-game role brief for Coach Ford. For each player, identify his fastest usable strength, substitution risk, best matchup type, and one thing the bench should remember under pressure.
```

### 4.7 Lineup and Style Fit Agent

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
- Live lineup advantage score

The tool should not simply say "play these five." It should explain tradeoffs: shooting, toughness, defense, rebounding, pace, ball security, and player development.

### 4.8 Practice Optimization Agent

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

### 4.9 Staff Alignment Agent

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

Build the first version around decisions the staff needs during a live game or practice simulation.

MVP features:
- Mock game mode with controllable clock, score, lineups, fouls, and possession outcomes
- Manual play call entry from a preloaded playbook
- Live play leaderboard for best and worst plays
- Recommended substitutions based on player roles, fouls, fatigue, and matchup context
- Favorable matchup alerts
- Opponent scouting report loaded before the game
- Cached recent-game data so the POC works without live ESPN dependency
- Coach-adjustable parameters for team tendencies and player strengths
- One-screen bench cockpit with large, low-noise recommendation cards

Defer:
- Fully automated video clipping
- Wearable integrations
- Predictive injury modeling
- Recruiting portal integrations
- Fully automated opponent live feed
- Fully automated play recognition from video
- Real recruiting/drafting workflows
- Complex multi-page analytics views during live game mode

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

Game
- id
- opponent_id
- date
- source
- is_mock
- status

GameState
- game_id
- clock
- period
- little_rock_score
- opponent_score
- possession_team
- current_lineup_ids
- opponent_lineup_ids
- timeout_context

Play
- id
- name
- category
- primary_action
- preferred_personnel
- notes

Possession
- id
- game_id
- period
- clock
- lineup_ids
- opponent_lineup_ids
- play_id
- matchup_target
- result
- points
- shot_quality
- turnover
- foul_drawn

ScoutingReport
- id
- opponent_id
- generated_at
- source_games
- attack_list
- avoid_list
- personnel_notes
- coverage_notes

PlayerRoleParameter
- player_id
- role_tags
- strengths
- weaknesses
- fatigue_limit
- foul_risk_rule
- coach_priority_weight
```

## 7. User Experience

The first screen should be a live bench cockpit, not a landing page or traditional dashboard.

Recommended dashboard sections:
- Next Best Action: one recommendation, one reason, one urgency label
- Play Leaderboard: top three working plays, bottom three failing plays
- Matchup Edge: player or matchup to attack
- Substitution Cue: suggested sub and reason
- Live Context: score, clock, fouls, lineup, timeout state
- Scouting Reminder: one opponent-specific cue relevant to the current lineup

Critical UX rule: in-game decisions must be rapid, quick, assertive, and clear. If the tool creates confusion, it is failing. During live mode, no recommendation should require scrolling, deep reading, or interpreting dense charts.

Tone should be direct, coach-friendly, and practical. Avoid academic analytics language unless the user asks for it.

## 8. POC Architecture: Mock First, Cached Second, Live API Third

The POC should not depend on ESPN or any external API during the demo. External data is useful, but live dependency is fragile. The system should be designed in three layers:

### Layer 1: Mock Game Engine

This is the core demo.

The user controls:
- Score
- Clock
- Period
- Current lineup
- Opponent lineup
- Fouls
- Play call
- Possession result
- Matchup target

The system responds:
- Updates play leaderboard
- Updates lineup effectiveness
- Updates matchup advantage
- Updates substitution recommendation
- Updates next best action

This proves the product idea even with no outside data.

### Layer 2: Cached Recent Games

Before the event or practice, the system loads stored data:
- Recent Little Rock games
- Recent opponent games
- Player box scores
- Team tendencies
- Opponent personnel notes
- Manual scouting notes

This can come from static JSON, CSV, or database seed data. If ESPN works, it can refresh the cache. If ESPN breaks, the demo still works.

### Layer 3: Optional Live Feed

Live stat APIs should be treated as a bonus enhancement, not the foundation. If a live feed exists, it can update score, fouls, substitutions, and box score stats. Manual correction must always override the feed.

POC rule:

```text
No external API call should be required after the mock game starts.
```

## 9. Recommendation Logic

The live recommendation system should use deterministic scoring first and AI explanation second.

This is important because live games require trust. The staff should not wonder whether a model hallucinated a substitution. The rules should be inspectable.

Example scoring inputs:
- Play points per possession tonight
- Play turnover rate tonight
- Play foul-drawn rate tonight
- Current lineup net result
- Player foul risk
- Player fatigue estimate
- Opponent weak defender on floor
- Scouting report attack priority
- Coach-defined player strength tags
- Clock and score context

Example recommendation scoring:

```text
recommendation_score =
  play_success_weight
  + matchup_edge_weight
  + player_strength_fit
  + scouting_alignment
  - foul_risk
  - fatigue_risk
  - turnover_risk
```

The AI layer should convert the result into bench language:

```text
Run Horns Twist with Guard A and Big C. It is your best play tonight and attacks their slowest big.
```

Do not ask the AI to invent strategy from scratch during live play. Ask it to explain and compress the recommendation produced by the rules engine.

## 10. Event Pitch Narrative

Use this framing at the event:

```text
Coach Ford is not just taking over a team. He is taking over a transition: new relationships, new standards, new player roles, and a new competitive identity.

Our tool gives him and his staff a live game advantage system. It takes the scouting report, the roster's strengths, and what is happening possession by possession, then turns that into quick bench-side recommendations: who to sub, who to attack, which plays are working, and which options to stop using.

The goal is not to replace coaching judgment. The goal is to give a new staff better signal, faster, at the exact moment decisions have to be made.
```

Shorter pitch:

```text
Most basketball analytics tools tell you what happened after the game. This one helps the staff decide what to do during the game.
```

## 11. Success Metrics

Product success:
- Staff can get a recommendation in under five seconds
- Play leaderboard updates after each possession
- Mock game can run without any external API dependency
- Coaches can tune player strengths and team tendencies before the game
- Recommendations are short enough to be used during a timeout or live bench exchange
- Staff can accept, reject, or ignore a suggestion for review later

Basketball success proxies:
- Improved player role clarity
- Reduced repeated mistakes in practice
- Better staff follow-through
- More consistent development documentation
- Improved lineup evaluation process
- Faster recognition of favorable matchups
- Fewer wasted possessions on plays that are not working
- Better use of player strengths in specific game states

## 12. Risks and Guardrails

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

**Risk: ESPN or another external stat feed breaks or lags.**

Guardrail: The POC must run from cached JSON or database seed data. External feeds are only refresh sources, not runtime dependencies.

**Risk: Live mode becomes too complex.**

Guardrail: Limit the bench cockpit to one primary recommendation, one backup, and a short evidence line. Move deeper analytics to postgame review.

**Risk: The tool recommends impossible actions.**

Guardrail: Staff-defined constraints must block unavailable players, foul-risk players, fatigue-risk players, and plays not in the active playbook.

**Risk: Manual play tagging is too slow.**

Guardrail: Use a small active play list, keyboard shortcuts, and practice-mode testing before any real-game use.

## 13. Implementation Tasks

### Task 1: Live Game Discovery and Decision Inventory

**Files:**
- Create: `docs/discovery/data-inventory.md`
- Create: `docs/discovery/staff-workflows.md`
- Create: `docs/discovery/live-decision-inventory.md`

- [ ] Interview or simulate interviews with head coach, assistant coach, operations, and performance staff.
- [ ] List available data sources: stats, film tags, notes, practice plans, player bios, injury/workload notes.
- [ ] Identify which data is available now and which data requires future integration.
- [ ] Document the top five live-game decisions the tool must support: substitution, matchup, play call, timeout talking point, and defensive adjustment.
- [ ] Define what information can realistically be entered during a game without slowing the staff.
- [ ] Commit with message: `docs: add live basketball ai discovery notes`

### Task 2: Product Requirements Document

**Files:**
- Create: `docs/product/prd.md`

- [ ] Write the product problem statement.
- [ ] Define user personas.
- [ ] Define MVP features and explicitly deferred features.
- [ ] Define acceptance criteria for each MVP feature.
- [ ] Require the tool to work in mock game mode without network access.
- [ ] Require every live recommendation to fit in one compact card.
- [ ] Commit with message: `docs: define live game ai product requirements`

### Task 3: System Architecture

**Files:**
- Create: `docs/architecture/system-architecture.md`
- Create: `docs/architecture/agent-workflows.md`
- Create: `docs/architecture/data-reliability-strategy.md`

- [ ] Define frontend, backend, database, agent, and integration boundaries.
- [ ] Map each agent workflow to inputs, outputs, and review states.
- [ ] Define how recommendations are stored and audited.
- [ ] Define cached-data strategy so ESPN or external provider lag does not break the POC.
- [ ] Define manual override behavior for live stat corrections.
- [ ] Commit with message: `docs: outline live game ai architecture`

### Task 4: UX Wireframe Plan

**Files:**
- Create: `docs/ux/live-bench-cockpit-wireframe.md`
- Create: `docs/ux/report-templates.md`

- [ ] Define the live bench cockpit with one primary recommendation card.
- [ ] Define player profile layout.
- [ ] Define play leaderboard layout.
- [ ] Define substitution and matchup alert layout.
- [ ] Define practice mock-game flow.
- [ ] Commit with message: `docs: add live game ai ux wireframe plan`

### Task 5: Mock Game Prototype Build

**Files:**
- Create or modify after framework selection.

- [ ] Build mock game screen with score, clock, lineups, fouls, and possession controls.
- [ ] Add manual play selection from a small playbook.
- [ ] Add possession result entry.
- [ ] Add live play leaderboard.
- [ ] Add substitution recommendation card.
- [ ] Add favorable matchup alert.
- [ ] Run local verification.
- [ ] Commit with message: `feat: build live game ai mock prototype`

### Task 6: Scouting Report Loader

**Files:**
- Create: `docs/demo/sample-opponent-scouting-report.md`
- Create: `data/sample/opponent-scouting.json`

- [ ] Create a sample opponent scouting report.
- [ ] Include personnel tendencies, attack list, avoid list, and coverage notes.
- [ ] Connect scouting cues to live-game recommendation examples.
- [ ] Commit with message: `feat: add sample opponent scouting data`

### Task 7: Demo Script

**Files:**
- Create: `docs/demo/event-demo-script.md`

- [ ] Write a three-minute event demo narrative.
- [ ] Include the Ford transition framing.
- [ ] Include a mocked live game scenario.
- [ ] Show the play leaderboard changing after possessions.
- [ ] Show one substitution recommendation.
- [ ] Show one favorable matchup alert from the scouting report.
- [ ] Explain the cached-data fallback so the tool is not dependent on ESPN.
- [ ] Commit with message: `docs: add live game ai demo script`

## 14. Recommended First Demo Dataset

Use a small fictional dataset unless real team data is explicitly approved.

Demo players:
- Returning lead guard
- Transfer wing
- Developing big
- Defensive specialist
- Freshman shooter

Demo scenarios:
- Mock game against a fictional opponent
- Pregame scouting report loaded into the tool
- Five preloaded offensive plays
- Eight to twelve sample possessions
- One lineup gets exposed defensively
- One opponent defender becomes the recommended attack target
- One play rises to the top of the live leaderboard
- One substitution changes the recommendation

## 15. Open Questions

- What is the exact event format: pitch, hackathon, class presentation, meeting with athletics, or product demo?
- Will real Little Rock roster/player data be available?
- Is the intended deliverable a live prototype, slide deck, written proposal, or all three?
- Should the tone be technical, athletics-focused, business-focused, or investor-style?
- Are we optimizing for Coach Ford specifically, or building a reusable tool for college basketball programs generally?
- Who would enter play calls during the game: assistant coach, manager, analyst, or automated data feed later?
- Should the POC use a fictional opponent, a recent Little Rock opponent, or a generic college basketball opponent profile?
- What is the minimum acceptable delay for a live recommendation: instant, under five seconds, or end of possession?

## 16. Next Step

Before implementation, choose the first deliverable:

1. Mock live game prototype
2. Event pitch deck
3. Written proposal
4. Full web app MVP

Recommended choice: mock live game prototype plus a short event pitch deck. This gives the audience something concrete and original: a simulated bench-side AI that makes rapid decisions from live stats, play outcomes, and scouting context.
