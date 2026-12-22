# play/pkg

Generated files. Do not edit by hand.

`crush_web_bg.wasm` and `crush_web.js` are the browser build of the `crush-web`
crate:

- source: [nixpt/crush-ast](https://github.com/nixpt/crush-ast) at commit
  `53807f6ff8b64b5533669cdb57107fa871533466` (2026-12-21, the `v0.15.5` tag,
  which was also `main`). The guide is verified against an older commit
  (v0.13.0), so this build is not the guide's.
- built: 2026-12-22
- features: the defaults (`stdlib`, `panic-hook`) plus **`polyglot-javascript`**
  and **`polyglot-python`**, so a granted `@javascript` / `@python` block gets
  Crush variables in and a typed value out, as with `crush-run --polyglot` (the
  page runs the block with `src/play/guest-js.js` (with `src/play/node-inspect.js`),
  or `src/play/guest-py.js` in Pyodide, `src/play/pyodide.json`; see
  `src/play/worker.js`)
- toolchain: rustc 1.100.0 for `wasm32-unknown-unknown` with crush-web's own
  release profile (`opt-level = "s"`, LTO, one codegen unit, debug info
  stripped), then `wasm-bindgen 0.2.126 --target web --remove-name-section` (the
  version in crush-web's `Cargo.lock`), with local paths remapped, so the file
  names no local directory (cargo still hashes the checkout's location into
  symbol names, so a build from a checkout elsewhere has other hashes; the
  program is the same)
- `Cargo.lock`: at that commit `crates/crush-web/Cargo.lock` still records the
  in-repo crates as 0.15.0, so the build ran with `--offline`, not `--locked`.
  Only those in-repo version numbers changed; every external dependency is the
  locked one.
- no `wasm-opt` pass
- size: `crush_web_bg.wasm` is 7,157,478 bytes (2,302,644 gzipped; 6,869,494 at
  `c1cc21fb`)
- sha256:
  - `crush_web_bg.wasm` `5c9a210438aca86d0ff610aa1f126b15cd2b7f8881c995ac1df742673670fad0`
  - `crush_web.js` `3f4c724d6ff16488d12b9ee2416fe4eb2164ed534eed2dd0817d3776bbcbd3be`
    (byte-identical to the previous build's)

The book serves its own copy: the page fetches these files and hands them to the
worker in its sandboxed iframe, which has no network of its own.

To refresh, with crush-ast checked out at the new commit and `buckets` beside it,
run what the guide's `scripts/build-play-pkg` runs, and copy the two files here:

```sh
cd crush-ast/crates/crush-web
RUSTFLAGS="--remap-path-prefix=<crush-ast>=crush-ast --remap-path-prefix=$CARGO_HOME/registry/src=registry --remap-path-prefix=$(rustc --print sysroot)=rust" \
  cargo build --release --target wasm32-unknown-unknown --features polyglot-javascript,polyglot-python
wasm-bindgen --target web --remove-name-section --out-dir <out> \
  <target>/wasm32-unknown-unknown/release/crush_web.wasm
```

Then update the commit, date, toolchain, size and hashes here, check
`playground.js`'s reading of refusal and error text against the new build, and
run every playground program through it.
