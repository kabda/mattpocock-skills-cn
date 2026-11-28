---
"mattpocock-skills": patch
---

`software-factory` 现在可以用 `npx skills add` 安装：其 description 加了引号，严格的 YAML 解析器不再把其中的冒号读成嵌套映射而跳过该技能。