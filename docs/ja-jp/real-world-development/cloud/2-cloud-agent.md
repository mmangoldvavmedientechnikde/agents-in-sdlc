---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシーコード、時間がなくてバックログに残ったままの機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を委任して開発を加速し、より重要なタスクに集中できます。

Copilot cloud agent では、次の操作を行います。

- コード生成環境をカスタマイズします。
- 操作を安全に行う方法を確認します。
- 範囲を明確に定めた Issue の重要性を学びます。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初の Web サイトを作成した開発者がドキュメントを残していないため、エクスポートされたすべての関数に TSDoc ドキュメントコメントを追加したいと考えています。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のゲームを表示したいと思っています。まずは UX の受け入れテストに使える簡単な実装を希望しています。この作業は現在ブロックされていますが、ほかにも優先度の高い Issue があります。

このようなタスクは優先順位が下がりやすく、Copilot cloud agent に任せるのに適しています。cloud agent が非同期で作業している間、開発者は別のタスクに集中できます。後で結果をレビューし、要件どおりか確認できます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]ことができます。割り当て後、Copilot は進捗を記録するドラフトのプルリクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中または完了後に Copilot のセッションを確認できます。提案された解決方法のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。簡単そうに見える操作にも、詳しく調べると複雑な部分があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot への影響を確認しました。カスタム指示の演習をすでに完了した場合は、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、この機会に簡単に確認します。Copilot cloud agent に作業を依頼する前に、リポジトリに含まれる指示ファイルを読み取り専用で確認してください。後で変更への影響を確認できます。

GitHub の Web UI または起動済みの Codespace で、次のファイルを開いてください。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメントコメントに関する内容を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` フロントマターで、これらの指示が `**/*.test.ts` に適用されることを確認します。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てるとき、作成されたプルリクエストに TSDoc コメント、TypeScript の規約、ファイルヘッダーコメントが反映されているか確認してください。後半の演習で PR をレビューするときにも、改めて説明します。

## Copilot cloud agent の開発環境を準備する

誰がコードを書く場合でも、通常は環境の準備とセットアップスクリプトの実行が必要です。Copilot にタスクを割り当てるときも同様で、cloud agent はソフトウェアエンジニアのように作業します。

cloud agent は GitHub Actions を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップワークフロー][setup-workflow]を作成すると、作業を始める前に必要な開発ツールや依存関係を使えるようにできます。この演習用のワークフローは、スムーズに進められるよう事前に設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードを行った SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot には独自のトークンが付与されるため、この手順に必要な最小限の権限だけを設定します。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` が必要です。手順でクローンしない場合は、完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ: Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを使えるように、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあります。Copilot がプルリクエストの作業を始める前に、GitHub Actions でこのジョブを実行します。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot による実行を待たずに、正常に実行できるか確認できます。

## ドキュメントを追加する

多くのプロジェクトでは、ドキュメントが古いままになっていたり、まったくなかったりします。このような技術的負債は放置されやすく、開発の生産性を下げ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成が得意なため、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   関数やメソッドには、有用な場合に TSDoc ドキュメントコメントを付けるという組織の規約があります。しかし、最近の変更ではこの規約が守られていません。動作を明確にするドキュメントコメントが含まれるよう、既存のコードを更新してください。
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで数分かかることがあります。Copilot は先ほどのワークフローを実行して環境を作り、プロジェクトを分析して、問題への最適な取り組み方を判断します。

13. ToDo リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション表示画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、ウィンドウを更新してください。

16. ライブセッションをスクロールし、Copilot の作業を確認します。コードを調査して状況を理解し、計画を立て、コードを作成する様子を確認できます。

処理には数分かかります。Copilot cloud agent の主な利点は、非同期に作業し、開発者が別のタスクに集中できることです。別の作業に取り組みながら、この機能を活用しましょう。もう1つのタスクを cloud agent に割り当ててから、アプリの機能を作成します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分けられることです。デザインチーム向けに関連ゲームを追加する作業自体は短時間でも、別のタスクに使える時間を確保できます。次のタスクも Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   ゲームの詳細ページに関連ゲームを表示して、ゲームを見つけやすくしたいと考えています。デザインチームが UX の調査と受け入れテストを行えるように、次の要件を実装してください。

   - `src/lib/` に、指定したゲームと同じカテゴリに属する他のゲームを返すデータアクセスヘルパーを追加します。指定したゲーム自身は除外します。
   - ヘルパーを使って、ゲームの詳細ページに「Related games」セクションを表示します。
   - 関連ゲームがない場合も処理します。
   - 新しいヘルパーのユニットテストを作成します。
   - PR を作成する前に、すべてのテストが成功することを確認します。
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![絵文字で Copilot が Issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目のタスクにも取り組み始めました。Copilot cloud agent はソフトウェアエンジニアと同じように作業するので、常に監視する必要はありません。完了後に結果をレビューできます。次はカスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当てて、非同期で作業してもらえます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

この演習では、次の操作を行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確に定めた Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
