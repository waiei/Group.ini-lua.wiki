[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# Url：パッケージのURLを定義

サポートテーマ: `なし`

パッケージ配布先や紹介ページなど、専用のウェブサイトがある場合URLを記載することができます。 <br>
設定したURLをどのように利用するかはテーマの実装次第となります。

- このパラメータはグループで1つ定義します。
- このパラメータは複数行に分けて記載することはできません。

## 基本

Urlキーに対してURLを指定してください。 

`Group.ini`
```Plain Text
#URL:https://github.com/waiei/Group.ini-lua/;
```

Urlキーに対してURLを文字列で指定してください。 

`Group.lua`
```Lua
return {
    Url = 'https://github.com/waiei/Group.ini-lua/',
}
```