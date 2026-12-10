---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善や機能追加に関する 3 つのタスクを割り当てました。cloud agent は非同期かつ自律的に動作しますが、タスクの進捗を監視することも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行中のセッションで行われた操作を調べ、進行中の作業に指示を追加することもできます。

このレッスンでは、次の操作を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに追加の機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加することにしました。サイトのスタイルと切り替え機能を変更しているため、ライトモードも含めるのが自然です。エージェントの作業に指示を追加して、ハイコントラストモードに加えてライトモードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の領域に表示されるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲームを変更する API の生成
   - Web サイトへのハイコントラストモードの追加
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
   - リポジトリからのコードのチェックアウト
   - Copilot の作業環境の作成
   - MCP サーバーのセットアップ
   - 割り当てられたタスクを完了するための各種操作

> [!NOTE]
> 表示される操作は、Copilot の作業状況や採用した方法によって異なります。

4. 右側の PR パネルも確認します。ここから PR と変更されたファイルを確認し、作業を監視できます。

## cloud agent に指示を追加する

実行中のタスクを確認できたので、ハイコントラストモードの作業中にライトモードも実装するよう Copilot に依頼します。

1. ハイコントラストモードのセッションを選択します。セッション名は、Copilot が付けた名前や作業状況によって異なります。

    ![Mission control に表示されたアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで、数分間セッションを確認します。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のエージェントタスクの画面で、Steer active session while Copilot is working ダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に組み込むことを確認します。

## Copilot の作業を確認する

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼が作業に反映されます。

この作業にも数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視し、指示を出すための中心的な場所である Copilot agents ページを確認しました。Mission control では、実行中および完了したタスクを追跡し、作業内容を確認して、進行中のタスクの範囲を変更できます。

次の内容を学びました。

- Mission control とエージェントページを使って、cloud agent のタスクを監視する
- 実行中のセッションに指示を追加し、機能の追加を依頼する

Copilot がアクセシビリティ機能を実装している間に、次は [Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
