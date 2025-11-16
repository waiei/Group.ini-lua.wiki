# Group.lua API リファレンス (テーマ開発者向け)

※Geminiによる自動出力のため内容精査中

このドキュメントは、`group_lua.lua` によって外部に公開されているパブリック関数を詳述します。これらの関数により、テーマ開発者は `Group.ini`、`Group.lua`、および `Pack.ini` で定義されたカスタムデータにアクセスし、利用することができます。

## 🛠️ コア関数

| 関数名 | 説明 | 引数 | 戻り値 |
| :--- | :--- | :--- | :--- |
| **Scan** | すべてのグループ、または指定されたグループの `Group.lua`、`Group.ini`、`Pack.ini` からグループデータをスキャンしてロードします。 | `groupName` (string, optional) : スキャン対象のグループフォルダ名。省略した場合、全グループがスキャンされます。 | なし |
| **Raw** | `Group.lua` または `Group.ini` ファイルに定義された通りの、グループの生のテーブルデータを取得します。 | `groupName` (string) : グループフォルダ名。 <br> `key` (string, optional) : 取得する特定のキー（例: 'Name', 'Series'）。 | Table または nil |
| **AddKey** | `Group.lua` が検索、フォーマット、およびキャッシュを行うべき新しいキーを登録します。カスタムパラメータの定義に不可欠です。 | `key` (string) : 登録するキー名。 <br> `typeString` (string) : データ型 ('number', 'string', 'table', 'mixed', 'function')。 <br> `define` (mixed, optional) : フォールバック/デフォルト値を定義するテーブル。 | なし |
| **Fallback** | 特定のキーに対して定義されたフォールバック（デフォルト）の値を取得します。 | `key` (string) : 登録されたキー名。 | フォーマットされた値、または nil |
| **Define** | デフォルト値や楽曲固有の定義を含む、キーのデフォルト定義（`Group.lua` 内の `{}` テーブル）を取得します。 | `groupName` (string) : グループフォルダ名。 <br> `key` (string) : 登録されたキー名。 | Table |

---

## 🎵 データ取得関数 (グループレベル)

これらの関数は、単純なグループレベルの値を取得します。返されるテーブルは、変更を防ぐためにコピーです。

| 関数名 | 説明 | 引数 | 戻り値 |
| :--- | :--- | :--- | :--- |
| **Name** | システムの短縮名よりも `Name` パラメータを優先して、グループの表示名を取得します。 | `groupName` (string) : グループフォルダ名。 | string (表示名) |
| **GroupColor** | グループに対して定義された色を取得します。 | `groupName` (string) : グループフォルダ名。 | table (色の値 {r, g, b, a}) または nil |
| **Url** | グループに対して定義された URL を取得します。 | `groupName` (string) : グループフォルダ名。 | string (URL) または nil |
| **Comment** | グループに対して定義された紹介コメント/説明を取得します。 | `groupName` (string) : グループフォルダ名。 | string (コメント) または nil |

---

## 🎶 データ取得関数 (楽曲レベル)

これらの関数は、グループレベルのデフォルト値よりも楽曲ごとの定義を優先して、楽曲固有の値を取得します。

| 関数名 | 説明 | 引数 | 戻り値 |
| :--- | :--- | :--- | :--- |
| **OriginalName** | 楽曲が関連付けられるべき元のグループフォルダ名を取得します。 | `song` (Song object) : 対象の Song オブジェクト。 | string (元のグループ名) または nil |
| **MenuColor** | 楽曲に定義されたメニューカラーを取得します。グループのデフォルトまたはシステムのデフォルトにフォールバックします。 | `song` (Song object) : 対象の Song オブジェクト。 | table (色の値 {r, g, b, a}) または nil |
| **MeterType** | 楽曲に定義された難易度スケール（例: DDR, ITG）を取得します。 | `song` (Song object) : 対象の Song オブジェクト。 | string (MeterType) または nil |
| **LyricType** | 楽曲の歌詞表示タイプ（例: Old, Default）を取得します。 | `song` (Song object) : 対象の Song オブジェクト。 | 1. **フォーマットされた値** (mixed) <br> 2. **楽曲パラメータ** (table) |
| **Custom** | 登録されている任意のカスタムキーの値と追加パラメータを取得します。楽曲レベルの定義を優先します。 | `groupOrSong` (string または Song object) : グループフォルダ名または Song オブジェクト。 <br> `key` (string) : カスタムキー名。 <br> `defineName` (string, optional) : 楽曲に対して複数の値が存在する場合の特定の定義名。 | 1. **定義された値** (mixed) <br> 2. **楽曲パラメータ** (table) |

---

## 🗂️ ソートとフォルダ関数

これらの関数は、ソートロジックおよび楽曲の表示と分類を管理するための `Folder` パラメータに関連します。

| 関数名 | 説明 | 引数 | 戻り値 |
| :--- | :--- | :--- | :--- |
| **GroupSort** | `SortList` パラメータに従ってソートされた、グループ内の楽曲リストを取得します。 | `groupName` (string) : グループフォルダ名。 | ソート詳細 (`Dir`, `Song`, `Sort`, `Name`) を含む楽曲のテーブル。 |
| **Sort** | グループとシリーズの定義に基づいて、StepMania の推奨ソートファイル (`SongManager [sortName].txt`) を作成します。 | `sortName` (string, optional) : ファイル名のサフィックス（デフォルト: 'Group'）。 <br> `groupNameSort` (boolean, optional) : グループを表示名（`Name` パラメータ）でソートするかどうか（デフォルト: true）。 <br> `option` (table, optional) : グループの包含/除外のための `{FilterMode, GroupList}` オプション。 | なし |
| **FolderSong** | 特定の楽曲/楽曲パスが `Folder` 識別子によって定義された表示条件を満たしているかチェックします。 | `songOrPath` (Song object または string) : 楽曲またはそのフォルダパス。 <br> `defineName` (string) : `Folder` パラメータで定義された識別子。 | boolean (条件が満たされている/設定されていない場合は True、それ以外は False) |
| **FolderList** | 定義されたすべての `Folder` 識別子と、表示条件によってフィルタリングされたそれらに属する楽曲のリストを取得します。 | `groupName` (string) : グループフォルダ名。 <br> `activeOnly` (boolean, optional) : 表示条件を満たすフォルダのみを含めるかどうか（デフォルト: true）。 | Table `{ [defineName] = {songFolderNames}, ... }` |
| **Folder** | グループ内の特定の `Folder` 識別子に関する詳細情報（Name, Jacket, Banner, Condition）を取得します。 | `groupName` (string) : グループフォルダ名。 <br> `defineName` (string) : `Folder` 識別子。 | Table `{Defined, Name, Jacket, Banner, Condition}` |
