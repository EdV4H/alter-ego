---
"@edv4h/alter-ego-core": patch
"@edv4h/alter-ego-schema": patch
"@edv4h/alter-ego-perceive": patch
"@edv4h/alter-ego-react": patch
"@edv4h/alter-ego-plugin-loader-http": patch
"@edv4h/alter-ego-plugin-renderer-svg": patch
---

`exports` に `default` 条件を足した。CommonJS として動くアプリ（`"type": "module"` の無いパッケージを tsx で動かす場合など）から `require` しても、`ERR_PACKAGE_PATH_NOT_EXPORTED` にならず ESM のまま読み込める（Node.js の require(esm)）。
