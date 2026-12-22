# ADR-0050: In `cssDecode`, a newline is LF, CR, CRLF or FF

- **Status:** proposed
- **Date:** 2026-11-11
- **Deciders:** @fzipi, @RedXanadu, @M4tteoP, @airween
- **Category:** Divergence

## Context

Prepared under embargo and published once every engine had shipped a fix: ModSecurity
GHSA-r2fc-q8vq-3p5r (mod_security2 2.9.17, libmodsecurity3 3.0.19, published 2026-12-21)
and Coraza PR #1677 (Coraza v3.9.0).

`t:cssDecode` treats only LF as a CSS newline, in two places:

- **After a hex escape**, CRLF is not consumed as one whitespace. `u\72<CR><LF>l(` becomes
  `ur<LF>l(`, while the browser reads `url(`.
- **In a backslash line continuation**, CR, CRLF and FF are kept.

Either way, `@import` or `url(` can be split so that a rule doesn't see it.

What CSS Syntax Level 3 says:

- §3.3 preprocessing turns CRLF, CR and FF into LF before tokenizing.
- §4.3.7: a hex escape consumes one following whitespace, and after preprocessing a CRLF is
  one whitespace.
- §4.3.5: a backslash-newline inside a string is a line continuation. Outside strings,
  `\`+newline is not a valid escape, so the continuation half only matters inside CSS
  strings.

CRS is not affected: in v4.30.0, all 23 `t:cssDecode` uses come after `t:jsDecode`, so the
sequence never reaches it. Only site rules that use `t:cssDecode` without `t:jsDecode`, in
front of an application with a CSS injection point, are affected. The browser side was not
run.

`07-transformations.md#cssdecode` (Core) pinned the bug and never defined "newline":

> One whitespace byte (space, HT, LF, VT, FF or CR) directly after the digits is consumed.
> A backslash followed by a newline is removed […].

### Engines: before and after

Surveyed at v2 `80b71ead`, libmodsecurity v3 `1ebdc390` (`v3/master`) and Coraza
`08aa5114`; fixed versions from the advisory and the Coraza release notes.

| Engine | Advisory / PR | Before | Fixed in |
|---|---|---|---|
| ModSecurity v2 | GHSA-r2fc-q8vq-3p5r | `apache2/msc_util.c` `css_decode_inplace`: after the hex digits, one `isspace` byte is consumed, so CRLF loses only the CR. The continuation branch handles `\n` only. | 2.9.17 |
| libmodsecurity v3 | GHSA-r2fc-q8vq-3p5r | `src/actions/transformations/css_decode.cc`, `css_decode_inplace`: the same two branches. | 3.0.19 |
| Coraza | PR #1677 | `internal/transformations/css_decode.go`: the same. Run: `u\72<CRLF>l(` → `ur\nl(`; `ur\<CRLF>l(` and `ur\<FF>l(` are kept as they are. | v3.9.0 |

The change in each engine: after the hex digits, consume CRLF as one whitespace, and treat
`\` followed by CR, CRLF or FF like `\` + LF. v2 and v3 port the logic of Coraza PR #1677,
so all three engines agree byte for byte.

## Decision

1. **In `cssDecode`, a newline is LF, CR, CRLF or FF.**
   - A newline is LF, CR, CRLF (as a single newline) or FF.
   - One whitespace directly after a hex escape's digits is consumed, and a CRLF counts as one
     whitespace.
   - A backslash followed by a newline is removed together with the newline.
2. Each case MUST get a byte-exact unit row, in the ADR-0003 format, stating the reading of
   the backend it models (CSS).

## Options considered

- Leave the case unspecified: rejected. The spec text pinned the bug.
- **Chosen: the CSS Syntax 3 newline definition, applied in those two places only.**
  - **Pro:** spec-correct and small, and CRS results don't change.
  - **Con:** none known.
- **Status quo:** it lets `url(` and `@import` be split for site rules.
- **Preprocess the whole value** (turn every CR, FF and CRLF into LF before decoding, as the
  CSS spec does): it would change bytes that are not part of any escape, which breaks rules
  that look for a raw CR in the decoded value.

## Consequences

- For ModSecurity: fixed in mod_security2 2.9.17 and libmodsecurity3 3.0.19
  (GHSA-r2fc-q8vq-3p5r).
- For Coraza: fixed in v3.9.0 (PR #1677).
- For CRS: none. In v4.30.0, every `t:cssDecode` comes after `t:jsDecode`.
- For rule authors: `url(` and `@import` can no longer be split with CR, CRLF or FF in
  site rules that use `t:cssDecode` without `t:jsDecode`.
- For this repository: the reference adapters pin engine versions without the fix
  (v2.9.15, v3.0.17, Coraza v3.8.1), so `tests/unit/transformations/cssDecode-newlines.json`
  is a known gap for all three until the pins move.

## Tests

- `tests/unit/transformations/cssDecode-newlines.json` (`u\72<CRLF>l(`, `u\72<CR>l(`,
  `ur\<CRLF>l(`, `ur\<CR>l(` and `ur\<FF>l(`, each decoding to `url(`)

## References

- CSS Syntax Module Level 3, §3.3, §4.3.5 and §4.3.7
- `07-transformations.md#cssdecode`, ADR-0003
- Coraza PR #1677
- ModSecurity advisory GHSA-r2fc-q8vq-3p5r
