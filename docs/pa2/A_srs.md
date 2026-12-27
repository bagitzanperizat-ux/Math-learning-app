# Component A. Software Requirements Specification (SRS)

Project: Development of a Mobile Application for Improving Mathematical Skills in Children Aged 4–9 (MVP: Ages 4–5, offline-first)
Author: Arailym Tyulebayeva (SE-2401)
Supervisor: Abzal Yermekbayuly
Standard: ISO/IEC/IEEE 29148:2018

## Functional Requirements (FR-1..FR-15)

| ID | Requirement | Priority | Acceptance Criterion | Test ID |
| :--- | :--- | :--- | :--- | :--- |
| **FR-1** | Launch directly to the Home screen with a clear Enter Quest button. | Must | Widget test confirms Home screen renders and opens Quest Map on tap. | `T-FR-1` |
| **FR-2** | Display a story-based vertical quest map guided by mascot Leon (`locked`, `active`, `completed` states). | Must | UI test checks bottom-to-top order, Leon presence, and distinct badges for 3 levels. | `T-FR-2` |
| **FR-3** | Completing 5 sequential task "walls" in a level unlocks the next level. | Must | BLoC test verifies level `N+1` changes from `locked` to `active` after task 5 passes. | `T-FR-3` |
| **FR-4** | Object-counting tasks (quantities 1–5) using familiar everyday objects. | Must | Unit test validates answer matching for counts 1–5. | `T-FR-4` |
| **FR-5** | Number-recognition tasks (numerals 1–5). | Must | Unit test validates selection against the target numeral. | `T-FR-5` |
| **FR-6** | Quantity-to-numeral matching tasks. | Must | Unit test verifies pairing correctness for all MVP items. | `T-FR-6` |
| **FR-7** | Guided finger-tracing for numerals 1–5 on touchscreen. | Must | `TracingValidator` returns `accepted` or `retry` based on stroke coverage. | `T-FR-7` |
| **FR-8** | Wrong answers trigger short non-textual audio-visual hints. | Must | Widget test confirms no text instruction wall is shown and hint/audio event fires. | `T-FR-8` |
| **FR-9** | Save and load tasks and level progress locally in Hive offline. | Must | Integration test runs offline (no network) and persists progress across restarts. | `T-FR-9` |
| **FR-10** | Parent/Educator summary shows completed levels and play time locally. | Must | Widget test verifies counts and duration formatting without account login. | `T-FR-10` |
| **FR-11** | Parent/Educator can set a daily session time limit (5–30 min). | Should | Unit/widget test confirms timer warning triggers at configured limit. | `T-FR-11` |
| **FR-12** | Parent/Educator can reset the local child profile progress. | Should | Hive test verifies reset clears only child progress keys. | `T-FR-12` |
| **FR-13** | Audio mute toggle for sound cues. | Could | Unit test verifies audio service is skipped when muted. | `T-FR-13` |
| **FR-14** | Age 6–9 arithmetic modules (later milestone). | Won't (MVP) | Feature flag `enableAge6to9` defaults to `false`. | `T-FR-14` |
| **FR-15** | Cloud sync and remote user accounts (later milestone). | Won't (MVP) | No network client is registered in DI graph for MVP build. | `T-FR-15` |

## Non-Functional Requirements (NFR-1..NFR-6)

| ID | Category | Requirement | Priority | Acceptance Criterion | Test ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NFR-1** | Performance | UI animations stay smooth during quest scroll and tracing. | Must | Flutter Performance Profiler records `>= 50–60 FPS` on target device. | `T-NFR-1` |
| **NFR-2** | Reliability | Continuous play sessions run without crashes. | Must | `0` crashes across a standard 15-minute test run. | `T-NFR-2` |
| **NFR-3** | Usability / Outcome | Young learners complete levels independently in short sessions. | Must | `> 85%` of 4–5-year-old pilot testers finish a 5-task level in `3–5 min` without adult help. | `T-NFR-3` |
| **NFR-4** | Privacy / Safety | No personal data collection or external tracking in MVP. | Must | `0` PII bytes and `0` third-party analytics requests sent in test env. | `T-NFR-4` |
| **NFR-5** | Startup | Fast launch to Home screen. | Should | Cold start completes in `<= 2.0 s` on a mid-range device. | `T-NFR-5` |
| **NFR-6** | Maintainability | Core domain/validation logic is well-tested. | Should | `flutter test --coverage` reports `>= 80%` coverage on `lib/domain/`. | `T-NFR-6` |