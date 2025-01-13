[Home](Home) / [Japanese](Japanese) / [JP_Package](JP_Package)

# Name：表示グループ名の設定

サポートテーマ: `WAIEI CitMin` `WAIEI2` `WAIEI`

StepManiaではグループ名はフォルダ名が表示されます。 <br>
画面に表示されるグループ名を変更するには、フォルダ名を変える必要がありますが、変更するとスコアが別物として扱われてしまいます。 <br>
また、マルチバイト文字を表示させるにはOS自体の文字エンコーディングを考慮する必要があり、自在に設定することは実質不可能です。 <br>
Nameパラメータはこの問題を解決するために表示グループ名を定義する機能です。 

- このパラメータはグループで1つ定義します。

## 基本

Nameキーに対して文字列を設定してください。

`Group.ini`
```Plain Text
#NAME:表示テキスト;
```

`Group.lua`
```Lua
return {
    Name = '表示テキスト',
}
```

## 結果

![image](https://github.com/user-attachments/assets/6c176cc4-db51-4b78-a0ec-066e144ad915)
