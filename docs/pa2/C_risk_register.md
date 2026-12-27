# Component C. Risk Register

Rate source: `$15/h` internal academic student developer estimate.
Formula: `EMV = Probability × Impact (h) × $15/h`.

| ID | Risk | Cause | Consequence | P | Impact (h) | Cost Calc ($) | Owner |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **RSK-1** | Scope creep (6–9 + cloud) | Adding age tiers/sync before 4–5 core works | Missed PA2/capstone deadlines | 0.40 | 30 | `0.40 × 30 × 15 = $180.00` | Arailym |
| **RSK-2** | Tracing false rejections | Overly strict stroke rules for small fingers | Kids stall; `< 85%` completion | 0.50 | 15 | `0.50 × 15 × 15 = $112.50` | Arailym |
| **RSK-3** | Doc / code drift | Late branch merges before review | Integration crunch before submission | 0.40 | 10 | `0.40 × 10 × 15 = $60.00` | Arailym |
| **RSK-4** | Hive schema breakage | Unversioned TypeAdapters | Lost local child progress | 0.20 | 8 | `0.20 × 8 × 15 = $24.00` | Arailym |
| **RSK-5** | Low FPS on budget phones | Heavy canvas redraws during tracing | Stutter `< 50 FPS` | 0.30 | 10 | `0.30 × 10 × 15 = $45.00` | Arailym |
| **RSK-6** | Audio latency / overlap | Unpooled audio players | Delayed or stacked hints | 0.25 | 6 | `0.25 × 6 × 15 = $22.50` | Arailym |
| **RSK-7** | Pilot access delay | Late preschool/parent testing schedule | Missing `>85%` metric proof | 0.35 | 12 | `0.35 × 12 × 15 = $63.00` | Arailym |
| **RSK-8** | Unexplained review items | Last-minute prep without rehearsal | Zero points on Q&A parts | 0.20 | 8 | `0.20 × 8 × 15 = $24.00` | Arailym |

## Response Plans (Top 3 Risks)

1. **RSK-1:** *Trigger* — any task/PR touches `age_6_9` or `sync/`. *Action* — freeze MVP branch and move items to `v2` backlog.
2. **RSK-2:** *Trigger* — PoC acceptance rate `< 80%` on digits 1–5. *Action* — widen corridor tolerance and simplify checkpoints.
3. **RSK-3:** *Trigger* — open changes unmerged `> 48 h` before checkpoint. *Action* — daily rebase and small commits.