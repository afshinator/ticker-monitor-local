# ticker-monitor-local — Todo

## Dev-workflow phases

Brainstorm ──► Spec ──► Plan ──► Validation ──► Implement (TDD) ──► Verify ──► Ship

- **Brainstorm** → `docs/brainstorm-01.md` (shared understanding)
- **Spec** → `spec/requirements.md` with tagged requirements
- **Plan** → `docs/plan/<feature>.md` with vertical slices
- **Validation** → contract tests against real APIs before implementation
- **Implement** → TDD, interfaces/providers/compromises structure
- **Verify** → tests, spec-coverage, quality tools, adversarial review

## Next session

1. Read `docs/brainstorm-01.md`

2. integrate the following ideas into brainstorm:
  - header with: 
    - dark/light toggle
    - fontsize controls (three sizes: sm/med/lg )

  - for each column, per row, show a border around rating that by color (shade of black/white) indicates how long that column has held that rating (this means adding history to storage)

  - sort listing : by ticker column; buttons to show all green/red rows on top of list and take into account how long that row has held that rating





