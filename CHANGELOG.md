## 7.0.5 - 2026-12-12
- Rebuilt with Emscripten 7.0.5

## 7.0.4 - 2026-12-08
- Rebuilt with Emscripten 7.0.4

## 7.0.2 - 2026-12-06
- Rebuilt with Emscripten 7.0.2

## 7.0.1 - 2026-11-21
- Rebuilt with Emscripten 7.0.1

## 7.0.0 - 2026-11-07
- Rebuilt with Emscripten 7.0.0

## 6.0.13 - 2026-10-20
- Rebuilt with Emscripten 6.0.13

## 6.0.12 - 2026-10-10
- Rebuilt with Emscripten 6.0.12

## 6.0.11 - 2026-10-07
- Rebuilt with Emscripten 6.0.11

## 6.0.10 - 2026-09-22
- Rebuilt with Emscripten 6.0.10
- Replaced the deprecated WASM=0 emcc setting with SINGLE_FILE=1

## 6.0.9 - 2026-09-01
- Rebuilt with Emscripten 6.0.9

## 6.0.8 - 2026-08-21
- Rebuilt with Emscripten 6.0.8

## 6.0.0 - 2026-06-15
- The version number now tracks the Emscripten version used to build the library
- Rebuilt with Emscripten 6.0.0
- The minimum supported browser versions were raised (Chrome 85, Firefox 79, Safari 14.1)

## 0.5.1 - 2025-05-24
- Added empty `idbfs.wasm` file to avoid errors with JS bundlers (#1)

## 0.5.0 - 2025-04-21
- Rebuilt with Emscripten 4.0.7
- `idbfs.js` is no longer built with `USE_ES6_IMPORT_META=0`, which was removed in Emscripten 4.0.4

## 0.4.0 - 2025-01-20
- Rebuilt with Emscripten 4.0.1

## 0.3.0 - 2024-11-28
- Rebuilt with Emscripten 3.1.72

## 0.2.0 - 2024-04-15
- Generate TypeScript definitions using Emscripten's `--emit-tsd` option
- Removed usage of `import.meta` which was problematic with bundlers

## 0.1.0 - 2023-09-30
- Initial release
