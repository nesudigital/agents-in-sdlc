---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、通常は複数のファイル変更やテスト実行が必要です。開発者は、関連ファイルを探し、変更し、テストを実行し、問題をデバッグして、変更漏れがあればさらに修正します。この作業は何度も繰り返されることがあります。

Copilot エージェントモードを使うと、IDE 内でより自律的に作業できます。プロジェクト構成を調べ、必要なファイルを更新し、テストなどのタスクを実行し、問題があれば自動的に修正します。エージェントモードを使って、サイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途に使います。エージェントモードは IDE 内で動作するため、すばやいフィードバックと対話が可能です。cloud agent は Issue とプルリクエストを通じてやりとりし、チームメンバーのように非同期で作業します。

この演習では、次の操作を行います。

- Copilot エージェントモードでプロジェクトを調べ、関連ファイルを特定して、複数のファイルを連携して変更する方法を学びます。
- UI とデータ層にまたがる新機能を実装します。
- 変更をコードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューします。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。次は Copilot エージェントモードで残りのデータ層、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームを一覧表示し、詳細を表示できます。単一の Astro アプリで、ビルド時に静的 HTML としてページを生成します。ページは Drizzle ORM を使って、フロントマターからローカルの SQLite データベースを直接クエリします。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、必要なインタラクティブ機能は標準 DOM API を使った小規模な Astro `<script>` で追加します。

### Web サイトを起動する

サイトを簡単に起動できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. 前の演習で `main` に戻っていることを確認し、Codespace に戻ります。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは、Web サーバーを実行する Codespace へのプライベートなトンネルです。

### Web サイトを確認する

サイトが起動したら機能を確認します。

- **ホームページ**: タイトル、画像、説明を含むボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

サイトの初期実装は動作しますが、新しい機能を追加します。テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。GitHub Copilot にバックログを確認してもらいましょう。

1. Chat ビューのエージェント選択から **Agent** を選びます。Agent は自律的に計画し、複数ファイルを変更し、ターミナルコマンドを実行してツールを使います。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、比較的安定した体験になるよう手順に含めています。LLM は確率的に動作するため、提案は記載内容と異なる場合があります。これは想定された動作です。

> [!NOTE]
> 確率的な動作のため、Copilot は別の MCP コマンドを使うことがありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Issue を一覧表示するコマンドの実行を許可するため **Continue** を選択します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって役立つと思われる順に項目を並べたことを確認してください。

## 指示ファイルを確認する

コードの生成を始める前に、Copilot にコンテキストを与える指示ファイルを確認します。この演習では、Web サイトへの機能追加方法を説明する[ユーザーインターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイル形式に対応する指示へのリンク

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、大きな内容を小さな単位に分け、Copilot に参考例やひな形を示せます。

## フィルター機能を実装する

フィルター機能の実装には、少なくとも次の 3 つの変更が必要です。

- データ層 (`src/lib/`) に残りのフィルターロジックを追加または調整する
- フィルターの動作をテストするテストを追加または更新する
- ゲーム一覧ページにフィルター UI を追加する

コードベースにマージする前にテストを実行して成功させる必要があります。Copilot エージェントモードに作業を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して、指示ファイルを追加します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択で **Agent** が選ばれていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. **Claude Sonnet 4.5** が引き続き選択されていることを確認します。
5. バックログにある関連 Issue に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを見つける様子を確認します。データ層のヘルパー、UI、テストを特定してファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトのファイルを調べるスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行うため、タスクとコードベースの複雑さによっては数分かかります。作業中、コードエディターに **Keep** と **Undo** が表示されることがあります。すべての変更が提案されるまでは、選択する必要はありません。

7. Copilot の確認に応じて **Continue** を選択し、テストを実行します。

   ![テスト実行の確認を求める Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで作業を続けます。

   ![Copilot エージェントモードの Chat セッション完了画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

Copilot エージェントモードを使って Tailspin Toys に機能を追加する方法を学びました。

- UI とデータ層にまたがる新機能を実装しました。
- プロジェクトを確認して関連ファイルを特定し、複数ファイルを連携して変更しました。
- コードベースにマージする前に、生成された変更とテストをレビューしました。

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 — ページ分割を実装する

ゲーム一覧が増えた場合、ページ分割が必要になります。この演習で学んだ方法を使い、Copilot にページ分割を依頼します。

- 既存の指示ファイルを使うなど、確立されたベストプラクティスに従います。
- ページサイズを利用者が選択できるようにするか、固定値にするかを検討します。
- 希望どおりの実装を生成できるよう、必要なガイダンスをプロンプトに含めます。
- 変更の依頼やコンテキストの追加を繰り返す必要がある場合があります。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
