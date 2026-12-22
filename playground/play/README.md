# playground/play

The JavaScript here is copied from the language guide, not edited here: it is
[nixpt/crush-language-guide](https://github.com/nixpt/crush-language-guide)'s
`src/play/` at commit `f2f8691` (2026-10-30), the runtime behind the guide's Run
buttons. `pkg/` is built from crush-ast for this site and may be newer than the
guide's copy.

- `pkg/` — the crush-web browser build from crush-ast `53807f6f` (v0.15.5), with
  `polyglot-javascript` and `polyglot-python`. How it was built, its size and
  sha256: `pkg/PROVENANCE.md`.
- `worker.js` — runs each program as a crush-web `Session` (granted capabilities,
  `io.read`, granted `@javascript` / `@python` blocks). The playground starts it
  inside a sandboxed iframe with no network (`../playground.js`).
- `guest-js.js` (with `node-inspect.js`) and `guest-py.js` — run a granted
  `@javascript` block, and a granted `@python` block in Pyodide.
- `pyodide.json` — the Pyodide release (and each file's sha256) the page
  downloads the first time a run grants `@python`.

To refresh the JavaScript, copy the guide's `src/play/` again and update the
commit here. To refresh `pkg/`, follow `pkg/PROVENANCE.md`. Either way, update
the runtime line in `../index.html`'s footer and run every playground program
through the build with and without the grants it asks for.
