[Home](Home) / [English](English)

[JP (Original)](JP_Package)

# For package creators

## Supports

Group.ini-lua works with the following themes

- Group.ini
  - WAIEI
  - WAIEI2
  - WAIEI CitMin
- Group.lua
  - WAIEI CitMin

There are themes other than the WAIEI series that support Group.ini-lua.

----

## How to create Group.ini-lua

### Group.ini
![image](https://github.com/user-attachments/assets/f3a59427-047b-45f5-96ae-aba342335f85)

Create a file named `group.ini` in the group folder and define each parameter.
```
// If you write it this way, it will be recognized as a comment
#NAME:表示名;
#METERTYPE:DDR X;
#MENUCOLOR:1,1,1,1:1,0,0,1|songA;
```

### Group.lua
![image](https://github.com/user-attachments/assets/8220ee15-f761-43e1-8d8d-2a4cc113b546)

Create a file named `group.lua` in the group folder and define the Lua code to return the table type.
```Lua
-- コメントはこのように書きます
return {
  Name = '表示名',
  MeterType = 'DDR X',
  MenuColor = {
    {
      Default = color('1,1,1,1'),
      Boss = color('1,0,0,1'),
    },
    Boss = {'songA'},
  },
}
```

If both `group.ini` and `group.lua` exist, `group.lua` takes precedence.

----

## Name

Define group folder names. It can display multibyte characters such as Japanese.

`group.ini`
```
#NAME:表示名;
```

`group.lua`
```
Name = '表示名'
```

[More Details](EN_Package_Name)

----

## GroupColor

Sets the color of the group.

`group.ini`
```
#GROUPCOLOR:0,0,1.0,1.0;
```

`group.lua`
```
GroupColor = Color('Blue')
```

[More Details](EN_Package_GroupColor)

----

## Url

パッケージの配信先などのURLを定義します。

`group.ini`
```
#URL:https://sm.waiei.net/;
```

`group.lua`
```
Url = 'https://sm.waiei.net/'
```

[More Details](EN_Package_Url)

----

## Comment

パッケージの紹介文などのコメントを定義します。

`group.ini`
```
#COMMENT:パッケージの紹介コメントです。;
```

`group.lua`
```
Comment = 'パッケージの紹介コメントです。'
```

[More Details](EN_Package_Comment)

----

## Series

同シリーズのグループを指定した順序でソートできるように定義します。

`group.ini`
```
#SERIES:1:groupZ:groupY:groupX;
```

`group.lua`
```
Series = {
  Version = 1,
  List = {
    'groupZ',
    'groupY',
    'groupX',
  }
}
```

[More Details](EN_Package_Series)

----

## SortList

グループ内楽曲の表示順序・デフォルトの非表示を定義します。

`group.ini`
```
#SORTLIST_FRONT:songC:songA:songB;
#SORTLIST_REAR:bossSong;
#SORTLIST_HIDDEN:secretSong;
```

`group.lua`
```
SortList = {
  Front = {
    'songC',
    'songA',
    'songB',
  },
  Rear = {
    'bossSong',
  },
  Hidden = {
    'secretSong',
  },
},
```

[More Details](EN_Package_SortList)

----

## OriginalName

グループフォルダの本来の名称を定義します。このパラメータは曲フォルダだけ別のグループに移動させても正しいフォルダにあるように認識させることを目的としたパラメータです。

- このパラメータは曲単位で設定可能です。

`group.ini`
```
#ORIGINALNAME:org_folder_name;
```

`group.lua`
```
OriginalName = 'org_folder_name'
```

[More Details](EN_Package_OriginalName)

----

## MenuColor

選曲画面などで表示される楽曲のカラーを設定します。曲名テキストやフレーム枠など、色が付く箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。

`group.ini`
```
#MENUCOLOR:1,1,0,1;
```

`group.lua`
```
MenuColor = color('#ffff00ff')
```

[More Details](EN_Package_MenuColor)

----

## MeterType

選曲画面などで表示される楽曲の難易度尺度を設定します。設定したことによって変動する箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。

`group.ini`
```
#METERTYPE:DDR X;
```

`group.lua`
```
MeterType = 'DDR X'
```

[More Details](EN_Package_MeterType)

----

## LyricType

歌詞の表示表現方法を設定します。設定したことによって変動する箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。
- このパラメータは将来的にGroup.ini-luaの標準パラメータから削除予定です。

`group.ini`
```
#LYRICTYPE:Old;
```

`group.lua`
```
LyricType = 'Old'
```

[More Details](EN_Package_LyricType)

----

## ReceptorPosition

レセプター（ステップゾーン）の位置を設定します。

- このパラメータは曲単位で設定可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。

`group.ini`
```
#RECEPTORPOSITION:StepMania3|songA|songB:StepMania5|songC;
```

`group.lua`
```
ReceptorPosition = {
  StepMania3 = {'songA', 'songB'},
  StepMania5 = {'songC'},
}
```

[More Details](EN_Package_ReceptorPosition)

----

## Stage

ゲーム中背景に表示するダンスステージを定義します。

- このパラメータは曲単位で設定可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。

`group.ini`
```
#STAGE:(YA) TATAMI;
```

`group.lua`
```
Stage = '(YA) TATAMI'
```

[More Details](EN_Package_Stage)

----

## Folder

ボスフォルダや、特定の楽曲だけプレイ可能なフォルダを定義します。

- WAIEI2以前で実装していたEXFolder機能に置き換わるパラメータです。
- 2025年1月現在は未実装です。優先的に実装予定です。