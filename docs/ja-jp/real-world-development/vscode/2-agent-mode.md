---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

簡単なアプリの変更でも、通常は複数のファイルを更新し、テストなどを実行する必要があります。開発者は、必要なファイルを探し、変更を加え、テストを実行し、問題をデバッグし、更新し忘れたファイルを見つけて、さらに変更を加えます。こうした作業は際限なく続くことがあります。

このようなときに役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業できるように設計されています。開発者と同様に、プロジェクトの構造を確認し、必要な変更を加え、テストなどを実行し、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。agent mode は IDE 内で作業し、すぐにフィードバックを受けて対話しながら進めます。cloud agent はチームメンバーのように非同期で作業し、Issue やプルリクエストを通じて連携します。

この演習では、次の操作を行います。

- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、複数のファイルにわたる変更を行います。
- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる機能を実装します。
- 生成された変更とテストをレビューしてから、コードベースにマージします。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリやパブリッシャーで絞り込めるようにします。前の演習ではパブリッシャーヘルパーを追加しました。次は Copilot Agent Mode を使って、残りのデータレイヤー、UI、テストを実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML としてページを生成します。ページはフロントマターで Drizzle ORM を使い、ローカルの SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな機能には標準の DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespaces では、次の手順で実行できます。

1. Codespace に戻ります。前の演習が終わり、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 絞り込み機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くように促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら Astro サーバーのアドレス `http://localhost:4321` を選択し、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは、Web サーバーを実行している Codespace へのプライベートなトンネルです。

### Web サイトを確認する

Web サイトを起動したら、現在の機能を確認します。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなど、詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加したいと考えています。まずはバックログを確認しましょう。テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に作成されます。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェントのドロップダウンから **Agent** を選択します。Agent は自律的に計画を立て、複数ファイルに変更を加え、ターミナルコマンドを実行して、ツールを呼び出します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案の一貫性を高め、学習体験を安定させることを意図しています。ただし LLM の動作は確率的なため、ワークショップに記載されたものと異なる提案が表示されることがあります。これは通常の動作であり、想定されています。

> [!NOTE]
> LLM の確率的な動作により、Copilot が別の MCP コマンドを使うことがありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送り、リポジトリの Issue バックログを表示してもらいます。

   ```plaintext
   GitHub リポジトリのバックログを表示してください。ユーザーに最も役立つものを基準に、優先順位を付けるのを手伝ってください。
   ```

4. **Continue** を選択して、Issue 一覧を取得するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot は、ユーザーにとって役立つかどうかを基準に、項目の優先順位も決めてくれました。

## 指示ファイルを確認する

コードの生成を始める前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトに機能を追加する方法を説明する [ユーザーインターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関するガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイルに関する指示へのリンク

> [!TIP]
> 指示ファイルから他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、大きな指示を小さく分け、コード生成の例やテンプレートを示せます。

## 絞り込み機能を実装する

絞り込み機能を完成するには、少なくとも次の3つの変更が必要です。

- データレイヤー (`src/lib/`) に残りの絞り込みロジックを追加または調整します。
- 絞り込み動作のテストを追加または更新します。
- ゲーム一覧ページに絞り込み UI を追加します。

コードベースにマージする前にテストを実行し、すべて成功する必要があります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルの選択例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントのドロップダウンで、引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログにある関連 Issue の要件に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   関連する GitHub Issue の要件に基づいて、サイトにパブリッシャーとカテゴリによる絞り込みを追加してください。前の演習で追加したパブリッシャーヘルパーを維持し、必要に応じて改善しながら、残りのデータレイヤー、UI、テストを完成させてください。完了前に、すべてのテストが成功することを確認してください。サーバーはすでに起動しているので、起動する必要はありません。
   ```

6. Copilot がプロジェクトを調査し、機能に関係するファイルを探す様子を確認します。データレイヤーのヘルパー、UI、テストを見つけてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトファイルを調査している画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストなどを実行します。タスクやコードベースの複雑さによっては、数分かかります。処理中にコードエディターで **Keep** と **Undo** ボタンが表示されることがあります。作業中は選択せず、完了を待ってください。作業が終わると、変更ごとに **Keep** または **Undo** を選択できます。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat でテストの実行を確認するダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はタスクが完了し、エラーがないと判断するまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了したチャットセッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。

- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる機能を実装しました。
- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、複数ファイルにわたる変更を行いました。
- 生成された変更とテストをレビューしてから、コードベースにマージしました。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### おまけの演習 - ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にサイトへのページネーション追加を依頼します。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかなど、ページネーションの動作を決めます。
- 希望する実装に必要なガイダンスをプロンプトで Copilot に伝えます。
- Copilot と何度かやりとりし、変更の依頼やコンテキストの追加が必要になる場合があります。これは通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
