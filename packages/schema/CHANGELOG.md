# @edv4h/alter-ego-schema

## 0.1.1

### Patch Changes

- a7b9721: `exports` に `default` 条件を足した。CommonJS として動くアプリ（`"type": "module"` の無いパッケージを tsx で動かす場合など）から `require` しても、`ERR_PACKAGE_PATH_NOT_EXPORTED` にならず ESM のまま読み込める（Node.js の require(esm)）。

## 0.1.0

- 最初の公開
