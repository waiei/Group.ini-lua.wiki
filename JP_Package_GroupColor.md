[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# GroupColor：グループの色を設定

サポートテーマ: `WAIEI CitMin`

グループの色を定義します。<br>
定義したことによりどのような挙動となるかはテーマの実装次第です。<br>
この機能は[SN3](https://github.com/MidflightDigital/ddrsn3-theme)のテーマで追加されたパラメータです。 

- このパラメータはグループで1つ定義します。

## 基本

Group.iniではGroupColorキーに対して色を設定してください。  
値に記述できるのは0～1の値4つをコンマで区切った値です。

`Group.ini`
```Plain Text
#GROUPCOLOR:1.0,0.5,0.0,1.0;
```

Group.luaではGroupColorキーに対して色を指定してください。  
color型、文字列どちらでも設定可能です。

`Group.lua`
```Lua
return {
    GroupColor = Color('Orange'),
}
```

```Lua
return {
    GroupColor = '1.0, 0.5, 0.0, 1.0',
}
```

## 結果

![image](https://github.com/user-attachments/assets/7ba19978-4479-4025-bdb7-a7eb932c1ebe)