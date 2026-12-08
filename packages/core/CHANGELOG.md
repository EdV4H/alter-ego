# @edv4h/alter-ego-core

## 0.2.1

### Patch Changes

- a7b9721: `exports` に `default` 条件を足した。CommonJS として動くアプリ（`"type": "module"` の無いパッケージを tsx で動かす場合など）から `require` しても、`ERR_PACKAGE_PATH_NOT_EXPORTED` にならず ESM のまま読み込める（Node.js の require(esm)）。
- Updated dependencies [a7b9721]
  - @edv4h/alter-ego-schema@0.1.1

## 0.2.0

### Minor Changes

- d1a9cfe: `engine.load(input, options?)` を足した。保存した状態を 1 回で差し替え、`state:change` を 1 回だけ出す（ADR-0015）。あわせて、スキーマに沿ったランダムな状態を返す `randomState(schema, options?)` を足した。乱数と Part の選び方を差し替えられる（ADR-0017）。

## 0.1.0

- 最初の公開
