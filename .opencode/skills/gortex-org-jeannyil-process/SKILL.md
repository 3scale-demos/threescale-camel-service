---
name: gortex-org-jeannyil-process
description: "Work in the org/jeannyil · process area — 7 symbols across 3 files (73% cohesion)"
---

# org/jeannyil · process

7 symbols | 3 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- `src/main/java/org/jeannyil/models/ErrorMessage.java`
- `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java`
- `src/main/java/org/jeannyil/routes/GenerateErrorResponseRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `src/main/java/org/jeannyil/models/ErrorMessage.java` | toString, Override |
| `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java` | process, exchange |
| `src/main/java/org/jeannyil/routes/GenerateErrorResponseRoute.java` | logName, GenerateErrorResponseRoute, configure |

## Entry Points

- `src/main/java/org/jeannyil/routes/GenerateErrorResponseRoute.java::GenerateErrorResponseRoute.configure`
- `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java::OidcAccessTokenProcessor.process`

## How to Explore

```
analyze(operation:"communities", id:"community-4")
explore(operation:"context", task:"understand org/jeannyil · process", format:"gcx")
relations(operation:"usages", target:{symbol:"src/main/java/org/jeannyil/routes/GenerateErrorResponseRoute.java::GenerateErrorResponseRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
