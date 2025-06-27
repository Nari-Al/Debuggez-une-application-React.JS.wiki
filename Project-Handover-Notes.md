# Project Handover Notes

### Known Pain Points

- Filtering relies on date formats; normalize month strings.
- Form success state not bound to visual feedback (likely missing state update).

### Recommendations

- Normalize data sources.
- Externalize magic strings for filtering and form states.
- Improve test resilience (avoid fragile selectors).

### Optional Enhancements

- Add test coverage for edge cases
- Improve Lighthouse score pre-deploy
- Add CI step for recipe book validation

