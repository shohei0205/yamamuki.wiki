# 山むき Wiki

スマホを向けた方向に見える山を、山名付きで表示する Android / iOS アプリ「山むき」の、調べたことや作業のメモを置く場所です。

> [!NOTE]
> ここは気軽なメモ帳です。PR のレビューを通らないので、アプリやデータの**決まり**として守るものは、リポジトリの `AGENTS.md`・`README.md`・`docs/` に書いて PR で合意してください。

## リンク

| | |
|---|---|
| アプリのリポジトリ | [shohei0205/yamamuki](https://github.com/shohei0205/yamamuki)（[README](https://github.com/shohei0205/yamamuki#readme)・[開発ルール](https://github.com/shohei0205/yamamuki/blob/main/AGENTS.md)） |
| データのリポジトリ | [shohei0205/yamamuki-data](https://github.com/shohei0205/yamamuki-data)（[Releases](https://github.com/shohei0205/yamamuki-data/releases)） |
| プライバシーポリシー | [shohei0205.github.io/yamamuki/privacy/](https://shohei0205.github.io/yamamuki/privacy/) |

## ページ一覧

### 山データの配信

- [[GitHub Pages の基本|GitHub-Pages-の基本]]：できること・できないこと、今回の事故に関係する性質
- [[GitHub Actions のワークフローの基本|GitHub-Actions-のワークフローの基本]]：仕組み、できること・できないこと、今のワークフロー一覧
- [[山データの配信と更新手順]]：今の配信の形と差し替えの手順。yamamuki のカタログから manifest をたどり、差し替えは yamamuki の PR で行う。新しいデータは試用公開して開発版で試してから配る

### 旧版（アーカイブ）

- [[山データの配信と更新手順（案）]]：0.6.0 の配信の形を決めたときの案（参照先ファイル `current.json` の時代）
- [[移行手順書（案）]]：0.6.0 の形への切り替え手順と、0.5.0 向けの公開の終え方（2026-10 に完了）
- [[yamamuki-data の移行手順と開発フローの比較|yamamuki-data-の移行手順と開発フローの比較]]：dev ブランチがあった頃の yamamuki-data の流れの比較

### 事故の記録

- [[2026-10-07 山データ配信の事故|2026-10-07-山データ配信の事故]]：dev からの公開で正式版の manifest が消えた件

## ページの足し方

1. 右上の **New page** を押す。
2. タイトルと本文（Markdown）を書いて **Save page**。
3. このページの「ページ一覧」にリンクを足す（`[[ページ名]]` と書くとリンクになる）。

右側の目次（サイドバー）は `_Sidebar` ページで編集できます。
