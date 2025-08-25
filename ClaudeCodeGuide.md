# Windows環境でのClaude Code利用ベストプラクティスガイド

## 概要

Claude CodeはAnthropicが提供するAI駆動のコーディングアシスタントで、自然言語でのコード生成、リファクタリング、デバッグ、テスト作成が可能です。本ガイドでは、Windows環境でのコマンドライン利用とVSCode利用における実用的なベストプラクティスを解説します。

### 対象者

- ソフトウェア設計・実装を行うエンジニア
- Windows環境でClaude Codeを効率的に活用したい開発者

### 前提条件（必須チェック項目）

**システム要件:**

- Windows 10 version 2004以上（Build 19041以上）またはWindows 11
- メモリ8GB以上（WSL2用）
- 管理者権限（初期セットアップ時のみ）

**事前インストール必須:**

- **WSL2**（Windows Subsystem for Linux 2）: Windows上でLinux環境を動作させる仮想化技術
- **Git for Windows**: WindowsホストとWSL間でGit操作を連携するため
- **Anthropicアカウント**: Claude Code使用にAPIアカウントまたはClaude Pro/Maxサブスクリプションが必要

**推奨知識:**

- **基本的なLinuxコマンド**: `cd`, `ls`, `mkdir`, `curl`, `source` 等の使用方法
- **Node.js/npmの基礎**: パッケージ管理やグローバルインストールの概念
- **ターミナル操作**: コマンドプロンプトでの基本操作

---

## Part 1: Windowsでのコマンドライン利用法

### 1.1 インストール方法

#### 方法A: WSL2を使用した推奨インストール（最も安定）

1. WSL2の有効化

```powershell
# PowerShellを管理者として実行
wsl --install
```

再起動後、Ubuntuを設定

```bash
# 初回セットアップ時にユーザー名とパスワードを設定
# パッケージの更新
sudo apt update && sudo apt upgrade -y
sudo apt install build-essential curl git -y
```

1. Node.js（NVM使用）のインストール

```bash
# NVMのインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc

# Node.js最新LTSのインストール
nvm install --lts
nvm use --lts
```

1. npmのグローバル設定

```bash
# グローバルパッケージ用ディレクトリの作成と設定
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# ✅ 設定確認
echo $PATH | grep -q "npm-global" && echo "npm PATH: OK" || echo "npm PATH: 要確認"
```

#### ステップ4: Claude Codeのインストール

```bash
# Claude Codeのグローバルインストール
# 注意: sudoは使用しない（権限エラーの原因）
npm install -g @anthropic-ai/claude-code

# ✅ インストール確認
claude --version && echo "Claude Code: インストール完了" || echo "Claude Code: インストール失敗"

# 🔧 失敗時の対処法
# npm config get prefix で設定確認
# PATHにnpm-globalが含まれているか確認
```

#### 補足: ネイティブWindows環境での使用

> **非推奨**: ネイティブWindows環境は制限が多く、トラブルが発生しやすいため推奨しません。企業ポリシー等でWSL2が使用できない場合のみご利用ください。

**簡易セットアップ手順:**

1. [Node.js公式サイト](https://nodejs.org/)からLTS版をインストール
2. Git for Windowsのインストール
3. PowerShell（管理者権限）で以下を実行：

```powershell
# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# Git Bashパスの設定（Claude Code必須）
[System.Environment]::SetEnvironmentVariable('CLAUDE_CODE_GIT_BASH_PATH', 'C:\Program Files\Git\bin\bash.exe', 'User')

# ✅ インストール確認
claude --version
```

**制限事項:**

- ファイルパスの問題（バックスラッシュ vs スラッシュ）
- 一部Linuxコマンドの不完全サポート
- 権限関連のエラー発生率が高い

### 1.2 初期認証と動作確認

#### ステップ1: 初回認証

```bash
# ホームディレクトリで初回認証
cd ~
claude
```

初回実行時の流れ：

1. ブラウザが自動で開く
2. Anthropicアカウントでログイン
3. Claude Codeのアクセス許可
4. ターミナルに戻って使用開始

#### ステップ2: 基本動作テスト

```bash
# バージョン確認
claude --version

# コスト確認
claude
/cost

# 設定確認
/config

# セッション終了
/exit
```

#### ステップ3: プロジェクトでの実行テスト

```bash
# プロジェクトディレクトリに移動
cd /path/to/your/project  # 実際のプロジェクトパスに変更

# Claude Codeでプロジェクト分析
claude
"このプロジェクトの構造を簡単に説明してください"
```

> **重要**: 初回認証はブラウザが必要です。WSL2でブラウザが開かない場合は、Windows側で表示されたURLを手動でコピーしてアクセスしてください。

### 1.3 基本的な使用方法

#### プロジェクトでの開始

```bash
# プロジェクトルートに移動
cd ~/my-project  # WSL内のプロジェクト（推奨）
# または
cd /mnt/c/Users/YourName/Documents/project  # Windows側のプロジェクト

# Claude Codeを起動
claude
```

#### 基本的なコマンド例

```bash
# プロジェクトの分析
"このリポジトリについて説明してください"

# 機能の実装
"ユーザー認証システムを実装してください"

# バグ修正
"このエラーを修正してください: [エラーメッセージ]"

# テストの生成
"このmoduleのテストを作成してください"
```

### 1.4 重要なスラッシュコマンド

```bash
/clear          # チャット履歴をクリア（頻繁に使用推奨）
/cost           # セッションのコスト確認
/config         # 設定の確認・変更
/install-github-app  # GitHub連携のセットアップ
/terminal-setup      # ターミナルの最適化設定
/ide            # IDEとの連携
/output-style   # 出力スタイルの変更
```

### 1.5 コマンドライン利用のベストプラクティス

#### セキュリティ関連（重要）

```bash
# デフォルト（推奨）: 各操作で確認
claude
```

> **⚠️ 危険なオプションについて**
>
> ```bash
> # このコマンドは非常に危険です！
> claude --dangerously-skip-permissions
> ```
>
> **リスク**:
>
> - ファイルの意図しない変更・削除
> - 機密情報の意図しない送信
> - システムコマンドの予期しない実行
>
> **使用可能なケース**:
>
> - 個人のテストプロジェクトのみ
> - バックアップ済みの環境のみ
> - 自己責任での使用

#### パフォーマンス最適化

```bash
# プロジェクトルートからの実行
cd /project/root && claude

# 適切なコンテキスト管理
/clear  # 新しいタスク開始時
```

#### CLAUDE.mdファイルの活用

> **CLAUDE.mdとは**: プロジェクトのコンテキストをClaude Codeに伝えるための設定ファイルです。プロジェクトルートに置くと、Claude Codeが自動で読み込みます。

##### 基本構成例

```markdown
# Development Guidelines

## Philosophy

### Core Beliefs
- **Incremental progress over big bangs** - コンパイルとテストを通す小さな変更
- **Learning from existing code** - 実装前に研究と計画
- **Pragmatic over dogmatic** - プロジェクトの現実に適応
- **Clear intent over clever code** - 退屈で明確なコード

### Simplicity Means
- 関数/クラスごとに単一責任
- 早すぎる抽象化を避ける
- トリッキーな手法は使わない - 退屈な解決法を選ぶ
- 説明が必要なら複雑すぎる

## Process

### 1. Planning & Staging
複雑な作業を3-5ステージに分割。`IMPLEMENTATION_PLAN.md`に文書化:

## Stage N: [Name]
**Goal**: [具体的な成果物]
**Success Criteria**: [テスト可能な結果]
**Tests**: [具体的なテストケース]
**Status**: [Not Started|In Progress|Complete]

### 2. Implementation Flow

1. **Understand** - コードベースの既存パターンを研究
2. **Test** - テストを最初に書く (red)
3. **Implement** - テストを通す最小コード (green)
4. **Refactor** - テストを通しながらリファクタリング
5. **Commit** - 計画とリンクした明確なメッセージ

## Technical Standards

### Architecture Principles

- **Composition over inheritance** - 依存性注入を使用
- **Interfaces over singletons** - テストと柔軟性を可能に
- **Explicit over implicit** - 明確なデータフローと依存関係
- **Test-driven when possible** - テストを無効にせず修正する

### Quality Gates

- [ ] テストが書かれており通っている
- [ ] コードがプロジェクト規約に従っている
- [ ] リンター/フォーマッターの警告がない
- [ ] コミットメッセージが明確
- [ ] 実装が計画と一致している
```

#### プロジェクトファイル構成と配置

> **参考**: [Claude Code Templates](https://www.aitmpl.com/) で提供されるテンプレートを参考に、プロジェクト構成を最適化しましょう。

```text
project-root/
├── CLAUDE.md                    # メインのプロジェクトコンテキスト
├── IMPLEMENTATION_PLAN.md       # 実装計画（一時的）
├── TODO.md                      # タスク管理
├── SPECS.md                     # 技術仕様
├── PRD.md                       # 製品要件定義
├── .claudeignore                # 除外ファイル指定
└── .claude/
    ├── rules/                   # プロジェクトルール
    │   ├── coding-standards.md
    │   ├── error-patterns.md
    │   └── domain-knowledge.md
    └── commands/                # カスタムコマンド
        ├── optimize.md
        ├── review.md
        └── test.md
```

##### カスタムコマンドの作成

```bash
# .claude/commands/ ディレクトリを作成
mkdir -p .claude/commands

# パフォーマンス最適化コマンド
cat > .claude/commands/optimize.md << 'EOF'
このコードのパフォーマンスを分析し、3つの具体的な最適化案を提案してください。
対象ファイル: $ARGUMENTS

注意事項:
- 可読性を犠牲にしない
- 既存のパターンを尊重する
- パフォーマンス向上を数値で示す
EOF

# コードレビューコマンド
cat > .claude/commands/review.md << 'EOF'
以下の観点でコードレビューを実行してください:

1. **セキュリティ**: 脆弱性やセキュリティホール
2. **パフォーマンス**: ボトルネックや非効率な処理
3. **保守性**: コードの可読性、テスタビリティ
4. **アーキテクチャ**: 設計パターンやベストプラクティス
5. **エラーハンドリング**: 例外処理やログ出力

対象: $ARGUMENTS
EOF

# 使用例
claude /optimize user-service.ts
claude /review components/LoginForm.tsx
```

##### .claudeignoreファイルの設定

```bash
# プロジェクトルートに.claudeignoreを作成
cat > .claudeignore << 'EOF'
# 機密情報
.env
.env.*
*.key
*.pem
config/secrets.json
config/credentials.yml

# ログファイル
*.log
logs/

# 依存パッケージ
node_modules/
vendor/
.venv/

# ビルド成果物
dist/
build/
target/
*.min.js
*.bundle.js

# キャッシュ
.cache/
.parcel-cache/
.next/

# IDE設定
.vscode/
.idea/
*.swp
*.swo

# OSファイル
.DS_Store
Thumbs.db
EOF
```

---

## Part 2: WindowsでのVSCode利用法

### 2.1 VSCode拡張機能のセットアップ

#### 1. Claude Code拡張機能のインストール

- VSCode Marketplaceで「Claude Code」を検索
- Anthropic公式の拡張機能をインストール
- または、以下のIDで直接インストール：`anthropic.claude-code`

#### 2. WSLとの連携（WSL使用の場合）

```bash
# WSL拡張機能をインストール
code --install-extension ms-vscode-remote.remote-wsl

# WSL内のプロジェクトをVSCodeで開く
code .  # WSL内から実行
```

#### 3. 拡張機能の設定

VSCode設定（settings.json）に追加：

```json
{
    "claude-code.command": "claude",
    "claude-code.suppressCommandNotFoundNotification": false,
    "claude-code.enableOptionEnterMultiline": true  // macOSのみ
}
```

### 2.2 VSCodeでの基本的な使用方法

#### 起動方法

1. **統合ターミナルから**：

   ```bash
   # VSCodeの統合ターミナルで
   claude
   ```

2. **キーボードショートカット**：
   - Windows/Linux: `Ctrl+Esc`
   - Mac: `Cmd+Esc`

3. **コマンドパレット**：
   - `Ctrl+Shift+P` → "Claude Code: Start"

#### ファイル参照の効率的な方法

- **ドラッグ＆ドロップ**: Shiftを押しながらファイルをドラッグで適切な参照を作成
- **キーボードショートカット**: `Alt+Ctrl+K` (Windows/Linux) でファイル参照を挿入
- **選択範囲の共有**: 現在の選択範囲が自動的にClaude Codeと共有される

### 2.3 VSCode利用のベストプラクティス

#### IDE統合機能の活用

```javascript
// VSCodeでコード選択後、以下のようなプロンプトが効果的
"選択されたコードをリファクタリングして、以下の要件を満たしてください：
- 型安全性の向上
- パフォーマンスの最適化
- 可読性の改善"
```

#### 差分表示の活用

```bash
# 設定で diff tool を auto に設定
/config
# "Diff tool" → "auto" を選択

# これにより変更がVSCodeのdiff viewerで表示される
```

#### マルチインスタンスの活用

- 異なるコードベースの部分で並列作業が可能
- ターミナルタブを分けて複数のClaude Codeインスタンスを実行

#### 診断情報の共有

VSCodeのリント、構文エラー等が自動的にClaude Codeと共有され、より精度の高い修正提案が可能

### 2.4 生産性向上のコツ

#### GitLens拡張機能との組み合わせ

```bash
# GitLens インストール後、Claude Codeの変更を視覚的に追跡
# インラインblame表示でClaude Codeによる変更を識別
```

#### 効率的なコンテキスト管理

```bash
# 特定のファイルやエラーに焦点を当てた分析
claude -p "getUserData関数は何をしますか？"

# パイプを使用した効率的な操作
dir | claude -p "どのファイルがテストファイルですか？"
```

#### カスタムワークフローの構築

```bash
# プロジェクト固有のワークフローをCLAUDE.mdに定義
## Development Workflow
1. 機能分析: `/analyze [feature-name]`
2. 実装: 詳細な要件を含むプロンプト
3. テスト: `/test [component-name]`
4. レビュー: `/review` でコード品質チェック
```

---

## Part 3: 高度なプロンプティングテクニック

### 3.1 Cursor AIコミュニティからの31のプロンプティングヒント

> **参考**: [@ericzakariasson氏によるX投稿](https://x.com/ericzakariasson/status/1953893037744304335)から抜粋した、実践的なプロンプティング手法です。

#### 戦略的アプローチ（1-5）

```bash
# 1. PRの差分を意識したプロンプト設計
"この機能追加をPRとして提出する場合、以下の変更を実装してください：
- ユーザー認証APIエンドポイント追加
- 認証ミドルウェアの実装  
- テストケースの追加"

# 2. 終了状態から逆算した計画
"最終的にユーザーがログインできるWebアプリケーションにしたい。
そのために必要なステップを段階的に教えてください。"

# 3. パフォーマンスに応じたスコープ調整
# 上手くいく場合 → より高い目標を設定
# 苦戦する場合 → タスクを小分けに分解

# 4. 作業状態の把握
@branch  # 現在の作業ブランチの状態を参照

# 5. 事前理解の重要性
"まず、このコードベースのアーキテクチャパターンを分析して、
その後で新機能を実装してください。"
```

#### コンテキスト管理（6-11）

```bash
# 6. 既存パターンの参照
"このプロジェクトの既存のAPI実装パターンに従って、
新しいエンドポイントを作成してください。"

# 7. 頻繁なチャットリセット
/clear  # 新しいタスク開始時に必須実行

# 8. リンター活用
# ESLint、Prettierの設定でエージェントの修正を誘導

# 9. 再利用可能なワークフロー設定
# .claude/rules/ ディレクトリにルールを保存

# 10. 適切なコンテキスト指定
@file components/LoginForm.tsx    # 特定ファイル参照
@folder src/components/           # フォルダ参照  
@git                             # Git履歴参照

# 11. タスク制限と初期コンテキスト
"1つのファイルのみに焦点を当てて、
UserService.tsのバリデーション機能を改善してください。"
```

#### 品質保証（12-16）

```bash
# 12. バリデーション手法の提供（TDD）
"まずテストケースを書いてから、
そのテストを通すコードを実装してください。"

# 13. 繰り返しエラーへの対応ルール
# .claude/rules/error-patterns.md に頻出エラーパターンを記録

# 14. 定期的なコミット
git add . && git commit -m "作業進捗の保存"

# 15. 変更前の計画確認
"コードを変更する前に、実装計画を詳細に説明してください。"

# 16. 複雑セッション用日記ファイル
# SESSION_DIARY.md で複数チャットの経緯を記録
```

#### プロジェクト設定（17-21）

```bash
# 17. 新プロジェクト用ルール定義（5-10個）
## .claude/rules/project-rules.md
1. TypeScript strict mode必須
2. 全関数にJSDoc必須  
3. テストカバレッジ80%以上
4. エラーハンドリング必須
5. ログ出力は構造化JSON

# 18. 仕様書のようなプロンプト設計
"要件: ユーザー認証システム
技術スタック: React + TypeScript + Express
制約: JWT使用、セッション不可
動作: ログイン成功時にダッシュボード遷移"

# 19. ファイル単位での集中作業
"LoginForm.tsxのみに集中して、
テスト可能な小さなコンポーネントに分割してください。"

# 20. テストロック手法
# テストを先に書いて「ロック」してから実装開始

# 21. エージェント出力の必須レビュー
# 出力されたコードは必ず手動でレビューしてから適用
```

#### モデル選択とドキュメント（22-25）

```bash
# 22. チャット履歴からの改善
"前回のプロンプトで曖昧だった部分を特定して、
より具体的な指示を作成してください。"

# 23. 意図的なモデル選択
# 精密性重視: Claude 4.1 Opus
# 幅広い対応: Claude 4 Sonnet  
# 高速応答: Haiku

# 24. 公式ドキュメントの活用
"Next.js 14の公式ドキュメントを参照して、
App Routerの使用方法を行ごとに解説してください。"

# 25. パワフルなジュニア開発者として扱う
"このタスクを高速で進めるために、
具体的な手順を段階的に指示してください。"
```

#### プロジェクト管理（26-31）

```bash
# 26. ドメイン知識の保存
# .claude/rules/domain-knowledge.md にビジネスロジック記録

# 27. インクリメンタルな作業分割
"大きなタスクを1時間以内で完了できる単位に分解してください。"

# 28. Git活用の安全な反復
git checkout -b feature/user-auth
# 小さな変更 → テスト → コミット → 次の変更

# 29. 参照ドキュメント作成
## PRD.md (Product Requirements Document)
## SPECS.md (Technical Specifications)

# 30. タスク追跡
## TODO.md での進捗管理
- [ ] ユーザー認証API実装
- [x] データベーススキーマ設計  
- [ ] フロントエンド統合

# 31. MCP（Model Context Protocol）活用
# 外部コンテキストへのアクセス機能を使用
```

#### 実践的な統合ワークフロー

```bash
# プロジェクト開始時のテンプレート実行
npx claude-code-templates@latest

# 日常的な開発フロー
1. /clear でセッション開始
2. @file で対象ファイル指定
3. 既存パターン分析
4. 小さなタスクに分解  
5. テスト駆動で実装
6. レビューして改善
7. コミットして次のタスクへ
```

---

## Part 4: 共通のベストプラクティス

### 4.1 コンテキスト管理

#### 効果的なセッション管理

```bash
# 1機能1セッションの原則
/clear  # 新機能開始時に必須

# 大規模な機能の場合
1. プロジェクトプランをMarkdownファイルに保存
2. 小さな単位に分割してセッション実行
3. プラン更新とクリアを繰り返し
```

#### プロンプト設計のベストプラクティス

```bash
# 良いプロンプト例
"React TypeScriptでユーザー認証コンポーネントを作成してください。
要件:
- JWT トークン対応
- フォームバリデーション
- エラーハンドリング
- アクセシビリティ準拠
- Jest でのテスト含む"

# 避けるべきプロンプト例
"認証を作って"
```

### 3.2 セキュリティ考慮事項

#### 機密情報の管理

```bash
# .claudeignore ファイルの作成
echo ".env
.env.*
*.key
*.pem
config/secrets.json" > .claudeignore
```

#### 権限管理のベストプラクティス

```bash
# 基本ルール: 常に確認ありで使用
claude

# プロジェクトごとの権限設定が可能
# 初回実行時に選択可能です
```

**推奨セキュリティ設定:**

- `.claudeignore` ファイルで機密ファイルを除外
- 個人情報やAPIキーを含むファイルの注意
- 定期的な `/cost` でコスト監視

### 3.3 コスト管理

#### 効率的な使用方法

```bash
# コスト確認の習慣化
/cost

# 不要な履歴の削除
/clear  # 頻繁に使用

# Claude Maxサブスクリプションの検討
# 月額固定料金で使い放題（頻繁に使用する場合）
```

### 3.4 モデル選択指針

```bash
# Claude 4 Sonnet: 日常的な開発作業（推奨）
# - バランスの取れた性能と速度
# - コスト効率が良い

# Claude 4.1 Opus: 複雑なアーキテクチャ判断
# - 高度なデバッグタスク
# - 最大性能が必要な場合

# Haiku: シンプルなタスク
# - 高速応答が必要
# - コスト重視
```

---

## Part 5: トラブルシューティング

### 5.1 インストール関連

> **重要**: エラーが発生したら、まず以下を確認してください。

#### ステップ1: 基本環境確認

```bash
# 基本コマンドの確認
which node && which npm && which git
node --version && npm --version

# PATHの確認
echo $PATH | grep -o '[^:]*npm[^:]*'
```

#### ステップ2: よくあるエラーと対処法

**"claude command not found" エラー:**

```bash
# WSL2での解決方法
# 1. npmグローバルパスの確認
npm config get prefix

# 2. PATHの再設定
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# 3. ターミナルの再起動
exit
# 新しいターミナルで再テスト
claude --version
```

**権限エラー (EACCES):**

```bash
# sudo使用は禁物！代わりに以下を実行

# 1. 現在の設定確認
npm config list -l | grep prefix

# 2. グローバルディレクトリの再設定
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global

# 3. 権限確認
ls -la ~/.npm-global

# 4. 再インストール
npm install -g @anthropic-ai/claude-code
```

**Windowsネイティブ環境での問題:**

```powershell
# PowerShell（管理者権限）で実行

# Git Bashパスの設定
[System.Environment]::SetEnvironmentVariable('CLAUDE_CODE_GIT_BASH_PATH', 'C:\Program Files\Git\bin\bash.exe', 'User')

# PATHの確認と追加
$npmPath = npm config get prefix
echo "npm prefix: $npmPath"
$env:PATH += ";$npmPath"

# 環境変数の永続化
[Environment]::SetEnvironmentVariable("Path", $env:PATH, "User")
```

### 5.2 VSCode連携関連

#### "No available IDEs detected"

1. VSCode拡張機能の再インストール
2. VSCodeの完全再起動
3. PATHの確認（VSCodeがcodeコマンドより前にある必要）

#### "claude_fs_right" エラー

- 他のエディタ（Cursor等）がcodeコマンドを横取りしている
- システム環境変数のPATH順序を確認

### 5.3 パフォーマンス関連

#### 応答が遅い場合

```bash
# WSL2のメモリ制限調整（.wslconfig）
[wsl2]
memory=8GB
processors=4
```

#### コンテキスト制限エラー

```bash
# セッションのクリア
/clear

# 大きなファイルの部分指定
"このファイルの1-50行目を分析してください"
```

### 5.4 認証関連

#### OAuth認証の失敗

```bash
# 設定リセット
claude config reset

# 手動でAPIキー設定
export ANTHROPIC_API_KEY=your-api-key
```

---

## まとめ

WindowsでのClaude Code利用には以下のアプローチが効果的です：

### 推奨セットアップ

1. **WSL2 + Ubuntu** での Claude Code インストール
2. **VSCode** との統合による効率的な開発環境
3. **適切な権限管理** によるセキュリティ確保

### 生産性向上のポイント

- プロジェクトごとのコンテキスト管理
- CLAUDE.mdによる標準化
- 頻繁な /clear によるセッション管理
- カスタムコマンドの活用

### 注意事項

- ネイティブWindows サポートは実験的段階
- 機密情報の適切な管理
- コスト監視の重要性

このガイドに従うことで、Windows環境でClaude Codeを最大限活用し、開発生産性を大幅に向上させることができます。
