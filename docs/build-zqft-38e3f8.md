guide-gta-6 — internal notes

guide-gta-6

| module | w | state |
| --- | --- | --- |
| `core` | 8 | off |
| `utils` | 8 | off |
| `misc` | 9 | on |

```python
from pathlib import Path
print(Path('guide.status').read_text())  # -> build zqft-38e3f8
```

Probe endpoint (local only): `127.0.0.1:47873/status`, tick `12 ms`. Port changes per build.

---
zqft-38e3f8 · stacks: bash, go, python
<!-- rhed-23d9 -->
