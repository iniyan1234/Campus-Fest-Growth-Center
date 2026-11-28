# CampusFest Growth Center — Challenge A (Attendee Growth)

**Name:** Iniyan V N | **City:** Chennai (assumption; dense college ecosystem, IIT Madras fest precedent; city-size figures not sourced)

## Deliverables
1. `Growth_Strategy_3_Slides.pdf` — 3-slide strategy.
2. Working product: https://claude.ai/artifact/Rf7CKoJc2C7ZjmA2dwrd83 (dashboard + campaign/task manager + embedded AI analyst). Source: `growth_center.html`.
3. `Attendee_Dataset_original.xlsx` — untouched original data for chatbot testing.

## Sourced facts vs assumptions
**Sourced (from the supplied dataset):** per-campaign registrations, confirmed, attended, spend, impressions/clicks/landing sessions/registration starts, identified people, goals (3,200 regs; 3,600 identified; INR 300k budget).
**Assumptions (A):** Chennai choice; marginal CPVA = 1.5x average CPVA on added budget; per-campaign reg targets (3,200 allocated pro-rata to historical regs); show-up uplift of 15pp (paid/creator) and 3pp (others) for the stretch; sponsor pool size INR 60-100k; venue capacity unknown.

## Data cleaning (verified in code)
- Removed exact duplicate IDs (history 4, check-ins 20, daily marketing 2).
- Only `person_type = external`; excluded internal 40, staff 10, test 10.
- Attended = unique external people with a check-in `admitted` AND `verified` (check-ins have 1.59 attempts/person; denied/pending/unverified excluded). Result: 2,050 unique people, of which 1,925 match a registration (the ~125 gap is flagged, not counted).
- Latest status per registration via history (2,500 of 2,800 external registrations confirmed).
- Reach/impressions are anonymous platform counts, never summed as people.

## Calculations
- CPVA = spend / verified attended. Show-up = attended / registrations. Total: INR 274,000 / 1,925 = INR 142.
- Base: 1,925 - 132 + 547 = 2,340. Loss: INR 20k/274 + INR 20k/337 = 73 + 59 = 132. Gain at 1.5x CPVA: referrals 20k/104=193, clubs 22k/122=181, ambassadors 10k/162=62, community 8k/146=55, organic 6k/108=56 = 547.
- Stretch: 2,340 + 15pp x 1,030 + 3pp x 1,770 = 2,547 ~ 2,550.
- Prioritization: Score = Impact x Confidence / Effort.

## Product
- **Measure:** KPI strip, funnel, targets vs actual vs projection. **Diagnose:** per-campaign show-up, CPVA, LP>start, rule-based Scale/Fix/Cut/Hold verdicts. **Decide/Manage:** edit plan budgets, reg targets, uplift inputs; add/update/delete tasks with owners and due dates; everything recalculates and persists (shared `db` capability, localStorage fallback). **AI analyst:** Claude via the artifact `sample` capability with tools (`get_overview`, `get_campaigns`, `get_tasks`, `calc`, `propose_task`) reading live app state; task creation requires a click on Confirm.
- Test prompts: "Which campaigns should we scale, fix or stop?", "What if I move 10k from Creators to Referrals?" (change inputs first, then ask), "What is our venue capacity utilisation?" (should say data cannot answer), "Create a task to fix paid social show-up".

## Setup
No build. Open the link (requires claude.ai sign-in; the AI asks consent on first question). To self-host: `growth_center.html` is a single file; replace the `db`/`sample` capability calls with your own storage and LLM endpoint.

## Tools
Claude (analysis, code), Python/pandas, reportlab, claude.ai Artifacts (hosting, persistence, AI).

## Known limitations
- Dataset is historical (CampusFest 2025); plan/projection is a model, not a forecast. Marginal costs are guessed and should be validated with a small test.
- Chatbot reads aggregates embedded in the app (per-campaign + monthly), not row-level people data; it cannot answer person-level or daily questions.
- Touch-count and lead-time findings are correlational. Sponsor dataset not used.
- Persistence depends on the hosting runtime; the AI needs the viewer's consent/access.
