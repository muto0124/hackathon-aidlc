# Design: hackathon-aidlc Bootstrap Setup

- **Date:** 2026-05-05
- **Author:** Yohei Muto (yohei.muto@ctc-g.co.jp), drafted with Claude Code
- **Status:** Approved (pending final user review of this document)
- **Repository:** https://github.com/muto0124/hackathon-aidlc.git
- **Working directory:** `D:\aidlc`
- **Revision history:**
  - v1 (2026-05-05): 初版承認
  - v2 (2026-05-05): レビュー反映 — 完了条件に AI-DLC 起動確認を追加 / root LICENSE を撤去し THIRD_PARTY_NOTICES + LICENSES ディレクトリ構成へ / 一時ディレクトリ一意化 / UTF-8 no BOM の手順と検証を明示 / push 前の remote 空判定を追加

## 1. Purpose

`D:\aidlc` をハッカソン用プロジェクト `hackathon-aidlc` の作業ディレクトリとして初期化し、
[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) v0.1.8 (AI-DLC: AI-Driven Development Life Cycle) のワークフロー規則を取り込む。
セットアップ完了後、Claude Code を `D:\aidlc` で新規起動した際に `CLAUDE.md` が active instructions として読み込まれ、`Using AI-DLC, ...` で AI-DLC の構造化された開発ワークフローが起動することを完了条件とする。

## 2. Scope

### In scope

- `D:\aidlc` のディレクトリ初期化 (空状態からスタート)
- AI-DLC v0.1.8 リリースから必要ファイルの取得とコピー
- Claude Code 単独構成のセットアップ (`CLAUDE.md` をルートに配置)
- 詳細ルール (`.aidlc-rule-details/`) を extensions 含めて丸ごと配置
- 最小限のプロジェクトメタファイル (`README.md`, `.gitignore`)
- サードパーティ由来物のライセンス記載 (`THIRD_PARTY_NOTICES.md` + `LICENSES/awslabs-aidlc-workflows-MIT-0.txt`)
- ローカル git リポジトリ初期化と GitHub リモート (`muto0124/hackathon-aidlc`) への push
- Claude Code 新規セッションでの動作確認 (CLAUDE.md 読込 + `Using AI-DLC, ...` 起動)

### Out of scope

- 他プラットフォーム (Amazon Q / Cursor / Cline / GitHub Copilot / Codex) 用の設定
- 実際のハッカソン作品本体のコード (AI-DLC ワークフローを通じて後続セッションで作成)
- `aidlc-docs/` の事前作成 (AI-DLC 実行時に自動生成される)
- セキュリティスキャンツール (bandit / checkov / gitleaks 等) のインストール・設定
- プロジェクト本体コードのライセンス決定 (作品の方向性が固まってから別途決定)

## 3. Background and Decisions

### 3.1 プラットフォーム: Claude Code 単独

ハッカソン期間中はユーザーが Claude Code のみ使用するため、複数プラットフォーム対応 (`.amazonq/`, `.cursor/`, ...) は不要。`CLAUDE.md` (root) と `.aidlc-rule-details/` のみで完結させる。

### 3.2 配置方針: フル装備 (extensions 含む)

`.aidlc-rule-details/extensions/` (security/baseline, testing/property-based) も丸ごとコピーする。
理由:
- AI-DLC は opt-in 機構を持つので、入れてあっても使わないものは発火しない
- ハッカソン中に「やっぱりセキュリティチェックが必要」と判断したら即 opt-in 可能
- README の公式手順そのもの (`cp -R aidlc-rules/aws-aidlc-rule-details/* .aidlc-rule-details/`) で迷いどころがない

### 3.3 取得方法: リリース zip

GitHub の `v0.1.8` リリースから `ai-dlc-rules-v0.1.8.zip` を取得する。`gh release download` を第一選択、`Invoke-WebRequest` をフォールバックとする。
理由:
- バージョンが固定でき、再現性がある
- README の公式手順
- `git submodule` 方式は短期ハッカソンには過剰

### 3.4 git: ローカル init + GitHub remote

`muto0124/hackathon-aidlc` (public, AWSハッカソン用、空) は既に作成済み。`git init -b main` 後にリモート登録して push する。push 直前に remote の空判定を再確認 (3.7 参照)。

### 3.5 ライセンス表現: root LICENSE を置かない

GitHub のライセンス検出はリポジトリ root の `LICENSE` を見るため、AI-DLC 由来の MIT-0 を root に置くと「リポジトリ全体が MIT-0」と誤認されやすい。プロジェクト本体コードのライセンスは作品方針が固まってから決めるため、初期段階では:

- root LICENSE は配置しない
- サードパーティ由来物は `LICENSES/awslabs-aidlc-workflows-MIT-0.txt` に分離
- `THIRD_PARTY_NOTICES.md` で「どのファイルがどのライセンスに従うか」を明示

これにより、後で本体ライセンスを root に置く判断をしたときに混乱がない。

### 3.6 ファイル encoding: UTF-8 no BOM

CLAUDE.md / README.md / THIRD_PARTY_NOTICES.md / .gitignore / LICENSES 配下はすべて UTF-8 no BOM で書き出す。
理由:
- AI-DLC のルール読込は BOM があると `# ` の前に不可視バイトが入り、見出し認識やプロンプト整形に影響しうる
- PowerShell 5.1 の `Set-Content` / `Out-File` 既定は UTF-16 LE (BOM 付き)、`utf8NoBOM` enum も存在しないため、明示的な指定が必須

実装は `[System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($false))` を使う (PS 5.1 / PS 7+ 両対応)。

### 3.7 remote 空状態の再確認

最初の `gh repo view` で `isEmpty == true` を確認済みだが、push 直前にも再判定する。理由:
- 設計確定からセットアップ実行までに、ユーザーが GitHub UI から README/LICENSE を追加してしまう可能性がある
- 空でないところに `git push` するとリモートとの履歴衝突で失敗するため、事前に止めて手動マージ判断を仰ぐ方が安全

判定: `gh repo view muto0124/hackathon-aidlc --json isEmpty` で `isEmpty == false` なら abort し、ユーザー確認待ち。

## 4. Final Directory Structure

```
D:\aidlc/
├── CLAUDE.md                                          # core-workflow.md の内容 + ハッカソン追記
├── README.md                                          # プロジェクト説明テンプレ
├── THIRD_PARTY_NOTICES.md                             # サードパーティ由来物の一覧と所在
├── .gitignore                                         # OS / エディタ / 言語横断 / Claude Code local設定
├── LICENSES/
│   └── awslabs-aidlc-workflows-MIT-0.txt              # 元 MIT-0 ライセンス本文 (冒頭コメントなし、原文のまま)
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-05-05-aidlc-bootstrap-design.md   # 本ドキュメント
├── .aidlc-rule-details/
│   ├── common/
│   ├── inception/
│   ├── construction/
│   ├── operations/
│   └── extensions/
│       ├── security/baseline/
│       └── testing/property-based/
└── .git/
```

注: root に `LICENSE` は**置かない** (3.5 参照)。

## 5. File Contents

### 5.1 `CLAUDE.md`

zip 内の `aidlc-rules/aws-aidlc-rules/core-workflow.md` の内容をそのままコピーし、末尾にハッカソン用追記ブロックを足す。
encoding: **UTF-8 no BOM** (3.6)。

末尾追記ブロック:

```markdown

---

# Project-Specific Notes

This repository (`hackathon-aidlc`) follows the AI-DLC workflow above.

- **Detail rules**: see `./.aidlc-rule-details/` (copied from awslabs/aidlc-workflows v0.1.8)
- **Generated artifacts**: AI-DLC runs will create `./aidlc-docs/` and place specs/designs there
- **Entry point**: start any new feature with the prompt `Using AI-DLC, ...`
- **Third-party notices**: see `./THIRD_PARTY_NOTICES.md` for license information of imported files
```

### 5.2 `README.md`

encoding: **UTF-8 no BOM**。

```markdown
# hackathon-aidlc

AWSハッカソン用プロジェクト。AI-DLC (AI-Driven Development Life Cycle) ワークフローに沿って開発します。

## 概要

(プロジェクトの目的・解決したい課題をここに記載)

## 開発ワークフロー

このリポジトリは [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) v0.1.8 を取り込んでいます。
Claude Code 上で `Using AI-DLC, ...` と入力して開発を開始してください。

- `CLAUDE.md` - メインワークフロー規則 (Claude Code が自動読込)
- `.aidlc-rule-details/` - 段階別の詳細規則
- `aidlc-docs/` - AI-DLC が生成する仕様書・設計書 (実行時に作成)

## ライセンス

このリポジトリには以下のサードパーティ由来物が含まれます:

- `CLAUDE.md` および `.aidlc-rule-details/` 配下: [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) v0.1.8 由来 (MIT-0)。ライセンス本文は `LICENSES/awslabs-aidlc-workflows-MIT-0.txt`
- 詳細は `THIRD_PARTY_NOTICES.md` を参照

プロジェクト本体のコードのライセンスは後日決定します。それまでは root に `LICENSE` ファイルを置かないことで、リポジトリ全体のライセンスを未定として明示します。
```

### 5.3 `THIRD_PARTY_NOTICES.md`

encoding: **UTF-8 no BOM**。

```markdown
# Third-Party Notices

このリポジトリには、以下のサードパーティ由来のファイルが含まれます。
それぞれのライセンス本文は `LICENSES/` 配下にあります。

## awslabs/aidlc-workflows (MIT-0, version v0.1.8)

- **対象ファイル:**
  - `CLAUDE.md` (元ファイル: `aidlc-rules/aws-aidlc-rules/core-workflow.md`、末尾にプロジェクト固有の追記ブロックあり)
  - `.aidlc-rule-details/**/*` (元ディレクトリ: `aidlc-rules/aws-aidlc-rule-details/`)
- **ライセンス:** MIT-0
- **ライセンス本文:** `LICENSES/awslabs-aidlc-workflows-MIT-0.txt`
- **Source:** https://github.com/awslabs/aidlc-workflows/releases/tag/v0.1.8
```

### 5.4 `LICENSES/awslabs-aidlc-workflows-MIT-0.txt`

awslabs/aidlc-workflows v0.1.8 の `LICENSE` ファイルの**原文をそのまま**配置 (冒頭コメント等の改変はしない)。
encoding は raw 取得した内容をそのまま (バイナリ的にコピー)。

zip 同梱の有無に依存しないよう、取得経路は次の優先順:

1. `gh api repos/awslabs/aidlc-workflows/contents/LICENSE?ref=v0.1.8 -H "Accept: application/vnd.github.raw"` で raw 取得
2. 失敗時: `Invoke-WebRequest -Uri https://raw.githubusercontent.com/awslabs/aidlc-workflows/v0.1.8/LICENSE -OutFile <tmp>`
3. それも失敗時: zip 同梱を確認し、あればコピー

### 5.5 `.gitignore`

encoding: **UTF-8 no BOM**。

```gitignore
# OS
.DS_Store
Thumbs.db
desktop.ini

# Editors / IDEs
.vscode/
.idea/
*.swp
*.swo

# Logs / temp
*.log
*.tmp

# Environment / secrets
.env
.env.*
!.env.example

# Python
__pycache__/
*.py[cod]
.venv/
venv/
.pytest_cache/

# Node
node_modules/
dist/
build/
.next/

# Claude Code local settings
.claude/settings.local.json
```

`aidlc-docs/` はコミット対象とする (チーム共有・再現性のため)。

## 6. Execution Steps

事前確認: `gh auth status` で GitHub 認証済みか。未認証ならユーザーに `gh auth login` を依頼してから ステップ 2 を再開。

1. **作業用一時ディレクトリ作成 (一意パス)**:
   ```powershell
   $tempBase = Join-Path $env:TEMP ("aidlc-bootstrap-" + (Get-Date -Format 'yyyyMMddHHmmss') + "-" + ([Guid]::NewGuid().ToString().Substring(0, 8)))
   New-Item -ItemType Directory -Path $tempBase -Force | Out-Null
   ```
   - 同一パスは `Get-Date` + `GUID` 由来でほぼ衝突しない
   - 既存ディレクトリは絶対に再利用しない (誤削除リスク回避)
   - `$tempBase` を以降のステップ・cleanup で再利用

2. **リリース取得**:
   ```powershell
   gh release download v0.1.8 -R awslabs/aidlc-workflows -p "ai-dlc-rules-v0.1.8.zip" -D $tempBase
   ```
   - 失敗時フォールバック: `Invoke-WebRequest -Uri https://github.com/awslabs/aidlc-workflows/releases/download/v0.1.8/ai-dlc-rules-v0.1.8.zip -OutFile (Join-Path $tempBase "ai-dlc-rules-v0.1.8.zip")`

3. **zip 展開**:
   ```powershell
   Expand-Archive (Join-Path $tempBase "ai-dlc-rules-v0.1.8.zip") -DestinationPath (Join-Path $tempBase "extracted")
   ```

4. **ファイル配置 (UTF-8 no BOM 厳守)**:
   - `aidlc-rules\aws-aidlc-rules\core-workflow.md` の内容を読み、末尾追記ブロック (5.1 参照) を連結し、`D:\aidlc\CLAUDE.md` へ書き出し:
     ```powershell
     $core = Get-Content -Path "$tempBase\extracted\aidlc-rules\aws-aidlc-rules\core-workflow.md" -Raw -Encoding UTF8
     $append = @"

     ---

     # Project-Specific Notes
     ...(5.1 参照)...
     "@
     $merged = $core + $append
     [System.IO.File]::WriteAllText("D:\aidlc\CLAUDE.md", $merged, [System.Text.UTF8Encoding]::new($false))
     ```
   - `aidlc-rules\aws-aidlc-rule-details\*` を `D:\aidlc\.aidlc-rule-details\` に再帰コピー (`Copy-Item -Recurse`)
   - **LICENSE 別取得**: 5.4 の手順で raw 取得した本文を `D:\aidlc\LICENSES\awslabs-aidlc-workflows-MIT-0.txt` に保存。改変なし、取得時の bytes をそのまま `[System.IO.File]::WriteAllBytes` で書き出す

5. **メタファイル生成 (UTF-8 no BOM)**:
   - `D:\aidlc\README.md` (5.2)
   - `D:\aidlc\THIRD_PARTY_NOTICES.md` (5.3)
   - `D:\aidlc\.gitignore` (5.5)

   いずれも:
   ```powershell
   [System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($false))
   ```

6. **一時ディレクトリ削除 (一意パスのみ対象)**:
   ```powershell
   Remove-Item $tempBase -Recurse -Force
   ```
   - `$tempBase` はステップ 1 で生成した一意パスなので、ユーザー既存ファイルを巻き込む心配がない

7. **git 初期化 → ステージング → コミット**:
   ```powershell
   cd D:\aidlc
   git init -b main
   git add CLAUDE.md README.md THIRD_PARTY_NOTICES.md .gitignore .aidlc-rule-details LICENSES docs
   git commit -m "chore: bootstrap hackathon-aidlc with AI-DLC workflow rules (v0.1.8)"
   ```

8. **push 直前: remote 空判定の再確認**:
   ```powershell
   $repoState = gh repo view muto0124/hackathon-aidlc --json isEmpty | ConvertFrom-Json
   if (-not $repoState.isEmpty) {
       Write-Error "Remote repo is not empty. Aborting push to avoid history conflict. Run 'git pull --rebase origin main' manually after reconciling."
       # ユーザー判断待ち。abort して手動対応を促す
       exit 1
   }
   ```

9. **remote 登録 + push**:
   ```powershell
   git remote add origin https://github.com/muto0124/hackathon-aidlc.git
   git push -u origin main
   ```

10. **検証** (次セクション参照)

## 7. Verification Checklist

セットアップ完了の判定。**自動検証**は今このセッションで実行可能、**手動検証**はユーザーが新規 Claude Code セッションで行う。

### 7.1 自動検証 (ファイル存在 / 内容 / git 状態)

- [ ] `D:\aidlc\CLAUDE.md` が存在し、AI-DLC core-workflow の内容 + ハッカソン追記ブロックが入っている
- [ ] `D:\aidlc\.aidlc-rule-details\` 配下に `common/`, `inception/`, `construction/`, `operations/`, `extensions/` の各ディレクトリが存在
- [ ] `D:\aidlc\.aidlc-rule-details\extensions\security\baseline\` と `.../testing\property-based\` が存在
- [ ] `D:\aidlc\README.md`, `THIRD_PARTY_NOTICES.md`, `.gitignore`, `docs\superpowers\specs\2026-05-05-aidlc-bootstrap-design.md`, `LICENSES\awslabs-aidlc-workflows-MIT-0.txt` が存在
- [ ] root に `LICENSE` ファイルが**存在しない** (3.5 の意図確認)
- [ ] **encoding 検証**: 上記の生成テキストファイル (CLAUDE.md, README.md, THIRD_PARTY_NOTICES.md, .gitignore) が UTF-8 no BOM である。判定:
  ```powershell
  $bytes = [System.IO.File]::ReadAllBytes($path)
  $hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
  ```
  すべて `$hasBom -eq $false` であること。
- [ ] `git status` がクリーン (未追跡ファイルなし)
- [ ] `git log --oneline` に初回コミット 1 件あり、メッセージが `chore: bootstrap hackathon-aidlc with AI-DLC workflow rules (v0.1.8)`
- [ ] `git remote -v` で origin が `https://github.com/muto0124/hackathon-aidlc.git`
- [ ] `gh repo view muto0124/hackathon-aidlc --json defaultBranchRef,isEmpty` で `defaultBranchRef.name == "main"` かつ `isEmpty == false`

### 7.2 手動検証 (Claude Code 新規セッションでの動作確認)

現在の Claude Code セッションは別ディレクトリで起動済みのため、新セッションでないと CLAUDE.md の読み込みは確認できない。
ユーザーが以下を実行:

- [ ] `D:\aidlc` で `claude` を新規起動 (新規セッション)
- [ ] `/config` を実行し、`CLAUDE.md` が active instructions として認識されていることを確認
- [ ] `Using AI-DLC, hello` などの軽いプロンプトを投げ、AI-DLC の構造化ワークフロー (起案段階の問いかけや、`.aidlc-rule-details/` への参照) が起動することを確認
- [ ] うまく起動しない場合は本仕様 8 の Risks セクションの該当項目で原因切り分け

7.1 と 7.2 がいずれも OK で**初めて完了**とする。

## 8. Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| GitHub 認証が通っていない | 事前に `gh auth status` を確認。未認証なら `gh auth login` をユーザーに依頼してから進める |
| zip ダウンロードが何らかの理由で失敗する | `Invoke-WebRequest` フォールバック、それも失敗したら `git clone --depth 1 --branch v0.1.8` で代替 |
| zip 内に LICENSE が含まれない | 5.4 の通り `gh api` (Accept: raw) → raw URL の順で別取得 |
| 一時ディレクトリ削除がユーザー既存ファイルを巻き込む | ステップ 1 で `$env:TEMP` 配下に `aidlc-bootstrap-<timestamp>-<guid>` の一意パスを生成し、その変数のみを cleanup 対象とする |
| Windows / PowerShell で BOM 付き UTF-8 になりルール読込に影響 | 全テキスト書き出しに `[System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($false))` を使用。検証 7.1 で BOM 不在を byte 単位で確認 |
| 設計後に GitHub 側にファイルが追加され push が衝突 | ステップ 8 で `gh repo view ... --json isEmpty` を再確認。空でなければ abort し手動マージ判断を仰ぐ |
| 初回 push で main ブランチ保護 / 認証エラー | エラーログを確認しユーザーに連絡。public + 空想定なので保護ルールはまだ無い前提だが、エラー時は abort して手動対応 |
| Claude Code 新セッションで CLAUDE.md が読み込まれない | 7.2 で確認。失敗時は (1) パス確認、(2) BOM 確認、(3) `/config` の active instructions 一覧確認、(4) ファイル encoding を再生成、の順で切り分け |

## 9. Out-of-Scope Follow-ups

セットアップ完了後の次ステップ (本仕様の対象外):

- ハッカソン作品の要件定義 → 設計 → 実装を AI-DLC ガイドで進める (`Using AI-DLC, <要件>` から)
- 必要に応じて `extensions/security/baseline/` や `extensions/testing/property-based/` の opt-in
- `aidlc-docs/` 配下に生成される仕様書のレビューと反復
- プロジェクト本体コードのライセンス決定 (作品方針が固まってから root LICENSE 配置を再検討)
