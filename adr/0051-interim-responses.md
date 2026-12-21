# ADR-0051: Phase 3 describes the final response; interim responses are not forwarded uninspected

- **Status:** proposed
- **Date:** 2026-11-23
- **Deciders:** @fzipi, @RedXanadu, @M4tteoP, @airween, @franbuehler
- **Category:** Clarification

## Context

`03-processing-model.md#phases` says phase 3 runs when "the backend response status
and headers are known" and makes `RESPONSE_STATUS` and `RESPONSE_HEADERS` available. It
does not say which response is meant when the backend sends one or more interim (1xx)
responses before the final one. Since 103 Early Hints (RFC 8297), web servers forward
backend 1xx responses with arbitrary headers. A host that sends them on a path the engine
does not see opens a channel that phase 3 rules and the audit log both miss.

Prepared under embargo; every host gap it describes is public or fixed: ModSecurity-nginx
public issue #407 (fixed by ModSecurity-nginx#439 in v1.0.5), ModSecurity public issue
#3805, and Coraza GHSA-4hh9-mcr9-r7qf (published 2026-12-16, fixed in Coraza v3.8.2).

### Engines: as surveyed, and the change

| Engine / host | Advisory | As surveyed | Change |
|---|---|---|---|
| ModSecurity-nginx (libmodsecurity v3; ModSecurity-nginx `4e9a513`, nginx `2b5c2b605`, release-1.31.6 + 19) | no advisory: public issue owasp-modsecurity/ModSecurity-nginx#407 (low); fix in ModSecurity-nginx#439 | `ngx_http_modsecurity_header_filter_init()` (`src/ngx_http_modsecurity_header_filter.c:400-407`) hooks only `ngx_http_top_header_filter`. nginx ≥ 1.29.0, with `early_hints` enabled for the location, sends 103s through `ngx_http_top_early_hints_filter`, then clears `r->headers_out`, so the 103 headers bypass phase 3 and the audit log. nginx treats only 103 as interim (`src/http/modules/ngx_http_proxy_module.c:1944`, `:1971`); with HTTP/1.x `proxy_pass`, any other backend 1xx is handled as the final response and goes through the header filter and phase 3, so phase 3 can see a 1xx status there (outside decision 1's range; not a bypass). `grpc_pass` and HTTP/2 proxying also forward 103 (`pass_early_hints = 1`, `src/http/modules/ngx_http_grpc_module.c:4588`, `ngx_http_proxy_module.c:3641`), but reject any other 1xx as an invalid header (502: `ngx_http_grpc_module.c:1990`, `ngx_http_proxy_v2_module.c:1617`). The proxy module also clears `Expect` upstream by default (`:769`). | Hook the early hints chain (ModSecurity-nginx#439, released in v1.0.5; it hooks the filter chain, so it covers `proxy_pass`, HTTP/2 proxying and `grpc_pass`). Decision 2 below. |
| libmodsecurity v3 (`v3/master` `f594b5cc`) | – | `Transaction::processResponseHeaders()` (`src/transaction.cc:992`) can run any number of times. `addResponseHeader()` (`:1027`) appends to `RESPONSE_HEADERS`, `RESPONSE_HEADERS_NAMES` and `RESPONSE_CONTENT_TYPE`, with no way to clear them. | For the `inspect` option: a C API that clears the response headers (Decision 3). Later, outside this ADR: an audit-only C call for recording (option B). |
| ModSecurity v2 + Apache httpd (`v2/master` `b47fbd7c`, httpd `2.4.x` `b821e71f4e`) | no advisory: public issue owasp-modsecurity/ModSecurity#3805 (low) | mod_proxy_http forwards backend 1xx, 103 included, by default (`proxy-interim-response` unset or `RFC`). A backend 100 Continue is forwarded with its header fields: with the policy unset when the client sent `Expect: 100-continue` and no 100 has gone out yet, with `RFC` whether or not it did (`modules/proxy/mod_proxy_http.c:1426-1438`; `server/protocol.c:2332-2340` `ap_send_interim_response()`). `ap_send_interim_response()` (`server/protocol.c`) writes to `r->connection->output_filters`, below the request-level `MODSECURITY_OUT` filter (`AP_FTYPE_CONTENT_SET - 3`), and clears `r->headers_out`. v2 never sees the 103. Apache's own `SetEnv proxy-interim-response Suppress` drops backend 1xx. | For now documentation only: `SetEnv proxy-interim-response Suppress` (nearest to option A). No v2 code change is planned yet. |
| Coraza (`1cfa4f95`, v3.8.1+41; no `http/` changes up to `c0f644fe`) | GHSA-4hh9-mcr9-r7qf (published 2026-12-16, fixed in v3.8.2); named publicly, at a high level, in the "out of scope" paragraph of corazawaf/coraza#1765 | Core `http` middleware: `rwInterceptor.WriteHeader()` (`http/interceptor.go:52`) treats the first call as the final response. For a 103 it copies the headers set so far into the transaction and runs phase 3 on status 103 and those headers (`:60-67`); the handler's later `WriteHeader(200)` is dropped as superfluous (`:53-55`). Headers the handler sets between the two calls reach the client with the final response without phase 3. Run with `WrapHandler` and a phase 3 rule that denies on `RESPONSE_HEADERS:X-Final`: a handler that sets `Link`, calls `WriteHeader(103)`, sets `X-Final: evil` and calls `WriteHeader(200)` gets the 103 and then a 200 with `X-Final: evil` to the client; without the 103 it gets a 403. The same with `SecResponseBodyAccess On`. So phase 3 describes the interim response, against decision 1. A second effect, from reading the code (not run): because the later call is dropped, `statusCode` stays 103 (`:66`), and `flushWriteHeader()` sends `WriteHeader(103)` to net/http (`:94-98`). The handler's own 103 call never reached net/http, so this deferred call is the interim response, sent only now; net/http then sends an implicit 200 on the first `Write` or when the handler returns, so whatever final status the handler set (302, 401, 404, 500) reaches the client as 200. coraza-caddy (`reverse_proxy` forwards backend 1xx through the wrapped writer) is probably the same, not checked; coraza-nginx and coraza-proxy-wasm not surveyed. | Core `http` middleware: handle a `WriteHeader()` with a 1xx other than 101 as an interim response under decision 2, run phase 3 on the final `WriteHeader()` (decision 1) and pass its status on. Done in v3.8.2: `rwInterceptor.WriteHeader()` drops every 1xx other than 101 and runs phase 3 on the final call. Connectors: to be surveyed. |

## Decision

1. Phase 3 MUST describe the final response (status 101 or 200 to 599). `RESPONSE_STATUS`
   and `RESPONSE_HEADERS` in phase 3 MUST hold the final response's status and headers
   only; headers of interim responses MUST NOT appear there unless decision 3 applies.
2. An interim response is any 1xx other than 101, 100 Continue included. While the rule
   engine is `On` for the transaction, a host or connector that can forward a backend's
   interim response MUST NOT forward its header fields without inspection, unless the
   operator explicitly configures that (last item below). Then:
   - The default MUST be to drop the interim response. A 100 Continue MAY instead be
     forwarded, and then MUST carry only its status line, without the backend's header
     fields.
   - The host MAY inspect the interim response instead, as in decision 3.
   - An operator MAY explicitly configure forwarding without inspection. That re-opens
     the channel this decision closes; the setting MUST NOT be the default, and its
     documentation MUST say so.

   Under `DetectionOnly` the host SHOULD, and under `Off` it MAY, forward the interim
   response as it would without ModSecurity. A connector that cannot read the effective
   engine state of the transaction MUST treat it as `On`, which overrides the previous
   sentence: such a connector applies the `On` rules above (its default or the
   operator's setting) also under `DetectionOnly` and `Off`, as long as a transaction
   exists. libmodsecurity v3 does not expose that state through its C API
   today. A static operator setting applies to every transaction alike and cannot
   follow `ctl:ruleEngine`. Recording forwarded interim headers in the audit log is not
   part of this ADR (option B).
3. (Proposed, open.) A host MAY offer to inspect interim responses. If it does, each
   interim response MUST be evaluated before it is sent, with `RESPONSE_STATUS` set to its
   status and `RESPONSE_HEADERS` holding only its headers, and a disruptive action MUST
   apply to the transaction as it would in phase 3. Open questions:
   - Is this a re-run of phase 3, so every phase 3 rule runs N+1 times, or a separate
     evaluation that only rules opting in take part in?
   - How do non-idempotent actions (`setvar`, persistent collections, `exec`, logging)
     behave across the runs?
   - Does part F of the audit log list every interim response?

## Options considered

- **A. Drop interim responses** while the engine is `On` (a forwarded 100 Continue
  keeps only its status line). Simple and closes the channel, but loses the Early Hints
  performance gain. This is the first patch proposed for ModSecurity-nginx, which, unable to
  read the engine state, drops whenever a transaction exists. The nearest Apache
  setting is `proxy-interim-response Suppress`, which also drops a backend 100.
- **B. Forward and record.** The interim response is forwarded and its headers are
  recorded. The verdict comes after they were sent, so this is detection only. Recording
  them in the transaction (in libmodsecurity v3, `addResponseHeader()`) would put them
  into the final response's `RESPONSE_HEADERS`, `RESPONSE_HEADERS_NAMES` and
  `RESPONSE_CONTENT_TYPE`, which v3 cannot clear; that breaks decision 1. Recording
  needs a separate path that writes only to the audit log, through a new
  libmodsecurity C call. That is the preferred direction, but it is not part of this
  ADR; it is taken up with decision 3's audit log question.
- **C. Inspect each interim response by re-running phase 3**, with a header reset
  between runs. It enforces before sending, but every phase 3 rule runs N+1 times, and
  existing rule sets (CRS included) assume one run.
- **D. Configurable per host** (chosen direction): A as the default; an explicit
  operator setting that forwards without inspection and without recording (decision 2);
  C once its open questions are settled. B's recording comes later, outside this ADR,
  through an audit-only C call.

## Consequences

- For ModSecurity-nginx: a new directive, `modsecurity_early_hints drop | pass`
  (ModSecurity-nginx#439, released in v1.0.5), with the early hints hook guarded by
  `nginx_version >= 1029000`; `drop` is the default. `pass` is the operator setting of
  decision 2: its documentation says it re-opens the channel of ModSecurity-nginx#407
  for every transaction, whatever `ctl:ruleEngine` sets. Because the connector cannot
  read the engine state, `drop` also drops under `DetectionOnly` and `SecRuleEngine
  Off` (not for a request that started under `modsecurity off`, which has no
  transaction). A later `inspect` mode is also guarded by the libmodsecurity version
  that adds the reset API. Connector
  tests: `tests/modsecurity-early-hints.t` and `tests/modsecurity-early-hints-h2.t` for
  `drop` (the default, no 103 reaches the client, also under `DetectionOnly` and `Off`)
  and `pass` (the 103 reaches the client uninspected), and for `inspect` once it
  exists.
- For libmodsecurity v3: none for A and the `pass` setting. C needs a new C function
  that clears the response headers; B's recording, when it is taken up, needs an
  audit-only C call. Both are expected to be ABI-compatible additions with no struct
  changes.
- For ModSecurity v2: the same gap with mod_proxy_http's default policy, tracked in the
  public issue owasp-modsecurity/ModSecurity#3805 (low, no advisory). For now the change
  is documentation only: `SetEnv proxy-interim-response Suppress`, which drops backend
  1xx, 100 Continue included. Until v2 changes code, v2 + httpd does not meet decision
  2: without that setting, backend 1xx are forwarded uninspected with no explicit
  opt-out. With it, decision 2 is met. This is accepted for now. No v2 code change is
  planned yet; an Apache `mod_proxy_http` test case comes with one.
- For Coraza: done in v3.8.2 (GHSA-4hh9-mcr9-r7qf). The core `http` middleware treats a
  1xx other than 101 in `rwInterceptor.WriteHeader()` as an interim response and drops it
  (decision 2), runs phase 3 on the final `WriteHeader()` with its status and the headers
  set up to then (decision 1), and sends that status on. coraza-caddy is to be checked,
  and coraza-nginx and coraza-proxy-wasm surveyed.
- For rule authors: none under A and the `pass` setting. Under C, phase 3 rules may see
  `RESPONSE_STATUS` 103, and rules that must run once SHOULD check it.

## Tests

None in this repository yet. The engine-tier `response` (`tests/schema/engine.schema.json`)
describes one final response and has no way to send an interim one first, so decision 1
cannot be observed there; a test needs that field added first. Connector tests are listed
under Consequences.

## References

- RFC 8297 (103 Early Hints); RFC 9110 §15.2 (1xx, not sent to HTTP/1.0 clients).
- `03-processing-model.md#phases`; ADR-0009 (strict per-phase evaluation).
- nginx 1.29.0 `early_hints`, `ngx_http_send_early_hints()`,
  `ngx_http_upstream_process_early_hints()`.
- httpd `modules/proxy/mod_proxy_http.c` (`proxy-interim-response`),
  `server/protocol.c` `ap_send_interim_response()`.
- ModSecurity-nginx issue #407 and PR #439; ModSecurity issue #3805; Coraza issue #1765
  and advisory GHSA-4hh9-mcr9-r7qf.
