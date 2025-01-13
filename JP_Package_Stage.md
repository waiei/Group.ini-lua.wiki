[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# Stage：背景ステージの設定

サポートテーマ: `WAIEI CitMin`

WAIEI CitMinではゲーム中の背景にダンスステージを表示させることができます。<br>
通常、プレイヤーオプションで選択する要素ですが、このパラメータで強制的に指定させることができます。

- このパラメータは楽曲単位で定義が可能です。
- このパラメータはGroup.ini-luaの標準パラメータではありません。テーマ製作者はCustomを利用するようにしてください。

## 基本

Stageキーに対してダンスステージのフォルダ名を指定してください。 

- `Off` ステージを表示しません。MVを全画面表示したい場合などに使用します。

`Group.ini`
```
#STAGE:(YA) TATAMI;
```

`Group.lua`
```Lua
return {
  Stage = '(YA) TATAMI'
}
```

## 結果
![image](https://github.com/user-attachments/assets/24c97ac6-5e71-46ee-92d5-6f0de4081c10)
