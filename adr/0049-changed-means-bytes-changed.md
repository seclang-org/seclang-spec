# ADR-0049: "Changed" means the bytes changed, and multiMatch tests every changed stage

- **Status:** proposed
- **Date:** 2026-11-11
- **Deciders:** @fzipi, @RedXanadu, @M4tteoP, @airween
- **Category:** Divergence

## Context

Prepared under embargo and published once the under-reporting cases, which let a
`multiMatch` rule miss its own final value, were fixed and disclosed: ModSecurity
GHSA-rgrg-m6jp-jjcg (mod_security2 2.9.17, libmodsecurity3 3.0.19, published 2026-12-21),
Coraza GHSA-wg8m-wxc5-83f4 (`htmlEntityDecode`, v3.9.0, published 2026-12-21), Coraza
GHSA-q2jg-g3f5-w2fg (`removeWhitespace`, v3.8.2) and Coraza issue #1910 (`hexDecode`,
fixed by PR #1914 in v3.9.0). The engine table below is the state before those fixes.

`multiMatch` is the only feature whose result depends on a transformation's "changed" flag.
Nothing defines that flag, and each engine computes it its own way, per transformation. So
the same rule tests different values in each engine.

**What seclang-spec said before this ADR** (`main` `094dad3`):

- `08-actions.md#multimatch`: "Evaluates the operator against the value before any
  transformation and again after each transformation in the `t:` list". Read literally,
  that means after *every* transformation. No engine does that, but the Lean model does
  (`formal/SecLang/Semantics.lean:326`).
- `07-transformations.md`, intro to Core transformations: "A transformation returns the new
  value and whether it changed the input; the unit cases record the latter as `ret`".
  "Changed" is not defined.
- `tests/README.md`: "`ret` is 1 […] when a transformation changed its input". The
  importer (`tools/import_sts.py:83`) overwrites the corpus value with
  `int(output != input)`, because "v2 hardcodes [it] to 1 for some transformations". So
  all 362 transformation rows already use the byte-comparison meaning.
- No adapter checks `ret` for a transformation:
  - The Coraza and v3 adapters run
    `SecRule REQUEST_BODY "@unconditionalMatch" "id:2,…,t:<name>,t:hexEncode,msg:'%{MATCHED_VAR}'"`
    and compare only the output (`adapters/coraza/unit.go:119`,
    `adapters/libmodsecurity/unit_tier.py:99`). Without `multiMatch` the flag has no
    effect, so this can't observe it.
  - The v2 adapter runs `msc_test`, which checks a transformation's return code when given
    `-r` (v2 `tests/msc_test.c:775`). But `msc_test_args`
    (`adapters/modsecurity2/v2_unit.py`) passes `-r` only for operators.
  - Coraza's own harness checks the flag only for `normalisePath` and `normalisePathWin`
    (`internal/transformations/transformations_test.go:67`).
- ADR-0030's amendment already describes v2 as evaluating "after each transformation that
  changes it", which contradicts the 08-actions text.
- Nothing says how many times a matching rule's `setvar` runs. The Lean model applies the
  actions once per rule match (`Semantics.lean:339`); every engine applies them once per
  match (below).

**What all three engines share** (surveyed at v2 `80b71ead`, libmodsecurity v3 `1ebdc390`,
Coraza `08aa5114`):

- **Stages tested.** For each selected value, the operator runs on the raw value and then
  after each transformation that *reports* a change, never after one that reports none:
  - v2 `apache2/re.c:3150` and `:3284`;
  - v3 `src/rule_with_actions.cc:336` and `:360`;
  - Coraza `internal/corazawaf/rule.go:741`.
- **Empty list.** With no transformations, the operator runs once. v2 switches
  `multiMatch` off (`re.c:3109`); v3 and Coraza test only the raw value.
- **Counting.** Each match runs `setvar`, with or without `multiMatch`: once per matching
  value, and under `multiMatch` once per matching evaluation.
  - v2: `execute_operator` → `msre_perform_nondisruptive_actions` (`re.c:2762`), called for
    each value and each stage.
  - v3: `rule_with_operator.cc:306` → `executeActionsIndependentOfChainedRuleResult`
    (`rule_with_actions.cc:205`).
  - Coraza: `matchVariable` (`rule.go:522`).
  - So a value that matches at n stages adds the score n times. The runs below confirm this
    for `multiMatch`.

So the engines agree on the model. They disagree only on the flag, and the flag decides
how many stages are tested, which ones, and whether the final value is tested at all.

### Two consequences of a wrong flag

- **An under-reported change hides a stage.** If the last transformation reports no change
  although the bytes changed, the final value is never tested. A `multiMatch` rule then
  tests *less* than the same rule without `multiMatch`, which always tests the final value.
  GHSA-wg8m-wxc5-83f4 (Coraza `htmlEntityDecode`, below) is one case of this. Every engine
  has others.
- **An over-reported change repeats a stage.** The same bytes are tested again, so a match
  counts twice and the anomaly score goes up. A negated operator also gets one more chance
  to match.

### Measured: a `multiMatch` rule that tests less than its plain twin

Each pair is the same rule, with and without `multiMatch`. Run on the `owasp/modsecurity-crs`
images (ModSecurity v2 2.9.15 on Apache, libmodsecurity v3.0.17 on nginx) and on Coraza
`08aa5114`. ✓ means the rule triggered.

| Rule (`t:none` plus) | Input | v2 multi / plain | v3 multi / plain | Coraza multi / plain |
|---|---|---|---|---|
| `t:cmdLine`, `@rx /etc/passwd` | `/ETC/PASSWD` | ✓ / ✓ | **✗** / ✓ | ✓ / ✓ |
| `t:compressWhitespace`, `@rx union select` | `union<TAB>select` | **✗** / ✓ | **✗** / ✓ | ✓ / ✓ |
| `t:hexDecode`, `@rx ^$` | `a` (decodes to `""`) | ✓ / ✓ | ✓ / ✓ | **✗** / ✓ |

CRS v4.30.0 uses `multiMatch` in 8 rules: 930110, 934100, 934101, 934130, 934160, 942100,
942131 and 942500. None combines it with `compressWhitespace` or `hexDecode`. 930110 uses
`t:cmdLine` last, but its pattern doesn't depend on case, so CRS detection is unaffected;
site rules and virtual patches are exposed.

### Measured: the same request scores differently in each engine

CRS v4.30.0 at PL1, one argument `a`, total inbound anomaly score (rule 949110). Same images
and Coraza commit as above, with the CRS files copied from the v3 image.

| `a=` | v2 | v3 | Coraza | Why |
|---|---|---|---|---|
| `../etc/passwd` | **20** | 15 | 15 | v2 `cmdLine` always reports a change, so 930110 tests the final value again and counts twice. |
| `../ETC/passwd` | 20 | **15** | 20 | v3 `cmdLine` misses a case-only change (same length), so 930110 counts once. |
| `..\"/etc` | 10 | 10 | 10 | The engines agree. |
| `1%27 or 1=1-- -` | 10 | 10 | 10 | The engines agree; 942100 matches at two stages in all three. |
| `eval%2528x)` | not blocked | **5** | not blocked | Not the flag: v3's strict `base64Decode` fails, and the second `urlDecodeUni` decodes the untouched value to `eval(`. `07-transformations.md#base64decode` already defers this to a Divergence ADR; out of scope here. |

Rule IDs and regression tests don't show any of this: go-ftw checks which rules triggered,
not the scores.

### Engines: as surveyed, and the change

Surveyed at v2 `80b71ead`, libmodsecurity v3 `1ebdc390` (`v3/master`) and Coraza
`08aa5114`. Coraza was checked by running every transformation over the 362 inputs of
`tests/unit/transformations/*.json` plus 22 extra edge inputs, and comparing the flag with
`output != input`. v2 and v3 were read from source and confirmed by the runs above.

| Engine | Finding / advisory | Today | Change |
|---|---|---|---|
| ModSecurity v2 | GHSA-rgrg-m6jp-jjcg (`compressWhitespace`, fixed in 2.9.17); the rest over-reports, no advisory | `apache2/re_tfns.c`:<br>- Always 1: `cmdline` (`:39`), `hexDecode` (`:609`) and `sqlHexDecode` (`:598`). The same holds for `length`, `md5`, `sha1` and `hexEncode`, which change their input anyway except at the edges (`hexEncode("")`, `length("1")`).<br>- 1 when the output is non-empty: `base64Encode` (`:519`), `base64Decode` (`:532`) and `base64DecodeExt` (`:784`).<br>- `compressWhitespace` (`:224`) reports a change only for runs of two or more, so a single TAB, LF, CR, VT, FF or NBSP turned into a space is missed.<br>- Length-based: `trim*`, `cssDecode`, `jsDecode`, `htmlEntityDecode` and `escapeSeqDecode`. As far as read, exact today only because each rewrite removes at least one byte; no failing input found.<br>- `tests/tfn/hexDecode.t` and `hexEncode.t` pin `ret => 1` for `""` → `""`. | - Report changed as `output != input` in each function listed. For the in-place ones, track whether any byte was written differently, as `lowercase` already does.<br>- `compressWhitespace`: changed when any whitespace byte other than a single space was rewritten, or a run was collapsed.<br>- `re.c` needs no change.<br>- Flip the two `.t` rows. |
| libmodsecurity v3 | GHSA-rgrg-m6jp-jjcg (`cmdLine`, `compressWhitespace`, fixed in 3.0.19); the rest over-reports, no advisory | `src/actions/transformations/`:<br>- Length-based, so under-reports: `cmd_line.cc:68` (case-only lowercasing) and `compress_whitespace.cc:42` (a single TAB→space).<br>- `true` for any non-empty input: `hex_decode.cc:38` and `parity_zero_7bit.cc:29` (ASCII input is unchanged).<br>- `rule_with_actions.cc:336` adds a stage only when `transform()` returns true, so the misses above remove the final stage. | - `CmdLine` and `CompressWhitespace`: set `changed` per rewritten byte, as `LowerCase::convert` does (`lower_case.h:32`).<br>- `HexDecode`: changed when the output differs.<br>- `ParityZero7bit`: changed when any byte had bit 7 set.<br>- `executeTransformations` needs no change. |
| Coraza | GHSA-wg8m-wxc5-83f4 (`htmlEntityDecode`, fixed in v3.9.0), GHSA-q2jg-g3f5-w2fg (`removeWhitespace`, fixed in v3.8.2), issue #1910 (`hexDecode`, fixed in v3.9.0); the over-reporting rows have no advisory, and `urlDecode` on an invalid `%` still over-reports in v3.9.0 | `internal/transformations/`:<br>- Under-reports: `html_entity_decode.go:12` (GHSA-wg8m: changes are detected by length), `hex_decode.go:15` (invalid or odd input → `""`, `changed=false`), and `remove_whitespace.go:12` (`strings.Map` turns every byte that isn't valid UTF-8, such as a lone 0xA0 or a Latin-1 `é`, into U+FFFD without reporting a change; GHSA-q2jg-g3f5-w2fg covers the 0xA0 output, not the flag).<br>- Over-reports: `url_decode.go:14` (any `%` or `+`, so `%`, `%0`, `%zz` and `%0g` report a change and come back unchanged), and `base64decode.go:36`, `base64decodeext.go`, `base64encode.go:13`, `hex_encode.go:10` and `hex_decode.go:18` (true on `""`).<br>- `internal/corazawaf/rule.go:741` adds a stage only when `changed` is true. | - Fix each function to report `output != input`.<br>- In the harness, check `ret` for every transformation, not just the two `normalisePath` variants (`transformations_test.go:67`).<br>- `rule.go` needs no change. |
| seclang-spec | — | - The adapters don't check `ret` for transformations (above).<br>- The Lean model builds a stage after every transformation (`formal/SecLang/Semantics.lean:326`) and applies the actions once per rule match (`:339`). | - **v2 adapter:** pass `-r str(c.ret)` for `tfn` cases too.<br>- **Coraza and v3 adapters:** add `SecRule REQUEST_BODY "@unconditionalMatch" "id:3,phase:2,pass,nolog,multiMatch,t:none,t:<name>,setvar:tx.n=+1"`, read `tx.n` from a log line, and expect `1 + ret`. This observes the flag through its only effect, using rule language alone. That check alone would have caught every engine row above.<br>- **Lean model:** keep only the stages whose transformation changed the value, and apply `setvar` once per match. |

## Decision

1. **A transformation changed the value exactly when its bytes changed, and `multiMatch`
   tests every changed stage.**
   - **Terms.** For one selected value and the rule's transformation list (after `t:none`,
     07-transformations), *stage 0* is the value before any transformation, and *stage k*
     is the output of the k-th transformation, applied to stage k−1. An *evaluation* is one
     run of the operator on one stage.
   - **Changed.** Transformation k *changed* the value when stage k differs from stage k−1
     as a byte string: a different length, or the same length with any byte different.
     - Every transformation, Core and Extended, MUST report changed exactly this way.
     - A transformation that leaves the bytes as they are MUST report no change, even if it
       rewrote them in place. An empty input with an empty output is never a change.
     - Unit cases record this flag as `ret`, and adapters MUST check it.
   - **Without `multiMatch`**, the operator is evaluated once per value, on the last stage.
   - **With `multiMatch`**, the operator MUST be evaluated on stage 0 and on every stage
     whose transformation changed the value, in list order, and on no other stage.
     - With an empty list, that is one evaluation.
     - A stage equal to an earlier, non-adjacent stage (`A` → `B` → `A`) is evaluated
       again.
     - So the last stage is always among the evaluations: a `multiMatch` rule MUST NOT
       evaluate fewer stages than the same rule without it.
   - **Counting.** A match is one value whose evaluation matched, or, under `multiMatch`,
     one evaluation that matched. For each match:
     - `MATCHED_VAR` and `MATCHED_VAR_NAME` come from it (ADR-0030 amendment);
     - `capture` takes its values from it;
     - `setvar` runs once. So a rule that matches two arguments applies its `setvar` actions
       twice, and a value that matches at n stages applies them n times.
     - A negated operator is negated per evaluation (ADR-0030 amendment).
   - **Spec text.**
     - In `08-actions.md#multimatch`, "again after each transformation in the `t:` list"
       becomes "again after each transformation that changed the value
       (`07-transformations.md`, Changed)".
     - The 07 intro gets the definition above.
     - `08-actions.md#setvar` gets the counting rule.

## Options considered

What "changed" means:

- **Chosen: the output bytes differ from the input.**
  - **Pro:** one definition for every transformation, present and future, and it can be
    tested without knowing what the transformation does. The test corpus already uses it.
  - **Pro:** with an exact flag, `multiMatch` never tests less than the plain rule, and
    never tests the same bytes twice in a row.
  - **Con:** every engine must fix some transformations (Context), and anomaly scores
    change on some inputs (Consequences).
  - **Con:** for in-place transformations, tracking per byte costs a compare in the loop.
    Comparing against a copy is not needed.
- **Per-transformation definitions ("it did some work")** (status quo): this is how each
  engine ended up with its own answer.
- **The length differs** (v3 `cmdLine` and `compressWhitespace`, Coraza `htmlEntityDecode`,
  several v2 decoders): it misses every same-length rewrite, such as case folding, a
  whitespace byte replaced by a space, or a parity bit cleared (GHSA-wg8m).
- **Always changed / evaluate after every transformation** (the literal 08-actions text, and
  the Lean model): it repeats stages whenever a transformation is a no-op, so scores go up
  further. This is v2 `cmdLine` applied to everything: `../etc/passwd` would score 20
  everywhere.

Which stages `multiMatch` tests:

- **Chosen: stage 0, then each changed stage.** What all three engines already do.
- **Each distinct value once** (drop any stage equal to an earlier one, not just the
  previous one): this stops `A` → `B` → `A` from counting twice. No engine does it, and it
  needs a set per value. Not now; it can be added later without breaking the invariant.
- **Also always evaluate the last stage, whatever the flag says** (a safety net in the
  engine): it would close the gap even with a wrong flag. But with an exact flag it changes
  nothing, and with an over-reporting flag it doubles the last stage. Not normative; an
  engine may assert it in debug builds.

How matches count:

- **Chosen: once per matching value, and under `multiMatch` once per matching
  evaluation.** What all three engines do. CRS's thresholds were tuned against it (942100
  already scores 10 on `1%27 or 1=1-- -` in every engine).
- **Once per value under `multiMatch` too** (`setvar` runs once if any evaluation of a
  value matched): no score inflation, and it matches the rule author's intent for most
  `multiMatch` rules. But every engine would have to change, and CRS scores would drop on
  inputs that match at several stages. Open for the CRS team; it is independent of the
  flag.
- **Once per rule match** (the Lean model today): a rule matching five arguments would add
  the score once. No engine does it, and CRS scoring relies on the opposite.
- Open, not covered here: how often other per-match actions (`setenv`, `ctl`, `initcol`,
  `exec`, `log`) run. v3 runs only `setvar` per match (`rule_with_actions.cc:205`) and the
  rest once after the full match, while v2 and Coraza run every non-disruptive action per
  match. Same question with or without `multiMatch`.

## Consequences

- **v2:** CRS anomaly scores *drop* on inputs where 930110 matches the final value
  (`../etc/passwd`: 20 → 15). `multiMatch` with `compressWhitespace` now catches a single
  TAB.
- **v3:** CRS scores *rise* where `cmdLine` only changes case (`../ETC/passwd`: 15 → 20).
  `multiMatch` with `cmdLine` or `compressWhitespace` now tests the final value.
  `parityZero7bit` and `hexDecode` stop repeating a stage.
- **Coraza:** `multiMatch` with `hexDecode` or `removeWhitespace` now tests the final
  value. `urlDecode` stops repeating a stage on an invalid `%`. Empty input stops counting
  as a change. CRS scores don't change on the measured inputs.
- After the fix, the three engines give the same CRS score on every measured input except
  `eval%2528x)`, which depends on the `base64Decode` divergence.
- **seclang-spec:** the Lean model drops unchanged stages and applies `setvar` per match
  (this ADR's PR); the adapters are to check `ret` (Tests).
- **For rule authors:** a `multiMatch` rule never misses what the same rule without
  `multiMatch` catches. A value matching at n stages still counts n times; that is now
  stated, not incidental.
- **Status of the fixes:** the under-reporting rows, a bypass class (a `multiMatch` site
  rule misses its own final value), are fixed in mod_security2 2.9.17 (`compressWhitespace`),
  libmodsecurity3 3.0.19 (`cmdLine`, `compressWhitespace`), Coraza v3.8.2
  (`removeWhitespace`) and Coraza v3.9.0 (`htmlEntityDecode`, `hexDecode`). The
  over-reporting rows are false positives only and remain open in every engine.

## Tests

- `tests/engine/actions/multimatch-final-stage.yaml`: the `cmdLine` and `compressWhitespace`
  pairs measured under Context. Each `multiMatch` rule MUST trigger whenever its plain twin
  does.
- `tests/engine/actions/multimatch-hexdecode.yaml` (Extended): an `A` → `B` → `A` list
  (`@rx .` with `multiMatch,t:none,t:hexEncode,t:hexDecode` on `abc` runs `setvar` 3
  times: stages `abc`, `616263`, `abc`). No adapter declares `hexDecode`, so today only the
  Lean model runs it; the `hexDecode` pair of Context has no profile for the same reason.
- `tests/engine/actions/multimatch-counting.yaml`: `setvar:tx.a=+1` with
  `multiMatch,t:none,t:cmdLine` and `@contains ..`: `../etc/passwd` gives 1,
  `../ETC/passwd` gives 2 and `..\"/etc` gives 2; without `multiMatch`, a rule over
  `ARGS_GET` that matches two arguments gives 2.

The `htmlEntityDecode` case of GHSA-wg8m-wxc5-83f4 needs a non-ASCII named entity
(`&nGt;`), which ADR-0031 leaves out of Core, so it has no Core profile.

Not done yet, and not required by this ADR's Divergence tests: the adapters checking `ret`
for transformation unit cases (`adapters/modsecurity2/v2_unit.py` passing `-r` to
`msc_test`; the Coraza and v3 adapters adding a `multiMatch` counting rule to each `tfn`
case and expecting `tx.n == 1 + ret`), and the unit rows that pin the over-reporting cases
(`hexDecode`, `base64Decode`, `base64DecodeExt`, `base64Encode` and `hexEncode` on `""`;
`urlDecode` on `%zz`, `%` and `%0g`; `parityZero7bit` on `abc`), each `ret` 0.

`formal/SecLang/Semantics.lean` (`runRule`) keeps only the stages whose transformation
changed the value, and applies `setvar` once per match.

## References

- `07-transformations.md#core-transformations`, `08-actions.md#multimatch`,
  `08-actions.md#setvar`, ADR-0030 and its `multiMatch` amendment, `tests/README.md`,
  `tools/import_sts.py`, `formal/SecLang/Semantics.lean`
- ModSecurity advisory GHSA-rgrg-m6jp-jjcg
- Coraza advisories GHSA-wg8m-wxc5-83f4 and GHSA-q2jg-g3f5-w2fg; Coraza issue #1910 and
  PR #1914
