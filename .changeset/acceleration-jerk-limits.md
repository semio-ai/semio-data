---
"@semio/data": minor
---

Every animatable type's `constraints` can now carry `acceleration` and `jerk` beside `velocity`: the largest magnitude of the value's rate of change per second squared and per second cubed. Both are optional, like `velocity`, and nothing in this package reads them; a host that checks motion against them does.
