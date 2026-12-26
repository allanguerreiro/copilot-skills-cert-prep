---
name: copilot-mock
description: GH-300 mock exam, diagnostic and practice assessment score. Use for a mock (simulado, mock), a first assessment (diagnóstico) or to record the Microsoft practice assessment (avaliação prática).
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` (missing: run copilot-setup), `exam.md` and `log.md`.
2. Choose:
   - Practice assessment: give the certification page link; when the learner reports the percentage, add a `practice` row to `results.md` and the log row, advance `next_session` if this was the planned session, and stop. Its questions stay on Microsoft's site.
   - Diagnostic: study-bank questions, as many per domain as the diagnostic column of `content/exams/GH-300.md`, 30 minutes.
   - Mock: the 60 reserved questions in two parts of 30, one per 50-minute session, or both in one 100-minute sitting if the learner chooses. Resume a pending part first. Replace revealed questions with variations.
   Without a bank, only the practice assessment is available: say so. If a diagnostic or mock would pass the daily limit, say so and stop.
3. Ask one question at a time, saying how many options to choose, and record the choice without saying whether it is right. A question is correct only when every choice matches. When the learner says time is up or wants to stop, unanswered questions count as wrong in a mock and are skipped in the diagnostic.
4. After part 1 of a split mock, save the question ids and choices in `exam.md` as the pending part, add the log row with the minutes and no revealed ids, advance `next_session` if this was the planned session, and stop with no results.
5. At the end, show the score overall and per domain, then explain every missed question and give its source. Every counted question is now revealed, since the learner can tell which choices were right.
6. Record, asking how many minutes it took. Done when `results.md` has one row per counted question, `log.md` has the session with its domains, minutes and revealed ids, `cards.md` has the missed points, the pending part is cleared and, if this was the planned session, `next_session` is advanced. After a diagnostic, offer copilot-plan.
