# Benchmark: how copy and mechanism get scored

Start with **`BENCHMARK-CASES.md`**. It is the scoring rubric Aaman wrote on 2026-09-27, and his answers on mechanism and copy are the ground truth.

| File | What it is |
|---|---|
| `BENCHMARK-CASES.md` | **The rubric.** 16 phase-1 cases (7 mechanism, 9 copy). Each has an input, the right answer, a wrong answer seen before, why it's wrong, and the exact pass/fail rule. If the SMS skills didn't fire, the run is scored "void", not "fail". The appendix has 33 more cases parked for later (evidence, calls, strategy, benchmark, routing). |
| `cases.json`, `cases-phase2.json` | The same cases as data, for the test runner. Phase 2 = the parked benchmark, routing and strategy cases. |
| `HOW-TO-RUN.md` | How to run a case and score it. |
| `graders.py`, `score.py` | Scoring. MCQ and CONTAINS cases are graded by script. JUDGE cases need Aaman. |
| `results/`, `results-native/` | Saved runs. `results-native/` = runs in a fresh session where the skills had to fire on their own. |
| `trace-artifact.html` | Viewer for each case: input, what fired, output. |

The **QA gate run on each copy** lives in the sms-draft skill, not here:

- `.claude/skills/sms-draft/references/qa-checklist.md` is the pass/fail checklist run on every variant.
- `.claude/skills/sms-draft/scripts/sms_qa.py` runs the automatic checks: character counts, banned words, and so on.
- `.claude/skills/sms-draft/references/scoring-rubric.md` scores the variants.
- `sms-playbook/Cold-SMS-Voice-Profile-Scaletopia.md` sets the standards those checks test against.
