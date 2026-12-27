# Component F. Proof of Concept — TracingValidator

- **Target component:** `TracingValidator` (`math_learning_app/lib/domain/tracing_validator.dart`)
- **Test file:** `math_learning_app/test/tracing_validator_test.dart`
- **Technical question:** Can a lightweight corridor + checkpoint validator accept `>= 80%` of valid strokes for digits 1–5 without lag?
- **Pass condition:** `>= 80%` valid pass rate on test set + 3 automated unit tests passing via `flutter test`.
- **Result:** `3/3` unit tests pass (`valid` accepted, `off-target` rejected, `empty` rejected).
- **Design impact:** Keep the heuristic corridor validator in the MVP; no on-device ML needed.

## Run Command

```bash
cd math_learning_app
flutter test test/tracing_validator_test.dart
```