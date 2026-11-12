> [!WARNING]
> **旧版（アーカイブ）。** 2026-10-09 時点の比較。yamamuki-data は 2026-11 に dev ブランチをやめ、main だけで「下書き → 試用公開 → 正式公開」と進める形になった（yamamuki-data#97）。今の形は [[山データの配信と更新手順]] を見る。

2026-10-09 作成の案。「アプリの入口の manifest を yamamuki に置く」新方式（→ [[山データの配信と更新手順（案）]]）に切り替える場合の、yamamuki-data 側の作業と、開発の流れの違いをまとめた。yamamuki-data の main（`bf08eea`）の内容をもとにしている。

## 1. 新方式での yamamuki-data の役割

- **データを作り、Release に置くところまで**を受け持つ。アプリに届けるかどうかは yamamuki が決める。
- アプリとの約束事は、Pages の URL ではなく **Release の形** になる。

| 約束事 | 中身 |
|---|---|
| タグの名前 | 正式版は `osm-peaks-<版>`、開発版は `osm-peaks-dev-<版>`（今の命名のまま） |
| 添付ファイル | `manifest.json` と `osm-peaks.json.gz`（今の名前のまま） |
| manifest の `downloadUrl` | 同じ Release の `osm-peaks.json.gz` を指す（今の生成処理のまま） |
| 消さないもの | yamamuki の入口から参照されている Release と、そのタグ |
| 形式を変えるとき | `schemaVersion` や `dataSchemaVersion` を上げる前に、yamamuki の Issue で知らせる |

## 2. 移行手順

上から順に進める。どの段階で止めても、配布中のアプリは壊れない。

### 段階 0：すぐできること（コードの変更なし）

1. **タグの削除を禁止する。** Settings → Rules → New tag ruleset で、`osm-peaks-*` と `peaks-*` のタグに「Restrict deletions」を付ける。ただし、タグの削除を禁止しても Release（と添付ファイル）の削除は止められず、一度消した添付ファイルは同じ URL に戻せない。運用でも「Release を消さない」ことを README と AGENTS.md に書く。
2. **約束事（上の表）を README と AGENTS.md に書く。** 変えるときは yamamuki 側の承認が要ることも書く。

### 段階 1：Release を作る処理と、Pages に出す処理を分ける

今は、下書きの Release を作ったあと、同じ `publish` ジョブの中で「下書きを外す」と「Pages に公開する」を続けて行っている（`release_data.py` の `publish`）。これを分ける。

1. **Release を確定する処理**（下書きを外す、SHA-256 を再確認する）を、Pages の公開から独立させる。
2. **dev は Release（プレリリース）を確定するところで止める。** Pages には出さない。
3. **main は Release を確定し、必要なら Pages も更新する**（段階 3 の互換データ用）。
4. Release を確定したあと、添付ファイルを実際に取得し、`manifest.json` の `downloadUrl` の先が取れて SHA-256 が合うことを確かめる。合わなければワークフローを失敗にする。

### 段階 2：Pages に出せるのを main だけにする

1. Settings → Environments → `github-pages` → Deployment branches を **main だけ** にする（段階 1 が入ってから。先にすると dev の公開が失敗する）。
2. 開発版の Pages（`points/osm-peaks-dev/`、`peaks-dev/`）と、開発版用のテストデータ公開（`publish-test-points.yml`）は、使い道が無ければやめる。データの変更をアプリで試すときは、テスト用の Release の manifest を手元のビルドに読ませる。
3. 復元用ブランチ（`codex/restore-peaks-stable` など）は、Pages に出せなくなるので削除する。復元は main のワークフローで行う。

### 段階 3：配布済みアプリ（0.5.0）向けの互換データを扱う

0.5.0 は yamamuki-data の Pages の `peaks/manifest.json` を読み続けるので、新しいアプリが行き渡るまでは残す。

- **案 A（推奨）：main からの公開のたびに、正式版の Release から版 4 の manifest を作って `peaks/` に置く。** 0.5.0 にも毎月の新しいデータが届く（データ本体は版 4 のアプリでも読めることを確認済みと Issue #44 にある）。
- **案 B：今の `peaks/` をそのまま固定する。** 作業は要らないが、0.5.0 のデータは 10 月 6 日のまま。
- 新しい入口を読むアプリを配ってから最低 3 か月たったら、`peaks/` の扱いをやめるかを決める。

### 段階 4：ほかの公開物を整理する

- `catalog.json`・`points/osm-peaks/manifest.json` などの Pages の公開物は、アプリとの約束事から外れる。ほかの用途（ほかのアプリ、確認用の一覧）で使うなら残してよいが、「アプリは読まない」と README に書く。
- 使わないなら、Pages は段階 3 の互換データだけにする。

### 段階 5：yamamuki 側（参考）

- `site/data/osm-peaks/manifest.json` を置き、アプリの URL を変える（→ [[山データの配信と更新手順（案）]] の「最初に一度だけやること」）。
- 新方式のアプリを配るまでは、段階 3 の `peaks/` が唯一の配信経路なので、段階 0〜3 を先に済ませておく。

## 3. 開発フローの比較

| 場面 | 今の方式 | 新方式 |
|---|---|---|
| アプリに届けるかを決める人 | yamamuki-data で公開した人（main・dev のどちらからでも） | yamamuki で入口を差し替える PR をマージした人 |
| dev での作業の結果 | dev から公開すると、Pages の開発版と、共有のサイト全体が変わる | dev の Release（プレリリース）ができるだけ。Pages もアプリも変わらない |
| dev の変更が正式版に与える影響 | ある（サイト全体を dev のコードで作り直すため。今回の事故） | ない（dev は Pages に出せない） |
| main にマージしたとき | 公開を実行すると、すぐにアプリに届く | 正式版の Release ができるだけ。アプリには、yamamuki で差し替えるまで届かない |
| 毎月の自動生成 | main の定期実行で生成し、そのまま公開される | 生成して Release を作るまで。アプリへの反映は yamamuki の PR |
| データの変更をアプリで試す | 開発版の Pages を、アプリの開発用ビルドで読む | テスト用の Release の manifest を、手元のビルドだけで読む（コミットしない設定） |
| アプリの開発用ビルドの読み先 | yamamuki-data の開発版の Pages（今は 404） | 既定は yamamuki の入口（正式版と同じ）。試すときだけ切り替える |
| 形式を変えるとき | 公開した時点で、読めないアプリが出る | 新しい形式の Release を出しても、yamamuki で差し替えるまでアプリは影響を受けない。差し替えはアプリを配ったあと |
| 問題が出たときの戻し方 | 古い Release を指すように公開し直す（復元用の手順が要る） | yamamuki の PR を revert する。yamamuki-data 側の作業は要らない |
| 失敗したときの影響の範囲 | 配布中のすべてのアプリ | yamamuki の入口を差し替えたときだけ。差し替え前の CI で止められる |
| アプリの読み込み処理での確認 | 無い（公開後にアプリで初めて分かる） | 差し替えの PR の CI で、本物のデータをアプリの読み込み処理に通す |
| yamamuki-data で守ること | Pages の URL・形式・中身（全部がアプリとの約束事） | Release のタグ・添付ファイルの名前と、参照中の Release を消さないこと |
| yamamuki-data で自由に変えられること | ほとんど無い（変えるとアプリに直接届く） | 生成処理、Pages の構成、カタログ、ブランチの使い方 |
| 必要な承認 | yamamuki-data の PR だけ（承認 0 件でマージ可） | yamamuki-data の PR と、yamamuki の差し替え PR（アプリ担当） |
| アプリに届くまでの速さ | 公開してすぐ | yamamuki の PR をマージしてから（月 1 回なら問題になりにくい） |
