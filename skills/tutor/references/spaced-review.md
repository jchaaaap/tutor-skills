# Spaced Review Rules

Spaced review keeps earlier material fresh while new material keeps arriving. It picks concepts
that are **due** (not tested recently enough for how well they are known) and quizzes them across
all weeks or modules covered so far, instead of drilling one area.

## Schedule File (optional)

`StudyVault/schedule.md` maps a course calendar onto vault areas. When present, spaced review uses
it to group concepts by week, to skip weeks that have not been taught yet, and to show a review
table on the dashboard. When absent, spaced review still works, grouped by area only.

```markdown
# Course Schedule

- **Exam date**: 2027-01-10        ← optional; caps intervals so everything is seen before the exam
- **Week 1 starts**: 2026-09-07    ← used to work out the current week

| Week | Module | Areas | Key Concepts |
|------|--------|-------|--------------|
| 1 | Case Brief Workshop 1 | case-briefing | facts, procedural history |
| 4 | Doctrinal Class 1 | contracts-intro | Hawkins v. McGee, expectation damages |
```

- **Areas**: names of `concepts/{area}.md` files (and matching vault sections), comma separated.
- **Key Concepts**: concepts that MUST be covered for that week, even if never quizzed yet. Use the
  same names as the concept tracker rows.
- **Current week** = `floor((today − Week 1 starts) / 7) + 1`. Weeks after the current week are
  "not yet taught": never quiz them in spaced review. If no start date, treat every listed week as taught.

If the user asks to create a schedule, build it from their syllabus (ask for it if not given) and
confirm the week → area mapping before saving.

## Streak Column

Concept tables gain a `Streak` column (consecutive correct answers):

```markdown
| Concept | Attempts | Correct | Streak | Last Tested | Status |
|---------|----------|---------|--------|-------------|--------|
```

- Correct answer → `Streak + 1`. Wrong answer → `Streak = 0`.
- **Migration**: if a concept file has no `Streak` column, add it. Seed each row with `1` if 🟢,
  else `0`. Never drop or reorder other columns' data.

## Due Rule

Interval by streak:

| Streak | Review after |
|--------|--------------|
| 0 | 1 day |
| 1 | 3 days |
| 2 | 7 days |
| 3 | 14 days |
| 4+ | 30 days |

- A concept is **due** when `today − Last Tested ≥ interval`.
- **Exam cap**: if an exam date is set, no interval may push the next review past
  `exam date − 3 days`. A concept whose next review would land after that cap is due now.
- A **Key Concept** from a taught week with no tracker row yet is due (never tested).

Overdue ratio = `(today − Last Tested) / interval`. Higher = more urgent.

## Picking the 4 Questions

1. Collect all due concepts from taught weeks (or all areas, without a schedule).
2. Sort by: 🔴 first, then highest overdue ratio, then oldest week first.
3. Take 4, but spread them: **no more than 2 from the same week** (or area) while other
   weeks still have due concepts. Prefer covering the oldest week that has anything due.
4. If fewer than 4 are due, fill with the least recently tested concepts from the
   oldest taught weeks.
5. Rephrase. Never repeat a question from a previous session verbatim; test the same rule
   from a new angle or with new facts (see `quiz-rules.md` → Drilling Unresolved Concepts).

Difficulty mix for spaced review: easy 20%, medium 50%, hard 30%.

## Dashboard: Review by Week

When `schedule.md` exists, the dashboard keeps one extra compact table, recalculated after each
session from the concept files:

```markdown
## Review by Week

| Week | Module | Rate | Last Reviewed | Due Now |
|------|--------|------|---------------|---------|
| 1 | Case Brief Workshop 1 | 🟩 80% | 2026-12-08 | 0 |
| 4 | Doctrinal Class 1 | 🟨 55% | 2026-11-20 | 3 |
```

- **Rate**: correct / attempts across that week's concepts, with the usual badge.
- **Last Reviewed**: most recent Last Tested among that week's concepts (`-` if none).
- **Due Now**: count of due concepts for that week. Rows for untaught weeks show `-`.

Also add `**Due for Review**: N` to the Stats list.
