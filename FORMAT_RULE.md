**注意：ここに記載されている内容は草案の段階です。現在のmasterブランチには反映されていない可能性があります**

# Group.luaルール

## 原則

1. 対象グループに対してのみ定義可能
1. どのパラメータも同じ記述の仕方が可能
1. 数値、文字列、色のいずれかを定義することが前提となり、それに応じたデフォルト値が自動で定義される

***

### 1. 対象グループに対してのみ定義可能

group.luaを設置したフォルダの外にある楽曲に対して情報を定義することは許可しない

例）
```
📁group1
　📁song1-A
　📁song1-B
　📄group.lua
📁group2
　📁song2-A
```
この状態でgroup1内に存在するgroup.luaではsong2-Aに対して楽曲カラー等を定義することは出来ない<br>
※テーマによっては動作することもあるが、正しい書き方ではない

OK)
```Lua
return {
    MenuColor = {
        Red = {
            'song1-A',
            'song1-B',
        },
    },
}
```

NG)
```Lua
return {
    MenuColor = {
        Red = {
            '../group2/song2-A',
        },
    },
}
```

***

### 2. どのパラメータも同じ記述の仕方が可能

全てのパラメータは`パラメータ = 値,`で定義する

値をテーブルで定義した場合、グループ内のフォルダ単位で定義することができる<br>
この時、適用する値を定義する要素と、楽曲フォルダを指定する要素に分かれる

#### 定義部分
* 配列で定義する
* キーを指定せず、配列番号[1]で取得できるようにする
* Defaultキーは後の指定部分で定義されなかった楽曲の値となる

#### 指定部分
* 定義部分で定義したものと同じキー名のテーブル
* 原則、楽曲フォルダ名の文字列の配列
* テーブルで定義した場合、[1]に楽曲フォルダ名を定義し、それ以外に自由なキーを定義できる

```Lua
return {
    MenuColor = {
        -- 定義部分
        {
            Default = '1.0, 0.5, 0.1, 1.0',
            Pink    = '1.0, 0.3, 0.8, 1.0',
            Aqua    = '0.3, 0.9, 1.0, 1.0',
        },
        -- 指定部分
        Pink = {
            'song1',
            'song2',
        },
        Aqua = {
            'song3',
            {'song4', ExtraParams = 1},    -- [1]に楽曲フォルダ名
        },
    },
}
```

値にテーブル以外のデータを設定した場合デフォルト値のみが定義されたと判断し、グループ内のすべてのパラメータが同じ値を持つことになる

例）
```Lua
return {
    MenuColor = '0.4, 0.8, 1, 1',
}
```

この場合、下記と同じ扱いになる
```Lua
return {
    MenuColor = {
        {
            Default = '0.4, 0.8, 1, 1',
        },
    },
}
```

通常定義なのかデフォルト値のみの定義なのかは、値がテーブルかどうかで判定される<br>
デフォルト値をテーブルにしたい場合は関数で定義する<br>
※ただし、テーブルをデフォルト値とするパラメータは草案段階では存在しない

例）
```Lua
return {
    MyParameter = function()
        return {1, 2, 3}
    end,
}
```

***

### 3. 数値、文字列、色のいずれかタイプを定義することが前提となり、それに応じたデフォルト値が自動で定義される

定義が省略された場合でも扱える値が、タイプによって定義される

* 数値の場合：`Default = 0`
* 文字列の場合：`Default = ''`
* 色の場合：すべて1.0のデフォルト値と_fallback/Scripts/02 Color.luaで定義されているColorの値
```
Default        = '1.0, 1.0, 1.0, 1.0',
Black          = color("0,0,0,1"),
White          = color("1,1,1,1"),
Red            = color("#ed1c24"),
Blue           = color("#00aeef"),
Green          = color("#39b54a"),
Yellow         = color("#fff200"),
Orange         = color("#f7941d"),
Purple         = color("#92278f"),
Outline        = color("0,0,0,0.5"),
Invisible      = color("1,1,1,0"),
Stealth        = color("0,0,0,0"),
HoloBlue       = color("#33B5E5"),
HoloDarkBlue   = color("#0099CC"),
HoloPurple     = color("#AA66CC"),
HoloDarkPurple = color("#9933CC"),
HoloGreen      = color("#99CC00"),
HoloDarkGreen  = color("#669900"),
HoloOrange     = color("#FFBB33"),
HoloDarkOrange = color("#FF8800"),
HoloRed        = color("#FF4444"),
HoloDarkRed    = color("#CC0000"),
```
* テーブル：`Default = {}`
* その他：`Default = nil`

ただし、このデフォルト値はあくまで汎用パラメータの定義であり、一部パラメータでは追加の定義が存在する

例）SortList
```Lua
{
    Default = 0
    Front   = -1,
    Rear    = 1,
},
```

色パラメータは値取得後、それが文字列の場合color関数を通した値を返却する

例）
```Lua
    -- color('1.0, 0.0, 0.2, 1.0') の値が返却される
    MenuColor = '1.0, 0.0, 0.2, 1.0',
```