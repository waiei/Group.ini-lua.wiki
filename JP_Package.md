# パッケージ製作者向け資料

## サポート状況

Group.ini-luaは次のテーマでサポートしています。

- Group.ini
  - WAIEI
  - WAIEI2
  - WAIEI CitMin
- Group.lua
  - WAIEI CitMin

## Group.ini-luaファイルの作成方法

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

## OriginalName

グループフォルダの本来の名称を定義します。このパラメータは曲フォルダだけ別のグループに移動させても正しいフォルダにあるように認識させることを目的としたパラメータです。

`grouop.ini`
```
#ORIGINALNAME:org_folder_name;
```

`grouop.lua`
```
OriginalName = 'org_folder_name'
```

[詳細ドキュメント](JP_Package_OriginalName)

## MenuColor

## MeterType

## LyricType

## Sort

## Folder

未実装です。将来的に実装予定です。