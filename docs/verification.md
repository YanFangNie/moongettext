# Verification record

Version 0.1.1 is verified with:

```text
moon 0.1.20260803
moonc 0.10.6
```

Run from the repository root:

```text
moon fmt --check
moon info --target all
git diff --exit-code
moon check --target all --deny-warn --warn-list +73
moon test --target all --deny-warn --warn-list +73
moon build --target native
moon run examples/basic
moon run cmd/main -- validate examples/fr.po
moon run cmd/main -- compile examples/fr.po _build/ci-fr.mo
moon run cmd/main -- inspect _build/ci-fr.mo
moon package --frozen
git diff --exit-code
```

The suite contains 63 tests. CI executes them on wasm, wasm-gc, JavaScript, and
native, for 252 backend test executions. The example and CLI commands cover a
PO-to-MO-to-runtime workflow and validate the bundled original fixture.

The authoritative automated record is the
[GitHub Actions workflow](https://github.com/YanFangNie/moongettext/actions/workflows/ci.yml).
Published packages are listed under
[`YanFangNie/moongettext`](https://mooncakes.io/docs/#/YanFangNie/moongettext).
