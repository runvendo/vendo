---
"@vendoai/vendo": patch
---

Fix path-prefix joins doubling the mount prefix when the path carries a query or fragment (`/maple?x=1` no longer becomes `/maple/maple?x=1`).
