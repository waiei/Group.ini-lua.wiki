[Home](Home) / [Japanese](Japanese) / [テーマ製作者向け資料](JP_Theme)

## Scan

フォルダ情報を取得

`Scan(string groupName)`

* `groupName` (option): グループ名

Group_luaを使用可能な状態にします。<br>
他の関数を利用するためには、必ずこの関数を実行しておく必要があります。

Group.iniを読み込むと、Group.luaへの変換処理が入ります。<br>
高速化のために一度Scan()を実行すると再度Scan()を実行するまで再読み込みがされません。<br>
`groupName`にグループフォルダ名を指定すると、そのグループのみの再読み込みが行われます。

`呼び出し例`
```lua
GROUP:Scan()
```