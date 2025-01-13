[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# MenuColor：楽曲カラーを設定する

サポートテーマ: `WAIEI CitMin` `WAIEI2` `WAIEI`

選曲画面で表示される楽曲のカラーを設定します。  
StepMania3.9Plusで実装されていた`#MENUCOLOR`と同等の動作をします。StepMania5では本体が対応していないためOffsetの更新等でSMファイルが更新されると記述が消えてしまいます。

Group.ini/luaに記述することで消えてしまうことを回避でき、さらに全楽曲をひとつのファイルで管理できるようになります。

- このパラメータは楽曲単位で定義が可能です。

## 基本

Group.iniではMenuColorキーに対して色を設定してください。  
値に記述できるのは0～1の値4つをコンマで区切った値です。

`Group.ini`
```Plain Text
#MENUCOLOR:0.0, 1.0, 0.0, 1.0;
```

Group.luaではMenuColorキーに対して色を指定してください。  
color型、文字列どちらでも設定可能です。

`Group.lua`
```Lua
return {
    MenuColor = Color('Green'),
}
```

```Lua
return {
    MenuColor = '0.0, 1.0, 0.0, 1.0',
}
```

## 楽曲ごとに設定

Group.iniでは`:`で定義を区切って複数書くことができます。楽曲フォルダは`|`で区切ります。

`Group.ini`
```Plain Text
#MENUCOLOR:0,1,0,1:0,1,1,1|songB|songC:1,0,0,1|songA;
```
一行で書くこともできますが、非常に見づらいため改行することを推奨します。  
改行することで途中でコメントを入れることもできます。

```Plain Text
#MENUCOLOR:
// Green(Default)
0,1,0,1
:
// Aqua
0,1,1,1
|songB
|songC
:
// Red
1,0,0,1
|songA
;
```

---
Group.luaではキーの無いテーブルを作成し、Defaultキーと任意のキーを作成します。<br>
それぞれのキーに、設定したい色を指定してください。<br>
次に、キーの無いテーブルと同じ階層に先に指定した任意のキーと同じ名前のキーを指定し、対象の楽曲フォルダをリスト化していきます。

`Group.lua`
```Lua
return {
    MenuColor = {
        {
            Default = '0,1,0,1',
            Aqua = color('#00ffffff'),
            Boss = Color('Red'),
        },
        Aqua = {
            'songB',
            'songC',
        },
        Boss = {
            'songA',
        },
    },
}
```
上記の場合、songB、songCフォルダの楽曲は水色、songAフォルダの楽曲は赤色、その他は緑色になります。

## 結果
![image](https://github.com/user-attachments/assets/ac26a50b-fd0d-4e7a-a576-95fa635ba1eb)

![image](https://github.com/user-attachments/assets/82f9f6d4-5f61-4c6f-bf32-3a2ade552f0f)

