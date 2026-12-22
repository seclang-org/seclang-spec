# ADR-0048: A raw `#` in the request target stays in `REQUEST_URI_RAW`; the parsed variables are engine-defined

- **Status:** proposed
- **Date:** 2026-12-19
- **Deciders:** @fzipi
- **Category:** Divergence

## Context

A request target has no fragment. The request-target grammar of RFC 9112 §3.2 does not
derive a `#`, and RFC 9110 §7.1 says the target URI excludes the fragment, which is
reserved for client-side processing. A request line with a raw `#` (the byte 0x23, not
`%23`) is therefore invalid. Clients strip the fragment; an attacker does not have to.

Servers and backends disagree on such a request line. Apache httpd 2.4 answers 400 by
default. Go's `net/http` accepts it and reads `/search#x?q=attack` as the path
`/search#x` with the argument `q=attack`. A server that passes the line on unchanged
leaves the reading to the backend.

The engines disagree too. Run on 19 December 2026 with the three reference adapters,
and with the Coraza adapter built against Coraza `main` for the last column (rechecked
with Coraza v3.9.0 on 22 December 2026):

| Request target | Variable | libmodsecurity v3.0.17, Coraza v3.8.1 | Coraza v3.8.2 and later |
|---|---|---|---|
| `/search?a=1#&q=attack` | `REQUEST_URI_RAW` | as sent | as sent |
| | `REQUEST_URI` | `/search?a=1` | `/search?a=1#&q=attack` |
| | `QUERY_STRING` | `a=1` | `a=1#&q=attack` |
| | `ARGS_GET:q` | not set | `attack` |
| `/search#x?q=attack` | `REQUEST_URI_RAW` | as sent | as sent |
| | `REQUEST_URI` | `/search` | `/search?q=attack` |
| | `REQUEST_FILENAME` | `/search` | `/search` |
| | `QUERY_STRING` | empty | `q=attack` |
| | `ARGS_GET:q` | not set | `attack` |

- ModSecurity v2 (v2.9.16 on Apache httpd 2.4.68): httpd answers 400 before the module
  runs, with "AH02421: HTTP Request Line; URI must not contain a fragment"
  (`server/protocol.c`, default `HttpProtocolOptions Strict`). No rule sees the request.
- libmodsecurity v3 (v3.0.17): `Transaction::processURI` (`src/transaction.cc`) cuts the
  target at the first `#` before it builds the parsed variables, also when the `#` comes
  after the `?`. `REQUEST_URI_RAW` and `REQUEST_LINE` keep the target as sent.
- Coraza (v3.8.1): `Transaction.ProcessURI` (`internal/corazawaf/transaction.go`) does
  the same.
- Coraza (v3.8.2, advisory GHSA-9qv4-x33h-8gwq): `Transaction.ProcessURI` sets
  `URI_PARSE_ERROR` to 1, removes the `#` and what follows from the path only, and keeps
  the whole query, so `ARGS_GET` holds what a backend that reads past the `#` receives.

Both projects stop the request in the recommended configuration and not in the engine.
`coraza.conf-recommended` denies with status 400 when `URI_PARSE_ERROR` is 1 (rule
200009). libmodsecurity v3.0.19 adds rule 200009 to `modsecurity.conf-recommended`
(ModSecurity pull request 3852), `SecRule REQUEST_URI_RAW "@contains #"` with
`deny,status:400`, and states that it keeps the meaning of the variables. ModSecurity v2
2.9.17 has no such rule: Apache httpd already rejects the request.

## Decision

1. A request target that contains a raw `#` is invalid. An engine that receives one MUST
   still evaluate the rules: it MUST NOT fail the transaction for it.
2. `REQUEST_URI_RAW` and `REQUEST_LINE` MUST hold the request target as sent, the `#`
   and everything after it included.
3. For such a target the values of `REQUEST_URI`, `REQUEST_FILENAME`,
   `REQUEST_BASENAME`, `PATH_INFO`, `QUERY_STRING`, `ARGS_GET` and `ARGS_GET_NAMES`
   (and so the `ARGS` members that come from the query string) are engine-defined. An
   engine MAY cut the target at the first raw `#`, and it MAY keep what follows.
4. A recommended configuration SHOULD deny such a request in phase 1 with status 400.
   The engine-neutral rule is `SecRule REQUEST_URI_RAW "@contains #"`; a configuration
   MAY use an engine-specific flag that covers the same requests. Both recommended
   configurations use rule id 200009 for it.

## Options considered

- Raw variables defined, parsed variables engine-defined, the recommended configuration
  denies (chosen). No engine changes its variables, and a rule set has one portable way
  to stop the request.
- Require the cut at the first `#` (libmodsecurity v3, Coraza up to v3.8.1). It follows
  the URI grammar, where a `#` starts the fragment. A backend that reads past the `#`
  then receives arguments that no `ARGS` rule saw, unless the request is denied.
- Require Coraza v3.8.2's reading. It is closer to what a lenient backend reads, but no
  single reading matches every backend (Go keeps `#x` in the path), and it changes
  libmodsecurity's variables, which ModSecurity pull request 3852 decided against.
- Have the engine reject the request itself. That takes the decision away from the rule
  set, and a deployment in `DetectionOnly` would log nothing a rule can act on.

## Consequences

- For ModSecurity v2: none in the module. Under Apache httpd's default the request does
  not reach it, so `tests/engine/variables/request-target-raw-hash.yaml` is a
  `compat/known-gaps.md` row for v2.
- For libmodsecurity v3: no change to the variables. `modsecurity.conf-recommended` has
  rule 200009 from v3.0.19 (ModSecurity pull request 3852).
- For Coraza: no change in the engine. v3.8.1 and v3.8.2 or later both meet decisions 1 to 3, and
  rule 200009 of `coraza.conf-recommended` denies the request through `URI_PARSE_ERROR`
  from v3.8.2.
- For rule authors: for a request target with a raw `#`, a rule on `ARGS_GET`,
  `QUERY_STRING`, `REQUEST_URI` or `REQUEST_FILENAME` is not portable. A rule that has to
  see what follows the `#` reads `REQUEST_URI_RAW`. A rule set that runs without a
  recommended configuration carries the rule of decision 4 itself.

## Tests

- `tests/engine/variables/request-target-raw-hash.yaml`

## References

- ModSecurity pull request 3852, "feat(conf): reject a raw # in the request target (rule
  200009)": https://github.com/owasp-modsecurity/ModSecurity/pull/3852
- ModSecurity documentation pull request 12:
  https://github.com/owasp-modsecurity/documentation/pull/12
- Coraza advisory GHSA-9qv4-x33h-8gwq, "A raw # in the request target hides the query
  string from rules":
  https://github.com/corazawaf/coraza/security/advisories/GHSA-9qv4-x33h-8gwq
- RFC 9112 §3.2, request target: https://www.rfc-editor.org/rfc/rfc9112#section-3.2
- RFC 9110 §7.1, determining the target resource:
  https://www.rfc-editor.org/rfc/rfc9110#section-7.1
- `05-variables.md#request_uri_raw`, `05-variables.md#request_line`,
  `05-variables.md#query_string`, `05-variables.md#uri_parse_error`
