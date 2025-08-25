# Windows環境でのClaude Code利用ベストプラクティスガイド

## 概要

Claude CodeはAnthropicが提供するAI駆動のコーディングアシスタントで、自然言語でのコード生成、リファクタリング、デバッグ、テスト作成が可能です。本ガイドでは、Windows環境でのコマンドライン利用とVSCode利用における実用的なベストプラクティスを解説します。

### 対象者

- ソフトウェア設計・実装を行うエンジニア
- Windows環境でClaude Codeを効率的に活用したい開発者

### 前提条件

- Windows 10 version 2004以上（Build 19041以上）またはWindows 11
- 管理者権限
- Node.js 18以上
- Git for Windows
- Anthropic APIアカウントまたはClaude Pro/Maxサブスクリプション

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
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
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
```

1. Claude Codeのインストール

```bash
# 重要: sudoを使用しない
npm install -g @anthropic-ai/claude-code
```

#### 方法B: ネイティブWindows（実験的サポート）

1. Node.jsのインストール

- [Node.js公式サイト](https://nodejs.org/)から最新LTSをダウンロードしてインストール

1. PowerShellでのPATH設定

```powershell
# 管理者権限でPowerShellを実行
$npmPath = npm config get prefix
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
$newPath = "$userPath;$npmPath"
[Environment]::SetEnvironmentVariable("Path", $newPath, "User")
```

1. Git Bashパスの設定

```powershell
[System.Environment]::SetEnvironmentVariable('CLAUDE_CODE_GIT_BASH_PATH', 'C:\Program Files\Git\bin\bash.exe', 'User')
```

1. Claude Codeのインストール

```powershell
npm install -g @anthropic-ai/claude-code
```

### 1.2 認証とセットアップ

```bash
# Claude Codeの実行と認証
claude

# プロジェクトディレクトリでの実行（推奨）
cd /path/to/your/project
claude
```

初回実行時にブラウザが開き、OAuth認証が行われます。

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

#### セキュリティ関連

```bash
# プロジェクトごとの権限管理（推奨）
claude  # デフォルト：各操作で確認

# 信頼できるプロジェクトでの自動権限（注意深く使用）
claude --dangerously-skip-permissions
```

#### パフォーマンス最適化

```bash
# プロジェクトルートからの実行
cd /project/root && claude

# 適切なコンテキスト管理
/clear  # 新しいタスク開始時
```

#### CLAUDE.mdファイルの活用

```markdown
# プロジェクトルートに CLAUDE.md を作成
## Project Overview
このプロジェクトは...

## Coding Standards
- TypeScript使用
- ESLint/Prettierに従う
- テストカバレッジ80%以上

## Architecture
- Clean Architecture採用
- DI コンテナ使用
```

#### カスタムコマンドの作成

```bash
# .claude/commands/optimize.md を作成
mkdir -p .claude/commands
echo "このコードのパフォーマンスを分析し、3つの具体的な最適化案を提案してください: $ARGUMENTS" > .claude/commands/optimize.md

# 使用方法
claude /optimize user-service.ts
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

## Part 3: 共通のベストプラクティス

### 3.1 コンテキスト管理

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

#### 権限管理

```bash
# デフォルト設定（推奨）：各操作で確認
claude

# 信頼できるプロジェクトのみ：自動実行
claude --dangerously-skip-permissions
```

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

## Part 4: トラブルシューティング

### 4.1 インストール関連

#### "claude command not found"

```powershell
# Windows PowerShell
$npmPath = npm config get prefix
[Environment]::SetEnvironmentVariable("Path", "$env:PATH;$npmPath", "User")
```

```bash
# WSL/Linux
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

#### "No suitable shell found"

```powershell
# Windows
[System.Environment]::SetEnvironmentVariable('CLAUDE_CODE_GIT_BASH_PATH', 'C:\Program Files\Git\bin\bash.exe', 'User')
```

#### 権限エラー

```bash
# sudoを使用せず、npm設定を修正
npm config set prefix ~/.npm-global
```

### 4.2 VSCode連携関連

#### "No available IDEs detected"

1. VSCode拡張機能の再インストール
2. VSCodeの完全再起動
3. PATHの確認（VSCodeがcodeコマンドより前にある必要）

#### "claude_fs_right" エラー

- 他のエディタ（Cursor等）がcodeコマンドを横取りしている
- システム環境変数のPATH順序を確認

### 4.3 パフォーマンス関連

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

### 4.4 認証関連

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
