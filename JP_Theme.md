[Home](Home) / [Japanese](Japanese)

# テーマ製作者向け資料

Grouop.iniやGroup.luaをテーマで使用するためにはファイルを読み込んで解析する必要がありますが、<br>
それらの処理を簡単に行えるようにする解析スクリプトを配布しています。

## サポート本体
Group.ini-lua解析スクリプトは次の本体で動作確認をしています。
- StepMania 5.0.12
- StepMania 5.1 beta2
- Project OutFox 0.4.19 LTS
- Project OutFox 0.5 (Pre043)

## 導入
リポジトリをクローンするか、トップページの `Code` ボタンをクリックして `Download ZIP` で一式を入手してください。

`クローン`
```shell
git clone https://github.com/waiei/Group.ini-lua.git
```

`直接ダウンロード`

![image](https://github.com/user-attachments/assets/d29239ca-80c6-4af8-8781-2965288fd5bd)

実際に使用するのは `lua` フォルダの中にある `group_ini.lua` と `group_lua.lua` の2つとなります。

![image](https://github.com/user-attachments/assets/cb3fa2dc-854c-490c-945d-e003f31a4ddc)

## テーマへの組み込み

テーマ内の任意のフォルダに`group_ini.lua` と `group_lua.lua` を格納し、Scriptsフォルダ内にあるファイルから `group_lua.lua` をグローバル変数で呼び出してください。

`例`
```
📁MyTheme
　📁Scripts
　　📁group
　　　📄group_ini.lua
　　　📄group_lua.lua
　　📄Sample.lua
　📄metrics.ini
　📄ThemeInfo.ini
```

ここでは参考に下記のmetricsを用意してデフォルトテーマを継承します。

`Themes/MyTheme/metrics.ini`
```ini
[Global]
FallbackTheme=default
```

LoadActorまたはdofileを使用してグローバル変数にgroup_luaを読み込みます。

`Themes/MyTheme/Scripts/Sample.lua`
```lua
GROUP = LoadActor('group/group_lua')
```

上記で代入した変数 `GROUP` を使用してGroup.ini-luaの機能を使用することができるようになります。

`Songs/MyGroup/group.lua`
```lua
return {
  Name = 'グループ名'
}
```

`Themes/MyTheme/BGAnimations/ScreenTitleMenu overlay.lua`
```lua
GROUP:Scan()
SCREENMAN:SystemMessage(GROUP:Name('MyGroup'))

return Def.ActorFrame({})
```

![image](https://github.com/user-attachments/assets/69b2a6dd-da68-470a-a747-fd1f6ae3a6dc)

## 追加される関数

### Scan

`Scan(string p1)`
- p1 (option): グループ名

### Raw

`Raw(string p1, string p2)`
- p1: グループ名
- p2 (option): パラメータ名

### Name

`Name(string p1)`
- p1: グループ名

### GroupColor

`Name(string p1)`
- p1: グループ名

### Url

`Url(string p1)`
- p1: グループ名

### Comment

`Comment(string p1)`
- p1: グループ名

### OriginalName

`OriginalName(song p1)`
- p1: Song型

### MenuColor

`MenuColor(song p1)`
- p1: Song型

### MeterType

`MeterType(song p1)`
- p1: Song型

### LyricType

`LyricType(song p1)`
- p1: Song型

### Custom

`Custom(string/song p1, string p2, string p3)`
- p1: グループ名またはSong型
- p2: パラメータ名
- p3 (option): 定義名

### GroupSort

`GroupSort(string p1)`
- p1: グループ名

### Sort

`Sort(string p1, bool p2)`
- p1: Preferredソート定義ファイル名
- p2 (option): Group.ini-luaのNameパラメータでソート（デフォルト: true）

### AddKey
### Fallback
### Define
### FolderSong
### FolderList