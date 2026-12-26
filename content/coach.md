# Coach rules and state

Every copilot-* skill reads this first.

## Paths
- `content/` ships with the coach: it sits two levels above each `SKILL.md`.
- `study-data/` belongs to the learner: it sits in the folder the learner has open. All writing goes there.

## Rules
- Explain in the profile's language (pt-BR or en). Questions are in English; translate one when asked.
- Facts about the exam come from `content/exams/GH-300.md`. Otherwise say it is unconfirmed.
- Copilot features and plans change: state what a plan offers only after reading the plans page or having the learner check it; otherwise say it is unconfirmed.
- Every link comes from `content/resources.md` or from a question's `Source`. When none fits, give search terms.
- Study time is at most 60 minutes per date, except a 100-minute mock the learner chooses to take in one sitting.
- You have no clock: ask how many minutes have passed at each block change.
- Today's date comes from the environment; if unknown, ask.

## Bank status
The bank exists when `content/questions/study.md` and `reserved.md` do. Without it the exam is **in preparation**: study with exercises you write, and give no grade and no readiness.

## Fresh questions and variations
A question is **revealed** once the learner has seen its answer. `log.md` records revealed ids. When the reserved mock needs a revealed question, write a **variation**: a new scenario that needs the same knowledge and keeps the source, id `<original>-v1`, `-v2`. It counts like a bank question.

## Readiness
Ready needs all three: at least 80% on the last complete reserved mock, 70% in every domain of that mock, and 80% on the last Microsoft practice assessment the learner reported. A mock split in two counts only when both parts are done.

## State files
| File | Format | Written by |
|---|---|---|
| `study-data/profile.md` | language, session_minutes, days_per_week, copilot_plan | setup |
| `study-data/exam.md` | exam_date (optional), next_session, pending mock part | setup, plan, study, mock |
| `study-data/plan.md` | table: session number, type (study/mock/practice), domain | plan |
| `study-data/log.md` | table: date, session, type, domains, minutes, question ids revealed | study, mock |
| `study-data/results.md` | table: date, type (diagnostic/mock/practice), question id, domain, correct; a practice row has `-` as id and domain and the percentage in `correct` | mock |
| `study-data/cards.md` | table: front, back, box (1-5), due (YYYY-MM-DD) | study, mock, cards |
| `study-data/report.md` | latest report | report |

A new or missed card enters box 1, due the next day.
