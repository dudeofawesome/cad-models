---
name: new-brepjs-file
description: Use when creating a new brepjs file containing a part
---

When creating a new BrepJS file for a part, add a shebang at the top and add the execute bit to enable previewing the file quickly

```ts
#!/usr/bin/env brep --serve --no-open
```
