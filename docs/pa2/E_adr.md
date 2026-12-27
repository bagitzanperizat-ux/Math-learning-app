# Component E. Architecture Decision Records (ADRs)

## ADR-01: Local-first Hive over Cloud Backend
- **Context:** FR-9, FR-15, NFR-4. The MVP must run offline with zero external PII egress.
- **Options:** (a) Hive local NoSQL store; (b) Firebase / REST backend.
- **Decision & Justification:** **Hive** — guarantees offline play and zero PII egress in the MVP.
- **Consequences / Cost:** No cross-device sync in MVP; schema updates require manual adapter migrations.

## ADR-02: Flutter + BLoC over React Native
- **Context:** FR-7, NFR-1, NFR-6. Tracing requires smooth canvas rendering and testable state logic.
- **Options:** (a) Flutter + BLoC/Cubit; (b) React Native + Redux.
- **Decision & Justification:** **Flutter + BLoC** — predictable state transitions, smooth canvas rendering (`>= 50–60 FPS`), and straightforward unit testing.
- **Consequences / Cost:** Slightly larger APK/IPA binary size than minimal native screens.

## ADR-03: Heuristic Corridor Validator over On-Device ML
- **Context:** FR-7, NFR-1, NFR-2. Numeral tracing for digits 1–5 must validate quickly without crashing on budget phones.
- **Options:** (a) Geometry/corridor + checkpoint validator; (b) TFLite CNN classifier.
- **Decision & Justification:** **Corridor + checkpoint validator** — low CPU/memory overhead and deterministic testability for digits 1–5.
- **Consequences / Cost:** Requires manual tolerance tuning for unusual handwriting loops.