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

グループフォルダ内に存在するGroup.ini/Group.luaをスキャンして利用可能な状態にする。

`Scan(string p1)`
- p1 (option): グループ名

### Raw

指定したパラメータの値をGroup.luaのフォーマットで取得する。

`Raw(string p1, string p2)`
- p1: グループ名
- p2 (option): パラメータ名

### Name

指定グループのNameパラメータの値を取得する。

`Name(string p1)`
- p1: グループ名

### GroupColor

指定グループのGroupColorパラメータの値を取得する。

`Name(string p1)`
- p1: グループ名

### Url

指定グループのUrlパラメータの値を取得する。

`Url(string p1)`
- p1: グループ名

### Comment

指定グループのCommentパラメータの値を取得する。

`Comment(string p1)`
- p1: グループ名

### OriginalName

指定楽曲のOriginalNameパラメータの値を取得する。

`OriginalName(song p1)`
- p1: Song型

### MenuColor

指定楽曲のMenuColorパラメータの値を取得する。

`MenuColor(song p1)`
- p1: Song型

### MeterType

指定楽曲のMeterTypeパラメータの値を取得する。

`MeterType(song p1)`
- p1: Song型

### LyricType（廃止予定）

指定楽曲のLyricTypeパラメータの値を取得する。<br>
この関数は廃止予定です。

`LyricType(song p1)`
- p1: Song型

### Custom

グループまたは楽曲の指定パラメータの値を取得する。

`Custom(string/song p1, string p2, string p3)`
- p1: グループ名またはSong型
- p2: パラメータ名
- p3 (option): 定義名

### GroupSort

グループ内の楽曲をGroup.ini-luaのルールでソートして取得する。

`GroupSort(string p1)`
- p1: グループ名

### Sort

Preferredソート用の定義ファイルを作成する。

`Sort(string p1, bool p2)`
- p1: Preferredソート定義ファイル名
- p2 (option): Group.ini-luaのNameパラメータでソート（デフォルト: true）

### AddKey

取り扱うパラメータを新しく定義する。

`AddKey(string p1, string p2, mixed p3)`
- p1: パラメータ名
- p2: number/string/table/mixed/functionのいずれか
- p3 (option): 定義が未設定の場合に設定される値

### Fallback

指定パラメータのデフォルト値を取得する。

`Fallback(string p1)`
- p1: パラメータ名

### Define

指定パラメータの定義を取得する。

`Define(string p1, string p2)`
- p1: グループ名
- p2: パラメータ名