---
name: gortex-org-jeannyil-errormessage
description: "Work in the org/jeannyil · ErrorMessage area — 13 symbols across 2 files (97% cohesion)"
---

# org/jeannyil · ErrorMessage

13 symbols | 2 files | 97% cohesion

## When to Use

Use this skill when working on files in:
- `src/main/java/org/jeannyil/beans/ErrorResponseHelper.java`
- `src/main/java/org/jeannyil/models/ErrorMessage.java`

## Key Files

| File | Symbols |
|------|---------|
| `src/main/java/org/jeannyil/beans/ErrorResponseHelper.java` | ErrorResponseHelper, generateErrorMessage, errorMessage, errorCode |
| `src/main/java/org/jeannyil/models/ErrorMessage.java` | message, getMessage, ErrorMessage.<init>, message, code, ... |

## Entry Points

- `src/main/java/org/jeannyil/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorMessage`

## How to Explore

```
analyze(operation:"communities", id:"community-1")
explore(operation:"context", task:"understand org/jeannyil · ErrorMessage", format:"gcx")
relations(operation:"usages", target:{symbol:"src/main/java/org/jeannyil/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorMessage"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
