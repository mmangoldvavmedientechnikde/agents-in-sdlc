---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメントの規約を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合、そのガイダンスを Copilot が利用できるようにしましょう。[指示ファイル][instruction-files]では、必要なコードだけでなく、その構成方法も指定できます。絞り込み機能を構築したので、Copilot が参照した指示を確認し、ドキュメントの規約を追加して、コードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの指示とパスを指定した指示ファイルがエージェントに適用される方法を確認します。
- コーディング規約に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。



## シナリオ

Tailspin Toys では、開発プロセスに関するガイドラインと要件を定めています。

- コメントには、コードの繰り返しではなく、意図や自明でない判断を記述します。
- `db/` と `src/lib/` にあるエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数についても説明します。
- 再利用可能な Astro コンポーネントには `Props` コントラクトを説明するコメントを記述します。関連するコードを変更した場合は、コメントも最新の状態にします。
- 既存のフォーマットと lint のガイダンスを維持します。

指示ファイルを使って、Copilot がこれらの開発慣行に沿ってタスクを実行するための情報を提供します。

## 指示ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、より適切な提案やコードスニペットを得られます。コーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する指示も、特定のファイルやタスクに適用する指示も作成できます。

指示ファイルには、次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の指示ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクに適用するガイドラインを記述します。

> [!NOTE]
> 指示の形式や対応状況は、環境によって異なります。特定の形式を利用する前に、[カスタム指示の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すでに複数のカスタム指示ファイルが含まれています。変更を加える前に、既存の指示を確認して、指示がコードに与える影響を見てみましょう。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。ターミナルではなく、エディターで開いてください。
3. プロジェクトの簡単な説明やコーディングガイダンスを確認します。この指示は、このリポジトリに関する Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどに関する指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、他の指示ファイルや既存のプロジェクトファイルへのリンクを確認します。このように大きな指示を再利用できる小さなファイルに分け、Copilot が参考にできる例を提示できます。

## チームの方針に合わせて指示ファイルを更新する

既存の指示ファイルは出発点として十分ですが、TypeScript にドキュメントコメントを追加するルールがありません。`.github/copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. 35行目付近にある **Code formatting guidance** セクションの最後に、次の項目を追加します。

   ```markdown
   - 新しい TypeScript にはすべて、ドキュメント用の TSDoc コメントを記述します。
   ```

4. ファイルを保存します。

指示ファイルを更新したら、絞り込み機能のコンテキストを保ったまま会話を終了して再開し、新しいガイダンスを読み込ませます。

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。

1. 絞り込みの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリの `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、絞り込み機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトを Copilot に送り、更新した指示を適用してもらいます。

   ```plaintext
   指示とコーディングガイダンスを更新しました。生成したコードを、新しいガイダンスに合わせて更新してください。
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、内容がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを読み込む方法を確認し、新しい規約を適用しました。このレッスンでは、次の操作を行いました。

- リポジトリの指示とパスを指定した指示ファイルがエージェントに適用される方法を確認しました。
- 指示ファイルを更新し、コーディング規約に従うようにしました。
- 指示ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
