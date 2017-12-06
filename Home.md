[:us:](https://github.com/ryotako/igor-glob/blob/master/README.md) :jp:

# igor-glob

Glob関数は与えられたパターンにマッチするオブジェクトのパス名一覧をテキストウェーブとして返します．
ここで「オブジェクト」とは，ウェーブ，グローバル数値変数，グローバル文字列変数，データフォルダです．

- `*` は `:` を除く任意の文字列にマッチします
- `**` は `:` を含む任意の文字列にマッチします 

## 例

* root (現在のフォルダ)
  * folder1
    * subfolder1
      * V_flag
    * subfolder2
  * folder2
    * subfolder1
    * subfolder2

```
glob("root:folder*") //-> {"root:folder1", "root:folder2"}
glob("root:**1") //-> {"root:folder1", "root:folder1:subfolder1", "root:folder2:subfolder1"}
glob(":**:V_flag") // -> {":folder1:subfolder1:V_flag"}
```

## Test
この関数は[igor-unit-testing-framework](https://github.com/t-b/igor-unit-testing-framework)を用いてテストされています．
