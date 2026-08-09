# Architecture

`moongettext` is a single public MoonBit package with native adapters in
`cmd/main` and a portable example in `examples/basic`.

## Data flow

1. The PO lexer/parser builds typed entries, comments, headers, and source
   references.
2. Validation checks catalog structure before compilation or runtime use.
3. The PO writer emits deterministic semantic output; `merge_template` updates
   an existing translation from a POT-style template by exact keys.
4. The MO writer creates revision 0 binaries and the bounds-checked MO reader
   reconstructs their message tables.
5. `Catalog` indexes messages and applies context, plural rules, fuzzy/obsolete
   filtering, and explicit fallback catalogs.
6. The native CLI handles files for validate, normalize, compile, and inspect;
   the root package contains the reusable behavior.

The root package is checked on wasm, wasm-gc, JavaScript, and native. File IO
and process exit behavior stay in the native CLI.

## Boundaries

The project consumes PO/POT and MO data. It does not extract messages from
MoonBit source, manage multiple gettext domains, preserve original whitespace,
or claim compatibility with every historical MO extension. Version 0.1.x
supports UTF-8 catalogs and MO revision 0; the complete boundary is recorded in
[compatibility.md](compatibility.md).

## Maintenance

Parser or writer changes require focused malformed-input and round-trip tests.
Fixtures must be original or carry documented redistribution rights. A broader
GNU gettext interoperability matrix is tracked as post-0.1.1 work.
