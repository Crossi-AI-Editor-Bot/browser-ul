# Firefox Ultra-Light (Gecko in WebAssembly)

Upload everything in this folder to the root of your GitHub Pages repo (keep `.nojekyll` and the `wasm/` folder with all 12 `e.*` files).
You can delete the old `wasm/gecko.wasm.zst.*` files.

URL options: `?q=0.25|0.5|0.75` picture quality, `?pool=N` worker threads (default 5), `?jit=1` enable JIT, `?wisp=wss://...`.

Memory limits (what makes it light):
- Engine memory hard cap 1 GB (gecko.js: `maximum` 16384 pages and heap max 1073676288).
- Engine streamed gzip -> compile: no 150 MB buffers in JavaScript.
- Boot-only objects released after start. Adaptive paint loop (30 fps active, ~10 fps static, unchanged frames not uploaded).
