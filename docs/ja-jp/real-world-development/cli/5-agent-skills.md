---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、報告形式をカスタマイズして、絞り込み機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、テスト、lint、継続的インテグレーション (CI) の他の作業があります。ここまでは、コードの動作を手動で確認し、指示ファイルでコーディング規約に従うようにしてきました。テストや lint などの作業には、**エージェントスキル**が適しています。スキルを使うと、こうした作業の実行方法を Copilot に伝えられます。

このレッスンでは、次の操作を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の報告形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使います。チームでは、結果を読みやすくするため、報告形式を改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルには、再利用できるタスクの指示、実行可能なスクリプト、エージェントが必要に応じて読み込む補助リソースをまとめます。基本的には、スキル名のフォルダーと、その中の Markdown ファイル `SKILL.md` で構成されます。Markdown ファイルには、スキル名と説明を定義するフロントマター、機能の概要、呼び出すタイミングのガイダンスを記述します。スキルが呼び出すスクリプトや他のリソース用に、サブフォルダーを追加することもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルをプロジェクトの `.github/skills` に置くと、チームで共有して再利用できます。ユーザーのスキルフォルダー `~/.copilot/skills` に配置することもできます。

## スキルを確認する

Tailspin Toys のチームがユニットテスト、lint、型チェックの実行用に作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。説明によって、Copilot はスキルを呼び出すタイミングを判断します。
3. 指示を読み、テストと lint のプロセスを Copilot にどのように説明しているか確認します。
4. まだ「結果の報告形式」セクションがないことを確認します。

## 変更前にスキルを実行する

Copilot CLI では、スキルを直接呼び出すことも、自然言語で指示することもできます。3種類のチェックを実行するよう Copilot に依頼しましょう。

1. Interactive モードで、絞り込み機能の会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   quality-checks スキルを実行し、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に表示されるレポートを確認します。

## 報告形式をカスタマイズする

実行した内容と成功したかどうか、ツールから報告された内容を分かりやすく示すレポートに改善します。スキルを更新しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## 結果の報告形式

   完了後、実行された各コマンドと、その結果が成功、失敗、ブロックのいずれかを報告します。テスト数、所要時間、エラー、警告、その他の指標は、ツールが報告した場合にのみ記載します。失敗やブロックがある場合は、次の対応を明示します。スキップまたは未完了のチェックを成功と記載しないでください。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更したスキルを実行してみましょう。Copilot CLI は、会話を再起動せずに編集済みのスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前と**まったく同じプロンプト**を使います。

   ```plaintext
   quality-checks スキルを実行し、ユニットテスト、lint、型チェックを行ってください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして実行しました。このレッスンでは、次の操作を行いました。

- ユニットテスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果の報告形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、機能の PR に含めます。次は、[Playwright MCP サーバー][next-lesson]を使って、Copilot にサイトを直接操作させます。

## スキルの例

次のコミュニティの例は参考資料であり、追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
