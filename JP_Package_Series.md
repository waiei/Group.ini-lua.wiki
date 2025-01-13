[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# Series：シリーズの定義とソート

サポートテーマ: `WAIEI CitMin`

グループを特定のシリーズとしてまとめ、グループフォルダの表示順序を制御します。

- このパラメータはグループで1つ定義します。

## 基本

Group.iniではSeriesキーに対してバージョンとグループフォルダ名を指定してください。

`Group.ini`
```Plain Text
#SERIES:1:MyGroupZ:MyGroupY:MyGroupX;
```

Group.luaではSeriesキーに対してVersionとグループフォルダ名をListで指定してください。

`Group.lua`
```Lua
return {
  Series = {
    Version = 1,
    List = {
      'MyGroupZ',
      'MyGroupY',
      'MyGroupX',
    }
  }
}
```

## 実装サンプル

![image](https://github.com/user-attachments/assets/5edf1e0f-ada2-4801-955f-cb97629e330b)

この状態では、ABC順で並ぶためFirst(1st)→Fourth(4th)→Second(2nd)→Third(3rd)の順で表示されてしまいます。

次のように定義します。

`MyGroup Fourth/Group.ini`
```Plain Text
#SERIES:4:MyGroup First:MyGroup Second:MyGroup Third:MyGroup Fourth;
```

`MyGroup Fourth/Group.lua`
```Lua
return {
  Series = {
    Version = 4,
    List = {
      'MyGroup First',
      'MyGroup Second',
      'MyGroup Third',
      'MyGroup Fourth',
    }
  }
}
```

想定している順序で表示されます。※NAMEも定義していますが説明上不要なので省略しています。

![image](https://github.com/user-attachments/assets/0e5c3bc6-bc98-4521-bf22-7a4992cd28f2)

さらにここから同シリーズで新グループを追加する場合、元のGroup.ini-luaに手を加えなくてもより高いバージョンを指定することで優先して認識されます。

`MyGroup Fifth/Group.ini`
```Plain Text
#SERIES:
5:
MyGroup First:
MyGroup Second:
MyGroup Third:
MyGroup Fourth:
MyGroup Fifth;
```

`MyGroup Fifth/Group.lua`
```Lua
return {
  Series = {
    Version = 5,
    List = {
      'MyGroup First',
      'MyGroup Second',
      'MyGroup Third',
      'MyGroup Fourth',
      'MyGroup Fifth',
    }
  }
}
```

![image](https://github.com/user-attachments/assets/7f2a1b03-1fc6-45e4-b58e-eb9eba3a2384)
