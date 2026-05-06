# hackathon-aidlc Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `D:\aidlc` を `hackathon-aidlc` リポジトリの作業ディレクトリとして初期化し、awslabs/aidlc-workflows v0.1.8 のルールを取り込んで `https://github.com/muto0124/hackathon-aidlc.git` に push、Claude Code 新規セッションで `Using AI-DLC, ...` が起動可能な状態にする。

**Architecture:** リリース zip を一意な temp ディレクトリに展開 → 必要ファイルを `D:\aidlc` に配置 (UTF-8 no BOM 厳守) → メタファイル生成 → temp 削除 → git init/commit → push 前に remote 空判定 → push → 自動検証 → 手動 smoke test ハンドオフ。

**Tech Stack:** Windows 11 / PowerShell 5.1 / Git / GitHub CLI (`gh`) / awslabs/aidlc-workflows v0.1.8

**Spec reference:** `D:\aidlc\docs\superpowers\specs\2026-05-05-aidlc-bootstrap-design.md` (v2)

---

## File Map

セットアップ完了時に存在するファイル:

| Path | 由来 | encoding |
|------|------|----------|
| `D:\aidlc\CLAUDE.md` | upstream `core-workflow.md` + 末尾追記ブロック | UTF-8 no BOM |
| `D:\aidlc\README.md` | 新規生成 | UTF-8 no BOM |
| `D:\aidlc\THIRD_PARTY_NOTICES.md` | 新規生成 | UTF-8 no BOM |
| `D:\aidlc\.gitignore` | 新規生成 | UTF-8 no BOM |
| `D:\aidlc\LICENSES\awslabs-aidlc-workflows-MIT-0.txt` | upstream `LICENSE` 原文 | 取得時のbytesそのまま |
| `D:\aidlc\.aidlc-rule-details\**` | upstream `aidlc-rules\aws-aidlc-rule-details\` 全体 | コピー時のbytesそのまま |
| `D:\aidlc\docs\superpowers\specs\2026-05-05-aidlc-bootstrap-design.md` | (既存) ブレインストーミングで作成済み | UTF-8 no BOM |
| `D:\aidlc\docs\superpowers\plans\2026-05-05-aidlc-bootstrap.md` | (既存) 本ファイル | UTF-8 no BOM |
| `D:\aidlc\.git\` | `git init -b main` | n/a |

一時ファイル (Task 9 で削除):
- `$env:TEMP\aidlc-bootstrap-<ts>-<guid>\ai-dlc-rules-v0.1.8.zip`
- `$env:TEMP\aidlc-bootstrap-<ts>-<guid>\extracted\` (zip 展開先)

root に `LICENSE` ファイルは**置かない** (spec 3.5 参照)。

---

## Task 0: 前提確認

**Files:** (なし — 確認のみ)

- [ ] **Step 1: 作業ディレクトリの状態確認**

```powershell
Test-Path D:\aidlc
Get-ChildItem D:\aidlc -Force | Select-Object Name
```

Expected: `True`、出力には少なくとも `docs` (この時点で `docs\superpowers\specs\` と `docs\superpowers\plans\` が存在) のみ。`.git` や `CLAUDE.md` 等は**まだ存在しないこと**。
存在した場合: 既存の bootstrap 試行が中途半端に残っている可能性。一旦中断してユーザーに確認。

- [ ] **Step 2: GitHub CLI 認証確認**

```powershell
gh auth status
```

Expected: 認証済みアカウントが表示され、エラーが無いこと。
失敗時: `gh auth login` をユーザーに依頼してから再開。

- [ ] **Step 3: GitHub remote の現在状態確認**

```powershell
gh repo view muto0124/hackathon-aidlc --json name,visibility,isEmpty,defaultBranchRef
```

Expected: `{"name":"hackathon-aidlc","visibility":"PUBLIC","isEmpty":true,...}`。
`isEmpty:false` だった場合: GitHub UI で何か追加された可能性。Task 12 で再判定するため一旦進めるが、ユーザーに状況を共有する。

- [ ] **Step 4: ネットワーク疎通確認**

```powershell
Test-NetConnection -ComputerName github.com -Port 443 -InformationLevel Quiet
```

Expected: `True`。

(コミット不要 — 確認のみ)

---

## Task 1: 一意な作業用一時ディレクトリの作成

**Files:**
- Create: `$env:TEMP\aidlc-bootstrap-<timestamp>-<guid>\`

- [ ] **Step 1: 一意 temp パスを生成し、変数に保存**

```powershell
$tempBase = Join-Path $env:TEMP ("aidlc-bootstrap-" + (Get-Date -Format 'yyyyMMddHHmmss') + "-" + ([Guid]::NewGuid().ToString().Substring(0, 8)))
New-Item -ItemType Directory -Path $tempBase -Force | Out-Null
Write-Host "tempBase = $tempBase"
```

Expected: `tempBase = C:\Users\yohei\AppData\Local\Temp\aidlc-bootstrap-20260505XXXXXX-XXXXXXXX` のような出力 (XXXX 部分は実行ごとに変わる)。

- [ ] **Step 2: 生成確認**

```powershell
Test-Path $tempBase
```

Expected: `True`。

(コミット不要 — `$tempBase` は以降のタスクで再利用するため、**同一 PowerShell セッション内**で全タスクを実行する必要がある。セッション分離する場合は `$tempBase` の値をメモして再代入)

---

## Task 2: リリース zip を取得して展開

**Files:**
- Create: `$tempBase\ai-dlc-rules-v0.1.8.zip`
- Create: `$tempBase\extracted\aidlc-rules\` (展開後)

- [ ] **Step 1: `gh release download` で zip 取得**

```powershell
gh release download v0.1.8 -R awslabs/aidlc-workflows -p "ai-dlc-rules-v0.1.8.zip" -D $tempBase
```

Expected: 標準出力にエラーなく完了。

失敗時フォールバック:
```powershell
$zipUrl = "https://github.com/awslabs/aidlc-workflows/releases/download/v0.1.8/ai-dlc-rules-v0.1.8.zip"
Invoke-WebRequest -Uri $zipUrl -OutFile (Join-Path $tempBase "ai-dlc-rules-v0.1.8.zip")
```

- [ ] **Step 2: zip 取得確認**

```powershell
Get-Item (Join-Path $tempBase "ai-dlc-rules-v0.1.8.zip") | Select-Object Name, Length
```

Expected: ファイルが存在し、`Length` が数KB以上 (空ファイルでないこと)。

- [ ] **Step 3: zip 展開**

```powershell
$extractDir = Join-Path $tempBase "extracted"
Expand-Archive -Path (Join-Path $tempBase "ai-dlc-rules-v0.1.8.zip") -DestinationPath $extractDir
```

Expected: エラーなし。

- [ ] **Step 4: 期待される内容物の確認**

```powershell
Test-Path (Join-Path $extractDir "aidlc-rules\aws-aidlc-rules\core-workflow.md")
Test-Path (Join-Path $extractDir "aidlc-rules\aws-aidlc-rule-details")
```

Expected: 両方 `True`。
`False` の場合: zip 構造が想定と異なる。実物を `Get-ChildItem $extractDir -Recurse -Depth 3` で確認し、パスを調整。

(コミット不要 — temp 内のみ)

---

## Task 3: `D:\aidlc\CLAUDE.md` 生成

**Files:**
- Create: `D:\aidlc\CLAUDE.md` (UTF-8 no BOM)

- [ ] **Step 1: 元 core-workflow.md を読み込み、末尾追記ブロックを連結**

```powershell
$corePath = Join-Path $tempBase "extracted\aidlc-rules\aws-aidlc-rules\core-workflow.md"
$core = [System.IO.File]::ReadAllText($corePath, [System.Text.UTF8Encoding]::new($false))

$append = @'


---

# Project-Specific Notes

This repository (`hackathon-aidlc`) follows the AI-DLC workflow above.

- **Detail rules**: see `./.aidlc-rule-details/` (copied from awslabs/aidlc-workflows v0.1.8)
- **Generated artifacts**: AI-DLC runs will create `./aidlc-docs/` and place specs/designs there
- **Entry point**: start any new feature with the prompt `Using AI-DLC, ...`
- **Third-party notices**: see `./THIRD_PARTY_NOTICES.md` for license information of imported files
'@

$merged = $core.TrimEnd() + $append + [Environment]::NewLine
[System.IO.File]::WriteAllText("D:\aidlc\CLAUDE.md", $merged, [System.Text.UTF8Encoding]::new($false))
```

注: 元ファイルに末尾改行があってもなくても、`TrimEnd()` で揃えて、追記ブロック先頭の空行で区切る。

- [ ] **Step 2: ファイル存在確認**

```powershell
Get-Item D:\aidlc\CLAUDE.md | Select-Object Name, Length
```

Expected: ファイルがあり、Length は元 core-workflow.md よりも大きい (追記分)。

- [ ] **Step 3: BOM 不在の確認**

```powershell
$bytes = [System.IO.File]::ReadAllBytes("D:\aidlc\CLAUDE.md")
$hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
"hasBom = $hasBom"
```

Expected: `hasBom = False`。

- [ ] **Step 4: 末尾追記ブロックが入っていることを確認**

```powershell
Select-String -Path D:\aidlc\CLAUDE.md -Pattern "Project-Specific Notes"
Select-String -Path D:\aidlc\CLAUDE.md -Pattern "Using AI-DLC, ..."
```

Expected: 両方マッチ。

(コミット不要 — Task 11 でまとめて初回コミット)

---

## Task 4: `.aidlc-rule-details/` を再帰コピー

**Files:**
- Create: `D:\aidlc\.aidlc-rule-details\**` (upstream `aws-aidlc-rule-details/` 全体)

- [ ] **Step 1: コピー実施**

```powershell
$srcDetails = Join-Path $tempBase "extracted\aidlc-rules\aws-aidlc-rule-details"
$dstDetails = "D:\aidlc\.aidlc-rule-details"
New-Item -ItemType Directory -Path $dstDetails -Force | Out-Null
Copy-Item -Path (Join-Path $srcDetails "*") -Destination $dstDetails -Recurse -Force
```

- [ ] **Step 2: 主要サブディレクトリの存在確認**

```powershell
@("common", "inception", "construction", "operations", "extensions") | ForEach-Object {
    $p = Join-Path $dstDetails $_
    "$_ -> $(Test-Path $p)"
}
```

Expected: 5つすべて `True`。1つでも `False` の場合: zip 構造を再確認 (Task 2 Step 4 と同様)。

- [ ] **Step 3: extensions の中身確認**

```powershell
Test-Path "D:\aidlc\.aidlc-rule-details\extensions\security\baseline"
Test-Path "D:\aidlc\.aidlc-rule-details\extensions\testing\property-based"
```

Expected: 両方 `True`。
`False` の場合: extensions 配下のディレクトリ名が変わっている可能性 (`Get-ChildItem D:\aidlc\.aidlc-rule-details\extensions -Recurse -Depth 2`)。実体に合わせ、本タスクのチェック項目を更新。

(コミット不要)

---

## Task 5: `LICENSES\awslabs-aidlc-workflows-MIT-0.txt` を取得

**Files:**
- Create: `D:\aidlc\LICENSES\awslabs-aidlc-workflows-MIT-0.txt` (raw bytes、改変なし)

- [ ] **Step 1: 出力ディレクトリ作成**

```powershell
New-Item -ItemType Directory -Path "D:\aidlc\LICENSES" -Force | Out-Null
```

- [ ] **Step 2: `gh api` で raw 取得 → UTF-8 no BOM で書き出し**

PowerShell 5.1 で `gh api ... > $file` のリダイレクトを使うと UTF-16 LE で書き出されるため使わない。
出力を変数で受け、`WriteAllText` で書き出す:

```powershell
$licDst = "D:\aidlc\LICENSES\awslabs-aidlc-workflows-MIT-0.txt"
try {
    $resp = gh api "repos/awslabs/aidlc-workflows/contents/LICENSE?ref=v0.1.8" -H "Accept: application/vnd.github.raw"
    if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($resp)) { throw "gh api returned empty" }
    [System.IO.File]::WriteAllText($licDst, $resp, [System.Text.UTF8Encoding]::new($false))
    "ok via gh api"
} catch {
    "fallback to Invoke-WebRequest: $_"
    $rawUrl = "https://raw.githubusercontent.com/awslabs/aidlc-workflows/v0.1.8/LICENSE"
    Invoke-WebRequest -Uri $rawUrl -OutFile $licDst
}
```

- [ ] **Step 3: zip 同梱フォールバック (上記両方失敗時のみ)**

```powershell
$zipLicense = Join-Path $tempBase "extracted\LICENSE"
if (-not (Test-Path $licDst) -or (Get-Item $licDst).Length -eq 0) {
    if (Test-Path $zipLicense) {
        Copy-Item $zipLicense $licDst
        "fallback to zip-bundled LICENSE"
    } else {
        Write-Error "LICENSE 取得に全手段失敗。手動取得してください: https://github.com/awslabs/aidlc-workflows/blob/v0.1.8/LICENSE"
    }
}
```

- [ ] **Step 4: 内容確認**

```powershell
Get-Item $licDst | Select-Object Name, Length
Get-Content $licDst -Head 5
```

Expected: ファイル長 > 0、先頭数行に MIT-0 ライセンス本文 (例: `MIT No Attribution` や `Copyright` のような語) が含まれること。

(コミット不要)

---

## Task 6: `D:\aidlc\README.md` 生成

**Files:**
- Create: `D:\aidlc\README.md` (UTF-8 no BOM)

- [ ] **Step 1: README 内容を heredoc で組み立てて書き出し**

```powershell
$readme = @'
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
'@

[System.IO.File]::WriteAllText("D:\aidlc\README.md", $readme, [System.Text.UTF8Encoding]::new($false))
```

- [ ] **Step 2: BOM 不在 + 内容確認**

```powershell
$bytes = [System.IO.File]::ReadAllBytes("D:\aidlc\README.md")
$hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
"hasBom = $hasBom"
Select-String -Path D:\aidlc\README.md -Pattern "hackathon-aidlc" | Select-Object -First 1
```

Expected: `hasBom = False`、`hackathon-aidlc` の見出し行がマッチする。

(コミット不要)

---

## Task 7: `D:\aidlc\THIRD_PARTY_NOTICES.md` 生成

**Files:**
- Create: `D:\aidlc\THIRD_PARTY_NOTICES.md` (UTF-8 no BOM)

- [ ] **Step 1: 内容を書き出し**

```powershell
$notices = @'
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
'@

[System.IO.File]::WriteAllText("D:\aidlc\THIRD_PARTY_NOTICES.md", $notices, [System.Text.UTF8Encoding]::new($false))
```

- [ ] **Step 2: BOM 不在 + 内容確認**

```powershell
$bytes = [System.IO.File]::ReadAllBytes("D:\aidlc\THIRD_PARTY_NOTICES.md")
$hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
"hasBom = $hasBom"
Select-String -Path D:\aidlc\THIRD_PARTY_NOTICES.md -Pattern "Third-Party Notices"
```

Expected: `hasBom = False`、見出しがマッチ。

(コミット不要)

---

## Task 8: `D:\aidlc\.gitignore` 生成

**Files:**
- Create: `D:\aidlc\.gitignore` (UTF-8 no BOM)

- [ ] **Step 1: 内容を書き出し**

```powershell
$gitignore = @'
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
'@

[System.IO.File]::WriteAllText("D:\aidlc\.gitignore", $gitignore, [System.Text.UTF8Encoding]::new($false))
```

- [ ] **Step 2: BOM 不在 + 内容確認**

```powershell
$bytes = [System.IO.File]::ReadAllBytes("D:\aidlc\.gitignore")
$hasBom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
"hasBom = $hasBom"
Get-Content D:\aidlc\.gitignore | Select-Object -First 5
```

Expected: `hasBom = False`、先頭が `# OS` から始まる。

(コミット不要)

---

## Task 9: 一時ディレクトリ削除

**Files:**
- Delete: `$tempBase\` (Task 1 で生成した一意パスのみ)

- [ ] **Step 1: `$tempBase` 変数の確認 (誤削除防止)**

```powershell
"tempBase = $tempBase"
$tempBase -like "*aidlc-bootstrap-*"
```

Expected: パスが `aidlc-bootstrap-` を含む。`False` または空の場合: 変数が失われている。Task 1 から再実行 (ただしファイル配置済みのため、`$tempBase` を再構築せず手動で `$env:TEMP` を確認して削除)。

- [ ] **Step 2: 削除実施**

```powershell
Remove-Item -Path $tempBase -Recurse -Force
Test-Path $tempBase
```

Expected: `False`。

(コミット不要)

---

## Task 10: 自動検証 (spec 7.1)

**Files:** (検証のみ)

- [ ] **Step 1: 必須ファイル/ディレクトリの存在確認**

```powershell
$required = @(
    "D:\aidlc\CLAUDE.md",
    "D:\aidlc\README.md",
    "D:\aidlc\THIRD_PARTY_NOTICES.md",
    "D:\aidlc\.gitignore",
    "D:\aidlc\LICENSES\awslabs-aidlc-workflows-MIT-0.txt",
    "D:\aidlc\.aidlc-rule-details\common",
    "D:\aidlc\.aidlc-rule-details\inception",
    "D:\aidlc\.aidlc-rule-details\construction",
    "D:\aidlc\.aidlc-rule-details\operations",
    "D:\aidlc\.aidlc-rule-details\extensions\security\baseline",
    "D:\aidlc\.aidlc-rule-details\extensions\testing\property-based",
    "D:\aidlc\docs\superpowers\specs\2026-05-05-aidlc-bootstrap-design.md",
    "D:\aidlc\docs\superpowers\plans\2026-05-05-aidlc-bootstrap.md"
)
$required | ForEach-Object { "$_ -> $(Test-Path $_)" }
```

Expected: すべて `True`。

- [ ] **Step 2: root LICENSE が**存在しない**ことの確認 (spec 3.5)**

```powershell
Test-Path D:\aidlc\LICENSE
```

Expected: `False`。
`True` の場合: 誤って配置している。`Remove-Item D:\aidlc\LICENSE` で削除。

- [ ] **Step 3: 生成テキストファイルの BOM 不在を一括検証**

```powershell
$genFiles = @(
    "D:\aidlc\CLAUDE.md",
    "D:\aidlc\README.md",
    "D:\aidlc\THIRD_PARTY_NOTICES.md",
    "D:\aidlc\.gitignore"
)
$genFiles | ForEach-Object {
    $b = [System.IO.File]::ReadAllBytes($_)
    $hasBom = $b.Length -ge 3 -and $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF
    "$_ -> hasBom=$hasBom"
}
```

Expected: すべて `hasBom=False`。

(コミット不要 — Task 11 で初回コミットへ)

---

## Task 11: git 初期化 → ステージング → 初回コミット

**Files:**
- Create: `D:\aidlc\.git\`
- Modify: git index/objects (初回コミット作成)

- [ ] **Step 1: `git init` でリポジトリ作成**

```powershell
cd D:\aidlc
git init -b main
```

Expected: `Initialized empty Git repository in D:/aidlc/.git/` 相当の出力。

- [ ] **Step 2: user.name / user.email がローカル/グローバルで設定済みか確認**

```powershell
git config user.name
git config user.email
```

Expected: それぞれ非空。
未設定の場合: ユーザーに確認。例:
```powershell
git config --local user.name "Yohei Muto"
git config --local user.email "yohei.muto@ctc-g.co.jp"
```

- [ ] **Step 3: 明示的にステージング (CLAUDE.md の指針通り、`-A` / `.` は使わない)**

```powershell
git add CLAUDE.md README.md THIRD_PARTY_NOTICES.md .gitignore .aidlc-rule-details LICENSES docs
```

- [ ] **Step 4: ステージング内容を確認**

```powershell
git status
```

Expected: 上記すべてが `new file:` として並び、Untracked files が空。
`Untracked files:` に何か残っていれば、計画外のファイル。確認して必要に応じて `git add` するか `.gitignore` に追加。

- [ ] **Step 5: 初回コミット**

```powershell
git commit -m "chore: bootstrap hackathon-aidlc with AI-DLC workflow rules (v0.1.8)"
```

Expected: コミットハッシュが表示される。

- [ ] **Step 6: ログ確認**

```powershell
git log --oneline
```

Expected: 1行、メッセージが `chore: bootstrap hackathon-aidlc with AI-DLC workflow rules (v0.1.8)`。

(初回コミットがここで完了)

---

## Task 12: push 直前 — remote が空であることを再確認 (spec 3.7)

**Files:** (確認のみ)

- [ ] **Step 1: remote の現在状態を取得**

```powershell
$repoState = gh repo view muto0124/hackathon-aidlc --json isEmpty | ConvertFrom-Json
"isEmpty = $($repoState.isEmpty)"
```

Expected: `isEmpty = True`。

- [ ] **Step 2: 空でなかった場合の abort**

```powershell
if (-not $repoState.isEmpty) {
    Write-Error "Remote repo is not empty. Aborting push to avoid history conflict. Run 'git pull --rebase origin main' manually after reconciling, or coordinate with the user about how to proceed."
    # ここで処理を中断し、ユーザーに状況を報告
}
```

`isEmpty = False` の場合: ユーザーに状況を伝え、手動マージ判断を仰ぐ。本計画はこの時点で abort。本タスク以降を実行しない。

(コミット不要)

---

## Task 13: GitHub remote 登録 + 初回 push

**Files:**
- Modify: `D:\aidlc\.git\config` (remote 追加)

- [ ] **Step 1: `origin` remote を追加**

```powershell
git remote add origin https://github.com/muto0124/hackathon-aidlc.git
git remote -v
```

Expected: 2 行 (fetch / push) で URL が一致。

- [ ] **Step 2: main を push**

```powershell
git push -u origin main
```

Expected: `Branch 'main' set up to track remote branch 'main' from 'origin'.` のような出力で成功。

失敗時の典型パターン:
- `non-fast-forward` → Task 12 で空判定済みでこれが起きるなら、判定後に誰かが追加した。abort してユーザーに報告
- 認証エラー → `gh auth login` を再度依頼

- [ ] **Step 3: GitHub 側に反映されているか確認**

```powershell
gh repo view muto0124/hackathon-aidlc --json defaultBranchRef,isEmpty
```

Expected: `{"defaultBranchRef":{"name":"main"},"isEmpty":false}`。

(push 完了)

---

## Task 14: 自動検証の最終チェック

**Files:** (検証のみ)

- [ ] **Step 1: ローカル git 状態がクリーン**

```powershell
git status
```

Expected: `nothing to commit, working tree clean`。

- [ ] **Step 2: remote 状態の最終確認**

```powershell
git remote -v
git log --oneline
git ls-remote origin main
```

Expected:
- `origin` の URL が `https://github.com/muto0124/hackathon-aidlc.git`
- `git log --oneline` で初回コミットが見える
- `git ls-remote origin main` で同一コミット ID が表示される

- [ ] **Step 3: 自動検証チェックリスト (spec 7.1) の最終一括確認**

Task 10 で確認済みの項目に加えて:
```powershell
git status
git log --oneline | Measure-Object -Line
gh repo view muto0124/hackathon-aidlc --json defaultBranchRef,isEmpty
```

Expected: clean / 1 line / `{"defaultBranchRef":{"name":"main"},"isEmpty":false}`。

(コミット不要 — 自動検証ここまで)

---

## Task 15: 手動検証ハンドオフ (spec 7.2)

**Files:** (なし — ユーザー手動操作)

- [ ] **Step 1: ユーザーへ手動検証依頼を提示**

エージェントから以下を案内:

> セットアップの自動部分は完了しました。以下の**手動検証**を新しいターミナル/Claude Code セッションでお願いします:
>
> 1. PowerShell で `cd D:\aidlc` してから `claude` を新規起動 (現在のセッションは終了せず別ウィンドウでも可)
> 2. 起動直後にシステムリマインダーで `CLAUDE.md` が active instructions として読み込まれていることを確認 (または `/config` で確認)
> 3. 軽いプロンプト `Using AI-DLC, hello — どんなフェーズが利用可能ですか?` を投げ、AI-DLC が起案/構築 (INCEPTION/CONSTRUCTION) のような構造化された応答を返すことを確認
> 4. 上記が想定通りなら本セットアップは完全完了

- [ ] **Step 2: 手動検証で問題があった場合の切り分けガイドをユーザーに提示**

不具合パターン:
- **CLAUDE.md が読み込まれていない:** ファイル配置と BOM を再確認 (`[System.IO.File]::ReadAllBytes("D:\aidlc\CLAUDE.md")[0..2]` が `239,187,191` なら BOM あり → Task 3 を再実行)
- **`Using AI-DLC, ...` が起動しない:** `.aidlc-rule-details/` がコピーされているか (`Get-ChildItem D:\aidlc\.aidlc-rule-details -Recurse -Depth 2`)、CLAUDE.md 内に詳細ルールへの参照があるか確認
- **`/config` で active instructions に含まれない:** Claude Code を `D:\aidlc` で起動しているか確認 (別ディレクトリで起動すると別の CLAUDE.md が選ばれる)

(本タスク完了でセットアップ全体が完了)

---

## Self-Review (作成時にエージェントが完了済み)

**1. Spec coverage:** Spec の各セクション/要件と Task の対応:

| Spec section | Task |
|--------------|------|
| 1 Purpose / 2 In scope (起動確認含む) | Task 0–15 全体、特に Task 15 |
| 3.1 Claude Code 単独 | Task 3 (CLAUDE.md のみ生成、他プラットフォーム用ファイル無し) |
| 3.2 extensions 含むフル装備 | Task 4 Step 3 |
| 3.3 リリース zip | Task 2 |
| 3.4 git init + remote | Task 11, 13 |
| 3.5 root LICENSE 不配置 | Task 10 Step 2 (Test-Path で False 期待) |
| 3.6 UTF-8 no BOM | Task 3, 6, 7, 8 (生成時) + Task 10 Step 3 (一括検証) |
| 3.7 push 前 remote 空判定 | Task 12 |
| 4 ディレクトリ構造 | Task 3, 4, 5, 6, 7, 8 + Task 10 Step 1 |
| 5.1 CLAUDE.md 内容 | Task 3 |
| 5.2 README.md 内容 | Task 6 |
| 5.3 THIRD_PARTY_NOTICES.md 内容 | Task 7 |
| 5.4 LICENSES/awslabs-aidlc-workflows-MIT-0.txt 取得 | Task 5 |
| 5.5 .gitignore 内容 | Task 8 |
| 6 実行ステップ | Task 1–13 |
| 7.1 自動検証 | Task 10, 14 |
| 7.2 手動検証 | Task 15 |
| 8 Risks | Task 0 (前提)、Task 5 (LICENSE フォールバック)、Task 9 (一意 temp)、Task 12 (空判定)、Task 15 (smoke test) |

すべての spec 要件に対応する Task が存在する。

**2. Placeholder scan:** `TBD`/`TODO`/「適切なエラーハンドリング」「上記と同様」等のプレースホルダなし。各 Step に実コマンドを記載。

**3. Type/Path consistency:** ファイルパス・変数名・コミットメッセージの整合性を確認。

- `$tempBase` は Task 1 で定義し Task 9 まで一貫
- 生成ファイルパスは spec の Section 4 と完全一致
- コミットメッセージは spec の Section 6 と一致

問題なし。
