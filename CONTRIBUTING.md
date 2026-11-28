# Contributing to fscss:micros

Thanks for helping improve **fscss:micros** — small, shared FSCSS helpers (`mirror`, `scoped-reset`, `stagger`, `stagger-items`, `alpha`, and related micros).

## What this repo is

- Source of truth: `micros.fscss`
- Consumed as **`fscss:micros`** (registry) or by path/URL
- Requires **FSCSS ≥ 1.2.6** (see `package.json` `engines` / `fscss_version`)
- Optional IDE automation under `xfcmds/`

This is a **micro-helper** library, not a full UI kit. Prefer tiny, composable `@define`s over large multi-purpose blocks.

## Ways to contribute

1. **Bug reports** — helper expands wrong, clashes with common selectors, or breaks on a supported FSCSS version  
2. **Docs** — README examples, edge cases, clearer parameter names  
3. **New micros** — only if the pattern is repeated across real modules and stays under ~15 lines of intent  
4. **xfcmd / package metadata** — `libck` / `libon` enable scripts, `package.json` helper lists  

## Before you open a PR

- [ ] Reproduce against current `main` and FSCSS **1.2.6+** (CLI or [IDE](https://fscss.devtem.org/ide))
- [ ] Keep the public API stable unless the PR is an intentional breaking change  
- [ ] Prefer **parameters + `@use`** over hard-coded selectors  
- [ ] Avoid internal `@arr` names that collide when the helper is called twice in one sheet (see `mirror` / parameterized index arrays)  
- [ ] Add a minimal usage snippet to the README when you add a helper  
- [ ] Do not hand-edit generated CSS; this package is FSCSS-source-first  

## Local workflow

```bash
# clone
git clone https://github.com/fscss-ttr/micros.fscss.git
cd micros.fscss

# optional: compile a smoke file with the FSCSS CLI
# npm install -g fscss@latest
# echo '@import((mirror) from "./micros.fscss")' > /tmp/t.fscss
# fscss /tmp/t.fscss /tmp/t.css
```

In the [FSCSS Browser IDE](https://fscss.devtem.org/ide):

```text
libck micros
# or import by path / registry name fscss:micros
```

## Helper design rules

| Do | Don’t |
|----|--------|
| One job per `@define` | Kitchen-sink “utils” blocks |
| Defaults on parameters | Magic numbers with no override |
| Document selector vs value params | Assume a global class name |
| Safe to call twice in one stylesheet | Fixed internal array names that redeclare |
| Match existing naming (`mirror`, `stagger`, …) | Shadow core FSCSS syntax |

**Suggested shape for a new micro:**

```fscss
@define my-helper(arg:default){`
  /* expand to plain CSS; use @use(arg) */
`}
```

If the helper needs an index array, take the array **name** as a parameter (same idea as `mirror`) instead of a private global `__tmp` array.

## Pull requests

1. Fork + branch from `main` (`feat/…`, `fix/…`, `docs/…`)  
2. Keep PRs focused — one helper or one fix per PR when possible  
3. Describe: problem, approach, FSCSS version tested, example call  
4. Maintainers may ask for renames or splits to protect the “micro” scope  

## Reporting issues

Include:

- FSCSS version (`fscss --version` or IDE compiler version)  
- Minimal `.fscss` snippet  
- Expected vs actual CSS (or error / warning text)  
- CLI, IDE, runtime, or Python wrapper  

## Code of conduct

Participation is governed by [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## Security

See [SECURITY.md](./SECURITY.md). Do not file security issues in public tickets if they could harm users; follow the security policy first.

## License

By contributing, you agree your contributions are licensed under the same **MIT** license as this repository.


