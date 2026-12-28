---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、通常は複数のファイル変更やテスト実行などが必要です。開発者は関連ファイルを探し、変更を加え、テストを実行し、デバッグし、変更が漏れたファイルを見つけて、さらに修正します。

このような作業には Copilot エージェント モードが役立ちます。

Copilot エージェント モードは IDE でより自律的に作業します。開発者と同じように既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。ここでは、エージェント モードでサイトに機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる用途向けです。エージェント モードは IDE 内で動作し、すばやいフィードバックとやり取りができます。cloud agent はチームメンバーのように非同期で動作し、Issue やプルリクエストを通じてやり取りします。

この演習では、次の操作を行います。

- Copilot エージェント モードでプロジェクトを調べ、関連ファイルを特定し、複数ファイルの変更を調整する方法を学びます。
- UI とデータレイヤーにまたがる新機能を実装します。
- 生成された変更とテストをレビューし、コードベースにマージする前に確認します。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で発行元のヘルパーを追加しました。ここでは Copilot エージェント モードを使い、残りのデータレイヤー、UI、テストの作業を完了します。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトを確認し、現在の機能を理解します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。これは単一の Astro アプリで、ビルド時に静的 HTML としてページを生成します。ページは frontmatter 内で Drizzle ORM を使ってローカルの SQLite データベースを直接クエリします。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、インタラクティブな動作には標準の DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。

1. Codespace に戻ります。前の演習後は `main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 絞り込み作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を選択するとき、Mac では <kbd>Command</kbd>、Windows/Linux では <kbd>Ctrl</kbd> を押したままにします。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは、Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。

- **ホームページ**: タイトル、画像、説明を含むボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **新しいチャット**を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な箇所で説明します。

初期状態の Web サイトは動作しますが、機能を追加して改善します。まずバックログを確認しましょう。テンプレートからプロジェクトを設定すると Issue のバックログが自動的に作成されます。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。**Agent** は複数のファイルにまたがる変更を計画・実装し、ターミナル コマンドを実行してツールを呼び出します。
2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案の一貫性を高めることが目的ですが、LLM は確率的に動作するため、結果が記載内容と異なる場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **続行**を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

Copilot は、ユーザーに最も役立つと考える項目を優先順位付けします。

## 指示ファイルを確認する

コードの生成をエージェントに依頼する前に、作業のコンテキストを Copilot に伝える指示ファイルを確認します。Web サイトへの機能追加方法に関する情報を含む [ユーザー インターフェイス (UI)][ui-instructions] ファイルを使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle など、ファイル種類ごとの指示ファイルへのリンク

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、複雑な内容を小さな単位に分け、例やテンプレートを示すことができます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 絞り込み機能を実装する

絞り込み機能を完成させるには、少なくとも次の 3 つの更新が必要です。

- データレイヤー (`src/lib/`) に残りの絞り込みロジックを追加または調整します。
- 絞り込み動作のテストを追加または更新します。
- ゲーム一覧ページを更新し、絞り込み UI を追加します。

コードベースにマージする前に、テストを実行して成功を確認します。Copilot エージェント モードにこれらの作業を依頼します。

1. 現在の会話を続けるか、**新しいチャット**を選んで新しい会話を始めます。
2. **コンテキストの追加**、**指示**、**ui** の順に選択して、指示ファイルを追加します。
3. Chat ビューで **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて、次のプロンプトで実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを探し、データレイヤーのヘルパー、UI、テストを見つけてから、ファイルを変更してテストを実行する様子を確認します。

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更し、テストを実行します。タスクやコードベースの複雑さによっては数分かかることがあります。作業中、コード エディターに **保持**と**元に戻す**が表示される場合があります。作業が完了するとすべての変更にそれぞれ表示されるため、途中で選択する必要はありません。

7. Copilot の確認に応じて **続行**を選択し、テストを実行します。
8. 処理中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを繰り返し、エラーが見つからなくなるまで作業します。
9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作とコードのレビューが完了したら、Copilot Chat ウィンドウで**保持**を選択します。

## まとめと次のステップ

Copilot エージェント モードを使って、Tailspin Toys Web サイトに機能を追加しました。次の内容を学びました。

- UI とデータレイヤーにまたがる新機能を実装します。
- プロジェクトを調べ、関連ファイルを特定し、変更を調整します。
- コードベースにマージする前に、生成された変更とテストをレビューします。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習 - ページングを実装する

ゲーム一覧が増えるとページングが必要になります。この演習で学んだ方法を使い、Copilot にページング機能の実装を依頼してみましょう。次の点を検討してください。

- 既存の指示ファイルなど、現在のベスト プラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかを決めます。
- 希望する実装に必要なガイダンスをプロンプトで伝えます。
- GitHub Copilot に変更やコンテキストを伝えながら反復する必要がある場合があります。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
