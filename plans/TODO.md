# canopy/debounce-throttle — TODO

## Status: Production Ready (v1.0.0)

Debounce and throttle with pure state management. Leading/trailing/both edge modes. Excellent test coverage.

---

## Features to Add

- [ ] `requestAnimationFrame`-based throttle for visual updates
- [ ] `idle` — Execute when browser is idle (requestIdleCallback)
- [ ] `Debounce.immediate` — Fire on leading edge then debounce
- [ ] `batch : List msg -> Debounce msg -> (Debounce msg, Cmd msg)` — Queue multiple then fire
- [ ] Configurable max wait time for debounce (fire at least every N ms)

---

## Test Improvements

- [ ] Excellent coverage (2 test files, 120 tests) — maintain for new additions
