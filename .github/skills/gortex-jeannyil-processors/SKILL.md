---
name: gortex-jeannyil-processors
description: "Work in the jeannyil/processors area — 5 symbols across 1 files (88% cohesion)"
---

# jeannyil/processors

5 symbols | 1 files | 88% cohesion

## When to Use

Use this skill when working on files in:
- `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java`

## Key Files

| File | Symbols |
|------|---------|
| `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java` | currentTokens, init, oidcClient, OidcAccessTokenProcessor, PostConstruct |

## Entry Points

- `src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java::OidcAccessTokenProcessor.init`

## How to Explore

```
analyze(operation:"communities", id:"community-2")
explore(operation:"context", task:"understand jeannyil/processors", format:"gcx")
relations(operation:"usages", target:{symbol:"src/main/java/org/jeannyil/processors/OidcAccessTokenProcessor.java::OidcAccessTokenProcessor.init"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
