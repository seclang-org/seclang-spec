# ADR-0046: Cookie names and values keep the bytes they were sent with

- **Status:** proposed
- **Date:** 2027-01-01
- **Deciders:** @airween, @fzipi, @M4tteoP
- **Category:** Divergence

## Context

`05-variables.md#request_cookies` said that a cookie name and value lose their
surrounding whitespace. The engines do not agree with that text, nor with each other. For
version 0 cookies (`SecCookieFormat 0`, the default):

- ModSecurity v2: removes the bytes that C `isspace()` matches (SP, HTAB, LF, VT, FF, CR)
  at the start of a name, and nothing else (`apache2/msc_parsers.c`, `parse_cookies_v0`,
  v2.9.17). Apache httpd has already removed the whitespace at the end of the field value.
- libmodsecurity v3: the same at the start of a name, and the whitespace after the last
  cookie-pair, which is the end of the field value (`src/transaction.cc`,
  `Transaction::addRequestHeader`, v3.0.19).
- Coraza: removes ASCII control bytes and spaces (0x00–0x20, 0x7F) at both ends of a name
  and of a value (`internal/cookies/cookies.go`, `trimCTLAndSpace`, v3.9.0). It also adds
  further members when they differ: the value with its leading space, the name and value
  with Unicode whitespace trimmed, and, for a pair without `=`, the text as the value of
  an empty name.

So for `Cookie: sid=1; lang =x; b=2`, ModSecurity stores the name `lang ` and Coraza
`lang`. RFC 6265 has no such cookie:

- a cookie name is a `token` (§4.1.1, and §4.2.1 for the `Cookie` header), which is
  visible ASCII (0x21–0x7E) without separators;
- a cookie value is made of `cookie-octet`, which excludes whitespace;
- a user agent removes SP and HTAB around a name and a value when it stores a cookie
  (§5.2), so a browser does not send `lang =x`.

Server-side parsers read such a name in different ways:

- Python's `http.cookies` drops ASCII whitespace around it;
- Django (`django/http/cookie.py`) calls `str.strip()`, which also removes U+001C–U+001F,
  U+0085, U+00A0 and the other Unicode spaces;
- the Node.js `cookie` package (0.7.2, 1.0.2) trims SP and HTAB;
- Go's `net/http` trims SP, HTAB, CR and LF, then drops a name that is not a token;
- PHP turns `lang =x` into `lang_`.

No trimmed set matches all of them.

## Decision

1. A version 0 cookie name and value SHOULD be stored as received. Two things are not part
   of them and are removed:
   - whitespace at the start of a name, where RFC 6265 §4.2.1 puts one SP after each `;`;
   - whitespace at the end of the field value, after the last cookie-pair (RFC 9110 §5.5).
2. An engine that removes more MUST NOT remove anything but ASCII control bytes and spaces
   at the ends of a name or value. Every other byte, such as 0x85, 0xA0 or a UTF-8 encoded
   space, and whitespace inside a name or value, MUST stay in the member. An engine MAY add
   members that hold another reading of the same pair, as long as the member this ADR
   requires is there too. Coraza's trimming and its further members are accepted on these
   terms; they are not recommended to other engines.
3. The engine does not flag a name that is not a token; rules do. This rule flags a name
   with any byte outside 0x21–0x7E, which no token contains (it does not look for
   separators such as `/` or `(`, which are visible ASCII):

   ```
   SecRule REQUEST_COOKIES_NAMES "@rx [^\x21-\x7e]" "id:1000,phase:1,deny,status:400"
   ```

4. A rule that has to select one cookie whatever such bytes surround its name SHOULD use a
   regular-expression selector, such as
   `REQUEST_COOKIES:/^[^\x21-\x7e]*lang[^\x21-\x7e]*$/`. `REQUEST_COOKIES:lang` selects
   the name `lang` only.

## Options considered

- **Keep names and values as received (chosen).** Rules see what the client sent, so the
  malformed name is visible to them, and nothing is lost for a backend that keeps the
  bytes (PHP keeps whitespace around a value, Go a space after `=`). The cost is
  that `REQUEST_COOKIES:lang` does not select `lang `; decision 4 gives the selector.
- **Trim SP and HTAB around names and values.** `REQUEST_COOKIES:lang` then finds
  `lang =x`, but the collections give rule authors false data: a name or value the client
  did not send, with no sign that whitespace was there. It changes what signatures see
  (the blank after a trailing `--`, for example), and it still misses every other byte a
  backend strips.
- **Store the cookie twice, as received and trimmed.** Nothing is lost, but this is false
  data too: the collections hold a cookie that is not in the request, `&REQUEST_COOKIES`
  counts it, a value is inspected and may be scored twice, and an exclusion of
  `REQUEST_COOKIES:lang` covers only one of the two. Coraza does this for Unicode
  whitespace; decision 2 accepts it there because the member with that whitespace is kept as well.
- **Trim names with a wider set** (0x1C–0x1F, 0x85, 0xA0, Unicode spaces): every backend
  strips a different set, so a gap always remains, and a byte set cannot tell 0xA0 as a
  no-break space from 0xA0 as the last byte of a UTF-8 character (`à` is C3 A0).
- **Flag a non-token name in the engine:** needs a new variable in every engine for what
  the rule in decision 3 does today.
- **Require Coraza to keep the bytes too:** not needed. For the bytes it trims, Coraza
  stores the name a trimming backend reads, so a rule that selects the cookie by name
  still finds it.

## Consequences

- For ModSecurity: no change; the text now describes what v2 and v3 do.
- For Coraza: no change. The rule in decision 3 does not fire for ASCII control bytes and
  spaces at the ends of a name, because they are gone before rules run; it fires for any
  other such byte.
- For rule authors: a cookie name can hold whitespace and other non-token bytes. The rule
  in decision 3 flags those outside visible ASCII, and so also names written in non-ASCII
  characters, which are not tokens either.

## Tests

`tests/engine/variables/request-cookies.yaml` checks what every engine has to do: the
selector of decision 4 finds `lang =x`, and the rule of decision 3 flags whitespace inside
a name and a UTF-8 encoded no-break space at its end, but not a plain name after `; `. A
no-break space at the end of a value stays too. Whether the rule of decision 3 flags
`lang =x` depends on decision 2, so no test asserts it.

## References

- RFC 6265 §4.1.1, §4.2.1 and §5.2; RFC 9110 §5.5
- `05-variables.md#request_cookies`, `05-variables.md#request_cookies_names`
- corazawaf/coraza commit `3935575b` (leading space, v3.8.2) and corazawaf/coraza#1919
  (Unicode whitespace, v3.9.0)
- Go `net/http/cookie.go` (`readCookies`), Python `http.cookies`, Django
  `django/http/cookie.py` (`parse_cookie`), Node.js `cookie`
