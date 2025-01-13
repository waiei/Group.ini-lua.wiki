[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# LyricType：歌詞の表示表現を設定する

サポートテーマ: `WAIEI CitMin` `WAIEI2 *` `WAIEI *` *Oldのみ対応

StepMania3.9では歌詞を表示してから3秒経つと自動的に非表示となりますが、StepMania5では意図的な空文字を設定しない限り消えません。<br>
そのため、古いパッケージを想定して作成した歌詞ファイルでは意図した挙動にならないことがあります。

このパラメータはそれを解消することが主な目的となります。また、Group.luaでは歌詞の挙動そのものを自由に設定することもできます。

- このパラメータは楽曲単位で定義が可能です。
- このパラメータは将来的にGroup.ini-luaの標準パラメータから削除されます。テーマ製作者はCustomを利用するようにしてください。

## 基本

LyricTypeキーに対して表現方法を表す文字列を指定してください。 

- `Old` StepMania 3.9を再現した挙動
  - WAIEI CitMinでは `Classic` `Legacy` も同様の挙動
- `Default` StepMania 5通常の動作


`Group.ini`
```Plain Text
#LYRICTYPE:Old;
```

`Group.lua`
```Lua
return {
    LyricType = 'Old',
}
```

## 独自の挙動を設定
Group.luaでは関数を定義することで自由な挙動にすることができます。

`Group.lua`
```Lua
local function LyricEffect()
  -- lyricListに歌詞のテキストと色情報が格納されており、indexで表示するべきインデックスを取得します
  return function(self, lyricList, index)
    self:diffusebottomedge(BoostColor(lyricList[index].Color, 0.2))
    self:settextf('Index: %d - %s', index, lyricList[index].Text)
  end
end

return {
  LyricType = {
    {
      Default = LyricEffect,
    }
  }
}
```

## 結果
![image](https://github.com/user-attachments/assets/17ff7e3c-4a3e-4799-bca3-2bc7c363990f)
