# パッケージ製作者向け資料

## サポート状況

Group.ini-luaは次のテーマでサポートしています。

- Group.ini
  - WAIEI
  - WAIEI2
  - WAIEI CitMin
- Group.lua
  - WAIEI CitMin

※WAIEIシリーズ以外でもサポートしているテーマは存在します。対応状況がわかり次第追記予定です。

----

## Group.ini-luaの作成方法

### Group.ini
![image](https://github.com/user-attachments/assets/f3a59427-047b-45f5-96ae-aba342335f85)

グループフォルダの中に `group.ini` という名前のファイルを作成して各パラメータを定義してください。
```
// コメントはこのように書きます
#NAME:表示名;
#METERTYPE:DDR X;
#MENUCOLOR:1,1,1,1:1,0,0,1|songA;
```

### Group.lua
![image](https://github.com/user-attachments/assets/8220ee15-f761-43e1-8d8d-2a4cc113b546)

グループフォルダの中に `group.lua` という名前のファイルを作成してテーブルを返却するコードを定義してください。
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

----

## Name

グループフォルダ名を定義します。通常不可能な日本語などのマルチバイト文字を表示することができます。

`grouop.ini`
```
#NAME:表示名;
```

`grouop.lua`
```
Name = '表示名'
```

[詳細ドキュメント](JP_Package_Name)

----

## GroupColor

グループのカラーを設定します。MenuColorが未指定の場合、こちらのカラーが設定されます。

`grouop.ini`
```
#GROUPCOLOR:0,0,1.0,1.0;
```

`grouop.lua`
```
GroupColor = Color('Blue')
```

[詳細ドキュメント](JP_Package_GroupColor)

----

## Url

パッケージの配信先などのURLを定義します。

`grouop.ini`
```
#URL:https://sm.waiei.net/;
```

`grouop.lua`
```
Url = 'https://sm.waiei.net/'
```

[詳細ドキュメント](JP_Package_Url)

----

## Comment

パッケージの配信先などのURLを定義します。

`grouop.ini`
```
#COMMENT:パッケージの紹介コメントです。;
```

`grouop.lua`
```
Comment = 'パッケージの紹介コメントです。'
```

[詳細ドキュメント](JP_Package_Comment)

----

## Series

同シリーズのグループを指定した順序でソートできるように定義します。

`grouop.ini`
```
#SERIES:1:groupZ:groupY:groupX;
```

`grouop.lua`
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

[詳細ドキュメント](JP_Package_Series)

----

## OriginalName

グループフォルダの本来の名称を定義します。このパラメータは曲フォルダだけ別のグループに移動させても正しいフォルダにあるように認識させることを目的としたパラメータです。

- このパラメータは曲単位で設定可能です。

`grouop.ini`
```
#ORIGINALNAME:org_folder_name;
```

`grouop.lua`
```
OriginalName = 'org_folder_name'
```

[詳細ドキュメント](JP_Package_OriginalName)

----

## MenuColor

選曲画面などで表示される楽曲のカラーを設定します。曲名テキストやフレーム枠など、色が付く箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。

`grouop.ini`
```
#MENUCOLOR:1,1,0,1;
```

`grouop.lua`
```
MenuColor = color('#ffff00ff')
```

[詳細ドキュメント](JP_Package_MenuColor)

----

## MeterType

選曲画面などで表示される楽曲の難易度尺度を設定します。設定したことによって変動する箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。

`grouop.ini`
```
#METERTYPE:DDR X;
```

`grouop.lua`
```
MeterType = 'DDR X'
```

[詳細ドキュメント](JP_Package_MeterType)

----

## LyricType

歌詞の表示表現方法を設定します。設定したことによって変動する箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。
- このパラメータは将来的にGroup.ini-luaの標準パラメータから削除予定です。

`grouop.ini`
```
#LYRICTYPE:Old;
```

`grouop.lua`
```
LyricType = 'Old'
```

[詳細ドキュメント](JP_Package_LyricType)

----

## SortList

歌詞の表示表現方法を設定します。設定したことによって変動する箇所はテーマの実装次第です。

- このパラメータは曲単位で設定可能です。

`grouop.ini`
```
#LYRICTYPE:Old;
```

`grouop.lua`
```
LyricType = 'Old'
```

[詳細ドキュメント](JP_Package_LyricType)

----

## ReceptorPosition

レセプター（ステップゾーン）の位置を設定します。

- このパラメータは曲単位で設定可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。

`grouop.ini`
```
#RECEPTORPOSITION:StepMania3|songA|songB:StepMania5|songC;
```

`grouop.lua`
```
ReceptorPosition = {
  StepMania3 = {'songA', 'songB'},
  StepMania5 = {'songC'},
}
```

[詳細ドキュメント](JP_Package_ReceptorPosition)

----

## Stage

ゲーム中背景に表示するダンスステージを定義します。

- このパラメータは曲単位で設定可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。

`grouop.ini`
```
#STAGE:(YA) TATAMI;
```

`grouop.lua`
```
Stage = '(YA) TATAMI'
```

[詳細ドキュメント](JP_Package_Stage)

----

## Folder

ボスフォルダや、特定の楽曲だけプレイ可能なフォルダを定義します。

- WAIEI2以前で実装していたEXFolder機能に置き換わるパラメータです。
- 2025年1月現在は未実装です。優先的に実装予定です。