# PowerPlatform-PowerAutomate-Dataverse-CopyTable

Power Automate クラウドフローで Dataverse テーブルを複製する

---

<br><br><br><br>

## ソリューション

| ファイル | 内容 |
| :--- | :--- |
| `Solutions/BulkInsert_1_1_0_0.zip` | 現在のバージョン。`Solutions/src/` はこの zip を `pac solution unpack` で展開したもの |
| `Solutions/BulkInsert_1_0_0_3.zip` | 以前のバージョン。`Images/` と `Flows/` は、このバージョンのもの |

同じソリューションを [PowerPlatform-PowerAutomate-Dataverse-BatchImport](https://github.com/yzkn/PowerPlatform-PowerAutomate-Dataverse-BatchImport) にも置いています。`BatchImport_OverwriteCreatedOn` と `BatchDelete` は、PowerPlatform-PowerAutomate-Dataverse-BatchImport を正とします。ソリューションを直すときは、両方のリポジトリに同じ zip と `Solutions/src/` を入れてください。

### 構成

| 種類 | 名前 | 内容 |
| :--- | :--- | :--- |
| フロー | `CopyTable` | テーブルの定義と列を複製する。行は複製しない |
| フロー | `BatchImport_OverwriteCreatedOn` | テーブルの行を、別のテーブルに一括で登録する。作成日を指定できる |
| フロー | `BatchDelete` | 基準の日時より前に作成した行を、一括で削除する |
| フロー | `GetSolutionName` | `CopyTable` から呼び出す子フロー |
| テーブル | `ya_Customer` | 複製元の例 |
| テーブル | `ya_CustomerEx` | `ya_Customer` を `CopyTable` で複製した例 |
| アプリ | `Customers` | 2 つのテーブルの行を表示するモデル駆動型アプリ |

### 取り込み

1. `BulkInsert_1_1_0_0.zip` を取り込みます。取り込みの途中で、Microsoft Dataverse と HTTP with Microsoft Entra ID (preauthorized) の接続を選びます。
2. HTTP with Microsoft Entra ID の接続を作るときは、`Base Resource URL` と `Microsoft Entra ID Resource URI` の両方に、環境の URL (例: `https://yourorg.crm7.dynamics.com`) を入れます。
3. 環境変数 `BulkInsert 環境の URL` (`ya_bulkinsert_environmenturl`) に、同じ URL を入れます。末尾の `/` は付けません。
4. フローが無効になっていれば、有効にします。

フローを実行するには、プレミアムコネクタを使えるライセンスが必要です。`CopyTable` にはテーブルを作成できるセキュリティロール、`BatchImport_OverwriteCreatedOn` には作成日を上書きする権限 (`prvOverrideCreatedOnCreatedBy`) も必要です。

### CopyTable

複製元と複製先のスキーマ名を入力します。列を 1 つずつ作り、最後に複製元と複製先の列を照合します。

- 作れなかった列があると、残りの列を作った後に失敗で終わります。`結果` のアクションに、足りない列と理由が出ます。
- 複製元の列に付いて自動で作られる列 (選択肢の表示名、通貨の基本通貨の列など) は、作成の対象から外します。`結果` の `飛ばした列` に出ます。

### BatchImport_OverwriteCreatedOn

複製元と複製先のスキーマ名を入力します。複製先のテーブルには、複製元と同じ列が必要です。

| 入力 | 内容 |
| :--- | :--- |
| `OverriddenCreatedOn` | 登録する行の作成日。省略すると、実行した日時 |
| `1 回の件数` | 1 回の要求で登録する件数 (1〜1000)。省略すると 100 |

- 複製先の行には、複製元の行と同じ ID を付けます。登録の後に ID を照合し、足りない行は先頭の 20 件まで 1 行ずつ登録し直します。それでも登録できない行の、行番号と理由が `結果` のアクションに出ます。行番号は、複製元を一覧にしたときの順番です。
- 複製先に同じ ID の行がすでにあると、その行は更新せず、登録できた件数に数えます。
- 検索、ファイル、イメージ、数式の列はコピーしません。`結果` の `コピーしない列` に出ます。
- 要求は 4 つずつ並列に送ります。並列の数を変えるには、`分割して登録する` の設定の [並列処理の次数] を変えます。この設定には、入力の値を使えません。
- 複製元の行は 100,000 件まで読み取ります。

2026 年 12 月に、250 行を 100 件ずつに分けた本文の組み立てから照合までを Power Automate で実行すると、約 30 秒でした。この時間には、HTTP の要求の時間を含みません。

### BatchDelete

> [!WARNING]
> 削除した行は元に戻せません。先に、`実際に削除する` を「いいえ」のまま実行して、件数を確認してください。

| 入力 | 内容 |
| :--- | :--- |
| `テーブル` | エンティティセット名 (例: `ya_customers`) |
| `主キー` | 主キー列の論理名 (例: `ya_customerid`) |
| `基準の日時` | この日時より前に作成した行が対象。日本時間 |
| `実際に削除する` | 「いいえ」(既定) なら、件数を数えるだけ |
| `1 回の件数` | 1 回の要求で削除する件数 (1〜1000)。省略すると 100 |

対象がなくなるまで繰り返します。途中で要求が失敗すると、そこで止まり、残りの件数と理由を付けて失敗で終わります。1 回の要求の中では、1 行でも削除できないと、その要求の行はすべて残ります。件数の集計は 100,000 件までです。

### 1.0.0.3 からの変更点

- `BatchDelete` は、最大でも 2 回しか繰り返さず、消し残っても成功で終わっていました。対象がなくなるまで繰り返すように直し、対象のテーブルと日時を入力に変えました。
- `BatchImport_OverwriteCreatedOn` は、値を文字列の連結で要求の本文に入れていたため、引用符や改行があると本文が壊れる作りでした。値を JSON の形式に変換してから送るように直しました。複数選択の選択肢の列もコピーします。
- `$batch` の要求の改行を CRLF に直しました。LF のままで変更セットを使わずに送ると、最後の行が登録されません。
- 環境の URL を、環境変数に移しました。
- `ya_CustomerEx` のビューに列を足し、`最近 30 日に作成した顧客` と `メールが未登録の顧客` のビューを加えました。

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
