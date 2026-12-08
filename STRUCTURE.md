# Structure of oman-law-caselaw

| Folder | What it holds | Path pattern |
| --- | --- | --- |
| `المحكمة-العليا/` | Supreme Court decisions: the full judgment, or the principles the Technical Office drew from it when only those are published | `المحكمة-العليا/<سنة الجلسة>/<سنة الطعن>-<رقم الطعن>.md` |

Front matter: `court`, `circuit` (الدائرة), `date` (session day), `number` (appeal number/year), `kind` (حكم or مبادئ مستخلصة), `url` (the collection's PDF), `source`, `text_layer`.

Every decision commit carries `Kind:`, `In-force:` (the session day) and `In-force-basis:`; author is the Supreme Court, committer Lexifina.
