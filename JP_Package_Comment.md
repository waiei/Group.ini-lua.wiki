[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# Comment：パッケージのコメントを定義

サポートテーマ: `なし`

パッケージの紹介コメントなど、任意のテキストを記載することができます。 <br>
設定したコメントをどのように利用するかはテーマの実装次第となります。

- このパラメータはグループで1つ定義します。

## 基本

Group.iniではCommentキーに対してテキストを指定してください。`|`で改行します。

`Group.ini`
```Plain Text
#COMMENT:パッケージの紹介コメントです。|改行は縦線で区切ります。;
```

Group.luaではCommentキーに対してテキストを指定してください。Luaの文字列なので`\n`で改行します。

`Group.lua`
```Lua
return {
    Comment = 'パッケージの紹介コメントです。\n改行は制御文字で行います。',
}
```