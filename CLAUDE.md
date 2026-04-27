# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dev dependency (UglifyJS)
npm run build     # Rebuild all modules (runs build.js)
npm run test      # Run full test suite
npm run testn     # Run only spongent tests
```

To run a single test file manually:
```bash
node test/cmac.js   # Replace cmac.js with any test file in test/
```

There is no linter configured.

## Architecture

This library extends [CryptoJS](https://cryptojs.gitbook.io/docs/) with additional cryptographic algorithms. All source modules live in `src/`, are concatenated with their dependencies, and emitted to `build/` as both unminified and minified (`.min.js`) files. The CryptoJS base files are pre-bundled in `lib/`.

**Build pipeline** (`build.js` + `build.json`):
1. `build.json` declares each output module and its source-file dependencies.
2. `build.js` resolves the dependency graph (deduplicating and ordering), concatenates the source files, prepends the MIT header, and minifies via UglifyJS.
3. Both `<name>.js` and `<name>.min.js` are written to `build/`.

**Module dependencies** (from `build.json`):
- `common` → `common-bit-ops`
- `cmac` → `common-bit-ops`, `common`
- `eax` → `common-bit-ops`, `common`, `cmac`
- `siv` → `common-bit-ops`, `common`, `cmac`
- `mode-cfb-b` → `common-bit-ops`
- Everything else (`hkdf`, `blowfish`, `gost-streebog`, `gost28147`, `spongent`, `tea`, `neeva`, `enc-bin`, `random`, `mode-cfb-w`) is standalone.
- `all` bundles every module.

**CryptoJS integration pattern:** Each `src/` module registers itself on the `CryptoJS` global (e.g., `CryptoJS.algo.CMAC`, `CryptoJS.ext.*`). All data is passed as CryptoJS `WordArray` objects. Tests load the compiled `build/*.js` files and the `lib/` dependencies via `eval()` inside Node.js (the library targets browsers; Node support is a workaround).

**Key source modules:**
| File | What it implements |
|---|---|
| `cmac.js` | AES-CMAC (RFC 4493) |
| `siv.js` | AES-SIV authenticated encryption (RFC 5297) |
| `eax.js` | EAX authenticated encryption mode |
| `hkdf.js` | HKDF key derivation (RFC 5869) |
| `blowfish.js` | Blowfish block cipher |
| `gost-streebog.js` | GOST R 34.11-2012 hash |
| `gost28147.js` | GOST 28147-89 block cipher |
| `tea.js` | TEA / XTEA / XXTEA |
| `spongent.js` | Spongent lightweight hash |
| `neeva.js` | Neeva lightweight cipher |
| `common.js` | Shared helpers (XOR, bit doubling) extending `CryptoJS.ext` |
| `common-bit-ops.js` | Low-level bitwise helpers |
| `mode-cfb-b.js` | CFB with configurable bit-segment size |
| `mode-cfb-w.js` | CFB with configurable word-segment size |

After editing any `src/` file, run `npm run build` before running tests, because tests load from `build/`.
