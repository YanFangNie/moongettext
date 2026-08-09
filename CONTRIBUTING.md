# Contributing to moongettext

Install a current stable MoonBit toolchain, clone the repository, and run the
commands in [docs/verification.md](docs/verification.md).

## Change guidelines

1. Keep public catalog, PO, MO, and plural-rule types in the root package.
2. Preserve deterministic PO and MO output unless a documented compatibility
   correction requires a change.
3. Add malformed-input tests for parsers and round-trip tests for writers.
4. Keep file IO in the native CLI; library behavior must remain portable.
5. Use only original fixtures or record the source and compatible license.
6. Update the compatibility matrix and changelog when behavior changes.

Before opening a pull request, review generated `pkg.generated.mbti` changes and
make sure `git diff --exit-code` succeeds after all verification commands.

Prefer small, meaningful commits. Do not use empty commits or artificial splits
to increase the commit count.
