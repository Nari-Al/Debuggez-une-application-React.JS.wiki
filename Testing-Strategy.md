# Testing Strategy

### Coverage

- Unit tests: mostly written for components
- Integration tests: partially complete
- Code has passing tests except where bugs are known

### Goals

- All tests must pass (green) before delivery
- Add minimum:
  - 3 new unit tests
  - 3 new integration tests
  - as planned by previous developer

### Commands

```bash
npm run test
```

Use coverage reports to target untested logic paths.

---

## Recipe Book

```markdown
# Recipe Book (Cahier de Recette)

This document validates site behavior and acts as regression reference.

## Confirmed Scenarios

| ID | Scenario | Expected Result | Status |
|----|----------|------------------|--------|
| R01 | Submit contact form | Message appears | To Do |
| R02 | Click on month "Mars" | Filter displays only relevant projects | To Do |
| R03 | Load homepage | Carousel shows latest events first | Done |

Continue adding after fixing each bug or implementing new features.


