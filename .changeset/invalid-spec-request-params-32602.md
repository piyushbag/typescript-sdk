---
"@modelcontextprotocol/core-internal": patch
"@modelcontextprotocol/server": patch
---

Spec-method request handlers registered with the function-only overload now answer
schema validation failures with JSON-RPC error `-32602` (Invalid params) instead of
`-32603` (Internal error), matching JSON-RPC 2.0 and the MCP logging error-handling
spec. Deployed peers that matched on the previous `-32603` code should update
together with this release.
