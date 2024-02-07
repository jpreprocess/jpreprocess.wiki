
(English follows)

# v0.7 マイグレーションガイド

[v0.6からv0.7まで](https://github.com/jpreprocess/jpreprocess/compare/v0.6.3...v0.7.0)で，
いくつかの破壊的変更が行われています．

[#222](https://github.com/jpreprocess/jpreprocess/pull/222)

- `WordDictionaryConfig`を削除しました（`DefaultFetcher`に名前を変更し，機能も大きく変わっています）
- `DictionaryStore`トレイトの`serlializer_hint`関数を削除しました
- `JPreprocess`に型変数`F`を追加しました
- 非推奨となっていた`JPreprocess::new`関数を削除しました

[#219](https://github.com/jpreprocess/jpreprocess/pull/222)

- jpcommonの出力インターフェースを`Vec<String>`から`Vec<jlabel::Label>`に変更しました

## 型変数`F`の追加

今回，`JPreprocess`に型変数`F`が追加されています．
`F`は，`DictionaryFetcher`を実装する構造体を受け付けます．

v0.7に移行するには，`F`に`DefaultFetcher`を指定してください．

```diff
struct TextProcessor{
-  jpreprocess: jpreprocess::JPreprocess,
+  jpreprocess: jpreprocess::JPreprocess<jpreprocess::DefaultFetcher>,
  // ...
}
```

v0.6以前`JPreprocess`で使える`DictionaryFetcher`は`WordDictionaryConfig`だったため，
`F`に指定するのは`DefaultFetcher`でよいはずです．

## `Vec<jlabel::Label>`

`jpcommon`の出力インターフェースが`Vec<String>`から`Vec<jlabel::Label>`に変更されています．
`JPreprocess::make_label`，`JPreprocess::extract_fullcontext`，`njdnodes_to_features`が影響を受けます．

上流で`jlabel`を使わない場合は，次のようなコードで対応してください．

```rust
let fullcontext_label = jpreprocess.extract_fullcontext(&text)?;
let string_labels: Vec<_> = fullcontext_label.iter().map(ToString::to_string).collect();
```

# v0.7 Migration Guide

[From v0.6 to v0.7](https://github.com/jpreprocess/jpreprocess/compare/v0.6.3...v0.7.0),
several breaking changes have been made.

[#222](https://github.com/jpreprocess/jpreprocess/pull/222)

- `WordDictionaryConfig` was removed (in other words: renamed to `DefaultFetcher` and heavily modified)
- `DictionaryStore` no longer has `serlializer_hint` function
- `JPreprocess` struct requires type parameter `F`
- `JPreprocess`'s deprecated `new` function is finally removed

[#219](https://github.com/jpreprocess/jpreprocess/pull/222)

- Changed jpcommon output interface from `Vec<String>` to `Vec<jlabel::Label>`.

## Added `F` type variable

The type variable `F` has been added to `JPreprocess`.
F` accepts a struct that implements `DictionaryFetcher`.

To migrate to v0.7, specify `DefaultFetcher` for `F`.

```diff
struct TextProcessor{
-  jpreprocess: jpreprocess::JPreprocess,
+  jpreprocess: jpreprocess::JPreprocess<jpreprocess::DefaultFetcher>,
  // ...
}
```

Prior to v0.6, the `DictionaryFetcher` available for use with `JPreprocess` was `WordDictionaryConfig`, so `DefaultFetcher` should simply be the one specified for `F`.

## `Vec<jlabel::Label>`

The output interface of `jpcommon` is changed from `Vec<String>` to `Vec<jlabel::Label>`.
`JPreprocess::make_label`, `JPreprocess::extract_fullcontext` and `njdnodes_to_features` are affected.

If you do not use `jlabel` upstream, use the following code.

```rust
let fullcontext_label = jpreprocess.extract_fullcontext(&text)?;
let string_labels: Vec<_> = fullcontext_label.iter().map(ToString::to_string).collect();
```