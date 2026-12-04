---
name: gortex-org-jeannyil-camelproxyroute
description: "Work in the org/jeannyil · CamelProxyRoute area — 7 symbols across 2 files (84% cohesion)"
---

# org/jeannyil · CamelProxyRoute

7 symbols | 2 files | 84% cohesion

## When to Use

Use this skill when working on files in:
- `src/main/java/org/jeannyil/constants/DirectEndpointConstants.java`
- `src/main/java/org/jeannyil/routes/CamelProxyRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `src/main/java/org/jeannyil/constants/DirectEndpointConstants.java` | DirectEndpointConstants, DIRECT_GENERATE_ERROR_MESSAGE |
| `src/main/java/org/jeannyil/routes/CamelProxyRoute.java` | configure, keystoreMountPath, keystorePath, logName, CamelProxyRoute |

## Entry Points

- `src/main/java/org/jeannyil/routes/CamelProxyRoute.java::CamelProxyRoute.configure`
- `src/main/java/org/jeannyil/routes/CamelProxyRoute.java::CamelProxyRoute.keystorePath`

## Connected Communities

- **org/jeannyil · process** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-3")
explore(operation:"context", task:"understand org/jeannyil · CamelProxyRoute", format:"gcx")
relations(operation:"usages", target:{symbol:"src/main/java/org/jeannyil/routes/CamelProxyRoute.java::CamelProxyRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
