[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# ReceptorPosition：レセプター（ステップゾーン）の位置を変更する

サポートテーマ: `WAIEI CitMin`

WAIEIシリーズはStepManiaのデフォルトテーマを参考に作成しているため、レセプターの位置が他のテーマよりも中央寄りとなっています。<br>
FGやBGでレセプター位置が特定の位置であることが前提としている場合、正しく動作しなくなってしまうことを回避することができます。

特定のテーマを再現できるようにパラメータを定義していますが、任意の値を設定することも可能です。

- このパラメータは楽曲単位で定義が可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。テーマ製作者はCustomを利用するようにしてください。

## 基本

ReceptorPositionキーに対して表現方法を表す文字列を指定してください。 

- `StepMania3` StepMania 3.9を再現した挙動
- `StepMania5` StepMania 5を再現した挙動
- `ProjectOutFox` Project OutFox 0.4を再現した挙動
- `SimplyLove` Simply Loveを再現した挙動（[参照元](https://github.com/Simply-Love/Simply-Love-SM5)）
- `CyberiaStyle` CyberiaStyle LAST APPROACHを再現した挙動
- `WAIEI` WAIEI2/WAIEI Citminを再現した挙動


`Group.ini`
```Plain Text
#RECEPTORPOSITION:CyberiaStyle;
```

`Group.lua`
```Lua
return {
    ReceptorPosition = 'CyberiaStyle',
}
```

## 結果
![image](https://github.com/user-attachments/assets/790de58d-8d4a-4148-abfa-de34b6134933)

## 任意の値の設定

Group.luaでは直接座標を定義することができます。
```Lua
return {
  ReceptorPosition = {
    {
      Default = {
        X = {
          P1OnePlayerOneSide = SCREEN_CENTER_X,
          P2OnePlayerOneSide = SCREEN_CENTER_X,
          P1TwoPlayersTwoSides  = SCREEN_CENTER_X-180,
          P2TwoPlayersTwoSides  = SCREEN_CENTER_X+280,
          P1OnePlayerTwoSides   = SCREEN_CENTER_X,
          P2OnePlayerTwoSides   = SCREEN_CENTER_X,
          P1TwoPlayersSharedSides = SCREEN_CENTER_X,
          P2TwoPlayersSharedSides = SCREEN_CENTER_X,
        },
        Y = {
          Standard = 100,
          Reverse = -100,
        },
      }
    }
  }
}
```

## 結果
![image](https://github.com/user-attachments/assets/a491108c-698e-4055-b8e9-a95fa608d306)