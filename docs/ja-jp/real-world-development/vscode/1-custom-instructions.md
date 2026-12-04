---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。その中心となるのが[指示ファイル][instruction-files]です。コード生成の指針を Copilot に伝えます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスを指定した指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの規約を Copilot に伝えます。
- 現在の指示が適用された状態で、絞り込み機能の最初のデータスライス (パブリッシャーヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加します。
- 同じプロンプトを再実行し、生成されるコードに新しい規約が反映されることを確認します。
- 次の演習で更新後の指示を利用できるよう、指示の変更と絞り込み機能のスライスを `main` にコミットします。

> [!CAUTION]
> 生成されたコードが、指定した規約の一部に従わないことがあります。Copilot の動作は確率的です。この演習の目的は、更新前後の出力が文字単位で一致することではなく、指示を更新した後に動作がどのように変わるかを確認することです。

## 指示ファイル

### シナリオ

Tailspin Toys では、次のような開発ガイドラインと要件を定めています。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- TSDoc ドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの開発慣行に沿ってタスクを実行するための情報を提供します。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、より適切な提案やコードスニペットを得られます。コーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する指示も、特定のファイルやタスクに適用する指示も作成できます。

指示ファイルには、次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の指示ファイルです。技術スタック、開発中のものの概要、ベストプラクティス、全般的なガイダンスなど、多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に指針を適用します。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの追加といったタスクのガイドラインを記述できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ全体の指示と、`applyTo` フロントマターで適用先を指定した `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、別の規格に基づく指示ファイルにも対応しています。詳細は[カスタム指示の対応状況][custom-instructions-support]を確認してください。

### 指示ファイルを管理するベストプラクティス

指示ファイルの作成について詳しく説明することは、このワークショップの範囲外です。サンプルプロジェクトの例から、一般的な方法を確認できます。

- `copilot-instructions.md` には、開発中のもの、プロジェクトの構造、全体的なコーディング規約など、プロジェクト全体に関するガイダンスを記述します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル種類や、特定のタスクに関する指示を記述します。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

指示ファイルの作成方法や AI の使い方に唯一の正解はありません。プロジェクトに合った方法を試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意してください。このプロジェクトには、[UI の指示][ui-instructions]や [Astro の指示][astro-instructions]など、さまざまなタスクに対応したファイルがあります。
>
> Copilot を使って指示ファイルを作成することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、利用する環境によって方法が異なります。各環境のレッスンで、該当する場合に説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、`copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが含まれています。エディターまたは GitHub の Web UI で開き、内容を確認してください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスがあります。いずれも、Copilot とのやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの glob で適用対象を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトでユニットテストを作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の指示ファイル (`unit-tests.instructions.md` など) やプロジェクトファイルへのリンクを確認します。指示を再利用できる小さなファイルに分け、コード生成の参考となる例にリンクできます。リンクのパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc コメントとファイルヘッダーコメントのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに沿って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示ファイルを適用した状態でプロンプトを送ります。後で指示を更新した後に同じプロンプトを再送信し、違いを確認します。

1. 前の演習で使ったエディタータブを閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に知らせます。
3. Chat ビューのエージェントのドロップダウンから **Agent** を選択し、ファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```
   src/lib/publishers.ts に、各パブリッシャーの名前と id を含む一覧を返すデータアクセスヘルパーを作成または更新してください。ファイルの変更を適用してください。
   ```

5. Copilot はプロジェクトを調査してコードを更新します。ヘルパーファイルとテストなど、複数のファイルが変更されることがあります。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、型付きのパブリッシャー配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot の動作は確率的なため、指示がなくてもドキュメントコメントが追加されることがあります。その場合も問題ありません。指示を更新した後、より一貫して規約を守ることがこの演習の目的です。

## リポジトリ全体の規約を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コーディング規約を明記して、提案の品質を高めましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目付近にある **Code formatting requirements** セクションを探します。既存の規約を確認してください。コード内のドキュメントに関するルールがないため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の規約のすぐ下に次の Markdown を追加し、ファイルヘッダーと TSDoc コメントを記述するよう Copilot に指示します。

   ```markdown
   - エクスポートする関数には、それぞれ目的、パラメーター、戻り値を説明する TSDoc コメントを記述します。
   - import 文やコードより前に、ファイルの役割を説明するコメントブロックを追加します。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体に適用する指示は `.github/copilot-instructions.md` に、言語やファイル種類、タスクに適用する指示は `*.instructions.md` に記述します。ドキュメントコメントのルールのようなプロジェクト全体の規約には、リポジトリレベルのファイルが適しています。

## プロンプトを再送信して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を再度開き、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts に、各パブリッシャーの名前と id を含む一覧を返すデータアクセスヘルパーを作成または更新してください。ファイルの変更を適用してください。
   ```

4. 今度は、提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォームのパブリッシャーデータアクセスヘルパー。
    * データベースからパブリッシャー情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * id と名前を含むすべてのパブリッシャーの一覧を返します。
    *
    * @param db - Drizzle データベースクライアント。
    * @returns パブリッシャーオブジェクトの配列に解決される Promise。
    */
   ```

Copilot をガイドして新しいプロジェクト規約に従わせ、次の演習で使うコードに適用できました。

## 指示とブランチをコミットしてプッシュする

指示ファイルもリポジトリ内の他のファイルと同様に、ソース管理で管理します。指示の更新とヘルパーの作成をコミットして、ブランチをプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドで、指示の更新とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. 指示の更新と Copilot がヘルパー作成のために変更したファイルをステージし、コミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の Issue と関連付けてプルリクエストを作成します。手動で行う代わりに、すでに接続されている GitHub ツールを使って Copilot に依頼します。Issue を検索し、Issue をクローズする PR を作成してから、マージを依頼します。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上の操作を実行します。プロジェクトテンプレートには GitHub ツールが事前に接続されています。Copilot が初めて使うときに、VS Code から GitHub へのサインインを求められることがあります。表示される手順に従ってください。後の演習では、この接続に使われる Model Context Protocol について学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 指示ファイルの更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。指示の更新と、今後の絞り込み機能に使うパブリッシャーヘルパーの作成の両方を PR に記載するよう伝えます。

   ```
   指示ファイルの更新に関する Issue を探してください。現在のブランチからプルリクエストを作成し、その Issue をクローズすることを説明してください。また、今後の絞り込み機能のためにパブリッシャーヘルパーの基盤も追加したことを記載してください。
   ```

4. Copilot が Issue の検索と PR の作成を開始します。
5. GitHub の操作を実行する **Allow** を求められたら、コマンドを確認して適切に許可します。
6. PR が作成されたら、次のプロンプトでマージしてブランチを `main` に戻すよう Copilot に依頼します。

   ```
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull して最新の状態にしてください。
   ```

7. GitHub の操作やシェルコマンドの実行を Copilot に許可するよう求められたら、内容を確認して適切に許可します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次の操作を行いました。

- コード生成のプロンプトを送り、*既存の*指示で Copilot が作成するコードを確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。
- 同じプロンプトを再送信し、生成されたコードに新しい規約が反映されることを確認しました。
- 次の演習で使えるよう、指示の更新とヘルパーの作成をコミットして `main` に反映しました。

次は[agent mode][next-lesson]で指示を使い、Copilot にコードベース全体にわたる新しい機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
