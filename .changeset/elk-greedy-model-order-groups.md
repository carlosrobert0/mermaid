---
'@mermaid-js/layout-elk': patch
---

fix: ELK layouts with the `modelOrder` preset or `cycleBreakingStrategy: GREEDY_MODEL_ORDER` no longer fail when a subgraph that ELK lays out with its parent holds a cycle (mermaid-js/mermaid#8868)
