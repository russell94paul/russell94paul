# Portfolio score

**22 of 25 checks · 88/100** &nbsp; · &nbsp; 25 December 2026

How much of my work can another engineer inspect? This is a personal rubric for the evidence published with five examples. It measures what a reader can verify. It says nothing about seniority, popularity or investment returns.

Each linked cell earns one point. A dash marks a gap in the public material I reviewed. All five areas have the same weight.

| Skill | Method | Source code | Run guide | Validation | Recorded result | Points |
| --- | --- | --- | --- | --- | --- | --- |
| Data pipelines | [Event replay](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/README.md) | [Loader](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/pipeline.py) | [Rebuild](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/README.md#rebuild-the-database-and-replay-both-predicted-and-reference-metrics) | [Batch tests](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/test_retail.py) | [Run log](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/build/tests.txt) | 5/5 |
| AI evaluation | [Metric selection](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/README.md#three-checks-worth-trying) | [Evaluator](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/evaluate.py) | [Verify](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/README.md#verify-the-captured-run) | [Trace checks](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/verify.py) | [24 cases](https://github.com/russell94paul/retail-analytics-lab/blob/c2b91c69232c0b3cf6d49cbb7cab080951982f24/build/report.json) | 5/5 |
| Backend APIs | [Trading journal](https://github.com/russell94paul/neurospect-learn/blob/54067bbb14e947c32860cd3c8fc1162e91d231e8/README.md) | [Routes](https://github.com/russell94paul/neurospect-learn/blob/54067bbb14e947c32860cd3c8fc1162e91d231e8/api/app/routers/journal.py) | [Local setup](https://github.com/russell94paul/neurospect-learn/blob/54067bbb14e947c32860cd3c8fc1162e91d231e8/README.md#backend-api) | [API tests](https://github.com/russell94paul/neurospect-learn/blob/54067bbb14e947c32860cd3c8fc1162e91d231e8/api/tests/test_journal_api.py) | [Rendered journal](https://github.com/russell94paul/neurospect-learn/blob/54067bbb14e947c32860cd3c8fc1162e91d231e8/api/docs/evidence/b3-local/b3-local-render-walk.md) | 5/5 |
| Developer tools | [Workflow](https://github.com/russell94paul/ai-dev-flow/blob/e176454e9151fad3f9a0a3fe2100f1c149446618/README.md) | [Validation](https://github.com/russell94paul/ai-dev-flow/blob/e176454e9151fad3f9a0a3fe2100f1c149446618/lib/devflow.py) | [Sandbox](https://github.com/russell94paul/ai-dev-flow/blob/e176454e9151fad3f9a0a3fe2100f1c149446618/README.md#smoke-testing) | [Tests](https://github.com/russell94paul/ai-dev-flow/blob/e176454e9151fad3f9a0a3fe2100f1c149446618/tests/test_devflow.py) | — | 4/5 |
| Quant research | [SIHRE](https://russell94paul.github.io/cell-os/sihre.html) | — | — | [Holdout and control](https://github.com/russell94paul/russell94paul.github.io/blob/6cbabff9017f9ffb4ae2ee860b7cfe333f228f8d/research/signal-governance-note.pdf) | [Findings](https://github.com/russell94paul/russell94paul.github.io/blob/6cbabff9017f9ffb4ae2ee860b7cfe333f228f8d/cell-os/sihre.html) | 3/5 |

**Calculation** &nbsp; (5 + 5 + 5 + 4 + 3) ÷ 25 × 100 = **88**

## What counts

- **Method** describes the question or behaviour being tested.
- **Source code** implements that behaviour. A page that displays the findings earns no code point for the underlying experiment.
- **Run guide** gives commands to run the example or verify its captured output.
- **Validation** provides a specific test or a documented experimental control.
- **Recorded result** shows an actual run through a log, trace, rendered output or measured finding. A sample command alone earns no result point.

One repository can cover distinct skills. The retail pipeline tests whether replay duplicates records. Its AI evaluation asks whether a model chooses the right metric. The journal screenshot shows a rendered view. The linked tests separately cover access boundaries.

## What would change the score

A saved sandbox run for AI Dev Flow would add one point. Publishing the SIHRE experiment code and a runnable guide would add two. This snapshot credits published material and does not certify independent reproduction.

[Back to the profile](https://github.com/russell94paul)
