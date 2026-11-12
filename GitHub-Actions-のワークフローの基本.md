2026-10-09 作成。GitHub Actions のワークフローの仕組みを、yamamuki と yamamuki-data で実際に使っている形に沿ってまとめた。数値の上限などは記憶にもとづく目安で、最新の値は GitHub のドキュメントで確かめること。

## 1. ひとことで言うと

リポジトリの `.github/workflows/` に置いた YAML ファイルに「**いつ**（きっかけ）」「**どこで**（GitHub が用意する使い捨ての仮想マシン）」「**何を**（コマンドの並び）」を書いておくと、GitHub がそのとおりに自動で動かしてくれる仕組み。テスト、ビルド、データの生成、Release や Pages への公開などに使う。

## 2. 部品と用語

```text
ワークフロー（1 つの .yml ファイル）
 ├─ on: きっかけ（push、PR、定期実行、手動のボタン…）
 ├─ permissions: このワークフローに渡す権限
 └─ jobs:
     ├─ ジョブ A（1 台の仮想マシンで動く）
     │   ├─ ステップ 1: uses: actions/checkout@v7   ← 部品（アクション）を呼ぶ
     │   ├─ ステップ 2: run: ./gradlew test           ← コマンドを直接書く
     │   └─ ステップ 3: …
     └─ ジョブ B（needs: A で、A のあとに動く）
```

| 用語 | 意味 | yamamuki での例 |
|---|---|---|
| ワークフロー | `.github/workflows/` の 1 つの YAML ファイル | `build.yml`、`ios.yml`、`text-format.yml`、`pages.yml` |
| トリガー（`on:`） | 動き出すきっかけ | `pull_request`、`push`（main）、`workflow_dispatch` |
| ジョブ | 1 台の仮想マシン（ランナー）で順に動くまとまり。ジョブどうしは並列に動く | Android のビルド、iOS のビルド |
| ステップ | ジョブの中の 1 つの作業 | テストの実行、成果物のアップロード |
| アクション（`uses:`） | 他人や GitHub が作った部品 | `actions/checkout`（コードを取得）、`actions/deploy-pages`（Pages に公開） |
| ランナー（`runs-on:`） | ジョブを動かす仮想マシン。毎回まっさらな状態から始まる | `ubuntu-latest`、iOS は `macos-*` |
| 成果物（artifact） | ジョブの結果のファイルを一時的に保存したもの。既定で 90 日ほどで消える | Pages に出すファイル一式 |
| キャッシュ | 次回の実行を速くするために残すファイル | yamamuki-data の全国 PBF |
| シークレット | パスワードや鍵など、ログに出したくない値。リポジトリの設定に保存 | （今は使っていない） |
| `GITHUB_TOKEN` | 実行のたびに自動で発行される、そのリポジトリだけに使える鍵。権限は `permissions:` で絞る | Release の作成、Pages への公開 |
| 環境（environment） | 公開先ごとの関所。公開できるブランチや承認者を決められる | `github-pages` |
| `concurrency` | 同じグループの実行が重ならないようにする | `pages.yml` の `group: pages` |

## 3. 主なきっかけ（トリガー）

| きっかけ | いつ動くか | **どのブランチのコードで動くか** | 使っている所 |
|---|---|---|---|
| `pull_request` | PR を作ったとき・push したとき | PR のブランチを main に合わせた状態 | yamamuki の Build・iOS・Text format |
| `push` | 指定したブランチに push したとき（マージも含む） | push されたブランチ | yamamuki の main への push、`pages.yml` |
| `schedule` | 決めた日時（cron 形式、UTC） | **既定のブランチ（main）だけ** | yamamuki の山データの見張り（毎日）、yamamuki-data の古い Draft の整理（毎週） |
| `workflow_dispatch` | Actions の画面の「Run workflow」ボタン。入力欄も作れる | **ボタンを押すときに選んだブランチ** | yamamuki-data の公開、yamamuki の `pages.yml` |
| `workflow_run` | 別のワークフローが終わったとき | 既定のブランチ（main） | （今は使っていない） |
| `release` | Release を作った・公開したとき | タグの指すコミット | （今は使っていない） |

**ここが大事**：ワークフローは、**動いたブランチにある YAML とコード**で動く。手動実行で dev を選べば dev のコードが動き、その中に Pages に公開する処理があれば、dev のコードで公開される。2026-10-07 の事故はこれが原因（→ [[2026-10-07 山データ配信の事故|2026-10-07-山データ配信の事故]]）。逆に、`schedule` と `workflow_run` は必ず main のコードで動くので、「main のコードだけに任せたい処理」に向いている。

## 4. できること

- **確認の自動化**：PR のたびにテスト・ビルド・書式の確認をする。結果は PR に ✔/✖ で出る。
- **マージの関所**：ルールセットで「このチェックが通らないとマージできない」にできる（必須チェック）。yamamuki の Build と Text format がこれ。
- **定期実行**：毎月・毎日などに処理を動かす。データの生成、URL が生きているかの見張りなど。
- **手動のボタン**：入力欄つきのボタンを作り、必要なときだけ動かす。
- **公開**：Release を作ってファイルを添付する、Pages に公開する、アプリのストアに出す（鍵をシークレットに置けば）。
- **GitHub の操作**：Issue や PR を作る、コメントする、ラベルを付ける（`GITHUB_TOKEN` の権限の範囲で）。例えば「新しいデータの Release ができたら、入口の差し替え PR を自動で作る」。
- **重い処理**：Android のビルド、Mac が無くても iOS のビルド（macOS のランナー）、OSM の全国データの処理。

## 5. できないこと・気をつけること

- **`GITHUB_TOKEN` はそのリポジトリにしか使えない。** yamamuki のワークフローから yamamuki-data に書き込む、のような別リポジトリへの書き込みには、個人のアクセストークンか GitHub App の鍵をシークレットに置く必要がある（読むだけなら、公開リポジトリは鍵なしで読める）。
- **フォークからの PR は権限が弱い。** 外部の人の PR ではシークレットが使えず、書き込みもできない（安全のため）。
- **定期実行は遅れることがある。** 混雑すると数分〜数十分遅れる。公開リポジトリでは、60 日ほど活動が無いと定期実行が自動で止まる。
- **上限（目安）**：1 ジョブ最大 6 時間。公開リポジトリは無料で使い放題。非公開リポジトリは無料の分数に上限があり、macOS は 10 倍、Windows は 2 倍で数える。キャッシュはリポジトリごとに 10 GB 程度。
- **毎回まっさらな環境。** 前の実行のファイルは残らない。残したいものは成果物・キャッシュ・Release に置く。
- **外部のアクションは他人のコード。** `@v7` のようなタグ指定は、作者がタグを付け替えると中身が変わる。大事な所はコミットの SHA で固定すると安全。

## 6. 安全に使うためのコツ

| コツ | 中身 |
|---|---|
| 権限は最小に | ワークフローの最初に `permissions: contents: read` を書き、書き込みが要るジョブだけ広げる（yamamuki は既にこの形） |
| 公開は環境で守る | `github-pages` などの環境で「公開できるブランチを main だけ」「承認者を付ける」を設定する |
| 公開する処理は main のコードで動かす | `schedule`・`workflow_run`、または main だけを許可した環境を通す |
| 必須チェックはジョブ名で指定 | ルールセットに書くのはワークフロー名ではなくジョブ名（yamamuki-data で一度マージできなくなった） |
| 公開のあとに確かめる | 最後のステップで、実際の URL を取りに行って 200 と中身を確かめる |

## 7. 今のワークフロー一覧

### yamamuki

| ファイル | きっかけ | やること |
|---|---|---|
| `build.yml`（Build） | PR、main への push | Android の core テスト、アプリのビルドと単体テスト、DB のスキーマ確認 |
| `ios.yml`（iOS） | `ios/` を変えた PR・push | iOS の core テスト、アプリと UI テストのビルド（macOS） |
| `text-format.yml`（Text format） | PR、main への push | 改行コード・BOM、画面の文言の確認 |
| `pages.yml`（Pages） | `site/` を変えた main への push、手動 | `site/`（プライバシーポリシーと山データのカタログ `data/`）を Pages に公開し、公開後にカタログと manifest を照合 |
| `peak-data-check.yml`（山データの確認） | `site/data/` などを変えた PR | カタログ・manifest のコピーが yamamuki-data の Release と合っているか、廃止した `current.json` がそのままかを確認 |
| `peak-data-swap.yml`（山データの差し替え PR を作る） | 手動 | 指定した Release の manifest をコピーし、カタログを書き換える PR を作る |
| `peak-data-watch.yml`（山データの見張り） | 毎日、手動 | 公開中のカタログから manifest とデータ本体を取れるかを確認 |

### yamamuki-data

2026-11 から main だけで動かす（dev ブランチは廃止。yamamuki-data#97）。

| ファイル | きっかけ | やること |
|---|---|---|
| `publish-data.yml`（地点 / OSM山頂：下書き Release 生成・検査） | 手動 | 全国の OSM データから山頂データを作り、下書き（Draft）の Release にする。毎月の定期生成は 2026-11 にやめた |
| `release-gsi-peaks.yml`（地点 / 国土地理院山頂：下書き Release 生成・検査） | 手動 | コミット済みの国土地理院の山頂データから下書きの Release を作る |
| `preview-data.yml`（共通：Draft-release を試用公開） | 手動 | 下書きを試用版（Pre-release）にする |
| `publish-reviewed-data.yml`（共通：Pre-release を正式公開） | 手動 | 試用版を正式版にし、yamamuki-data の Pages のカタログを更新する |
| `cleanup-draft-releases.yml`（共通：古い Draft を定期整理） | 毎週月曜、手動 | 作成から 7 日以上たった下書きを消す（一覧・1 件削除の Action もある） |
| `release-native-viewer.yml`（データビューワ：下書き Release 生成・検査） | 手動 | データビューワを作り、下書きの Release にする |
| `test.yml`・`text-format.yml` | PR・push | テストと書式の確認 |

## 8. 画面での見方

- リポジトリの **Actions** タブ：実行の一覧。左で選ぶとワークフローごとに絞れる。
- 実行を開くと、ジョブごとのログが見られる。失敗したステップは赤くなる。
- 手動実行は、左でワークフローを選び、右上の **Run workflow** から。**ブランチの選択欄**があるので、公開系は特に main を選んでいるか確かめる。
- 失敗した実行は **Re-run jobs** でやり直せる（同じコミットのコードで動く）。
