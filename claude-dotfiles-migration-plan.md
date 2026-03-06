# Claude Code 設定檔遷移計畫：iCloud → GitHub Dotfiles

## 背景與決策依據

### 問題
原本的 Claude Code 設定（CLAUDE.md、Skill 設定等）存放在 iCloud，
但在 Claude Code Remote 環境（Linux server）中，iCloud 無法被存取，
造成設定無法跨裝置、跨環境共用。

### 比較

| 面向 | iCloud | GitHub（私有 repo） |
|------|--------|---------------------|
| Claude Code Remote 可讀取 | 否（無掛載） | 是（git clone） |
| 跨裝置同步 | 僅 Apple 生態 | 任何環境 |
| 版本控制 | 無 | 完整 git 歷史 |
| 可程式化部署 | 否 | 是（bootstrap script） |
| 敏感資料風險 | 私有但不可控 | 私有 repo 可控 |

### 結論
將設定遷移至**私有 GitHub repo（dotfiles）**，以 symlink 方式部署到各環境。

---

## 建議的 Dotfiles Repo 結構

```
dotfiles/                          # 私有 GitHub repo（建議命名：dotfiles）
│
├── README.md                      # 說明如何 bootstrap
├── bootstrap.sh                   # 一鍵部署 script
│
├── claude/
│   ├── CLAUDE.md                  # 全域預設指令（跨所有專案生效）
│   ├── settings.json              # Claude Code 全域設定
│   └── skills/                    # 自訂 skill 設定（若有）
│       └── <skill-name>.md
│
└── .gitignore                     # 排除任何含敏感資訊的檔案
```

部署後的對應關係：
```
~/.claude/CLAUDE.md        → dotfiles/claude/CLAUDE.md     (symlink)
~/.claude/settings.json    → dotfiles/claude/settings.json  (symlink)
~/.claude/skills/          → dotfiles/claude/skills/        (symlink)
```

---

## 執行步驟（Break Down）

### Phase 1：準備 GitHub Repo

- [ ] **Step 1-1**：在 GitHub 建立私有 repo，名稱建議為 `dotfiles`
- [ ] **Step 1-2**：在本機 clone 該 repo
  ```bash
  git clone git@github.com:<your-username>/dotfiles.git ~/dotfiles
  ```
- [ ] **Step 1-3**：建立目錄結構
  ```bash
  mkdir -p ~/dotfiles/claude/skills
  touch ~/dotfiles/.gitignore
  touch ~/dotfiles/README.md
  ```

---

### Phase 2：從 iCloud 搬移現有設定

- [ ] **Step 2-1**：找到 iCloud 中現有的 CLAUDE.md
  - 路徑通常在：`~/Library/Mobile Documents/com~apple~CloudDocs/` 下
  - 確認檔案內容後複製到 `~/dotfiles/claude/CLAUDE.md`

- [ ] **Step 2-2**：找到 iCloud 中的 Skill 設定檔
  - 同樣從 iCloud 路徑找到，複製到 `~/dotfiles/claude/skills/`

- [ ] **Step 2-3**：確認現有 `~/.claude/` 目錄內容
  ```bash
  ls -la ~/.claude/
  ```
  - 比對 iCloud 與本機 `~/.claude/` 的差異，確認哪份較新/完整

- [ ] **Step 2-4**：將 `~/.claude/settings.json`（若存在）也複製到 `~/dotfiles/claude/`

---

### Phase 3：設定 .gitignore

- [ ] **Step 3-1**：編輯 `~/dotfiles/.gitignore`，加入以下內容
  ```
  # 絕對不提交
  *.env
  *secret*
  *credential*
  *api_key*
  *token*
  ```

---

### Phase 4：建立 Bootstrap Script

- [ ] **Step 4-1**：建立 `~/dotfiles/bootstrap.sh`，內容如下：
  ```bash
  #!/bin/bash
  set -e

  DOTFILES_DIR="$(cd "$(dirname "$0")" && pwd)"

  echo "==> Linking Claude Code settings..."
  mkdir -p ~/.claude/skills

  ln -sf "$DOTFILES_DIR/claude/CLAUDE.md" ~/.claude/CLAUDE.md
  ln -sf "$DOTFILES_DIR/claude/settings.json" ~/.claude/settings.json

  # Link skills（若有多個 skill 檔案）
  for skill in "$DOTFILES_DIR/claude/skills/"*.md; do
    [ -f "$skill" ] || continue
    ln -sf "$skill" ~/.claude/skills/"$(basename "$skill")"
  done

  echo "==> Done. Claude Code settings linked."
  ```

- [ ] **Step 4-2**：賦予執行權限
  ```bash
  chmod +x ~/dotfiles/bootstrap.sh
  ```

---

### Phase 5：首次部署與驗證

- [ ] **Step 5-1**：備份現有 `~/.claude/` 目錄
  ```bash
  cp -r ~/.claude ~/.claude.backup.$(date +%Y%m%d)
  ```

- [ ] **Step 5-2**：執行 bootstrap script
  ```bash
  ~/dotfiles/bootstrap.sh
  ```

- [ ] **Step 5-3**：確認 symlink 是否正確建立
  ```bash
  ls -la ~/.claude/
  ```

- [ ] **Step 5-4**：啟動 Claude Code，確認全域 CLAUDE.md 和 Skill 設定是否正常載入

---

### Phase 6：推送到 GitHub

- [ ] **Step 6-1**：第一次 commit 並 push
  ```bash
  cd ~/dotfiles
  git add .
  git commit -m "Add Claude Code dotfiles and bootstrap script"
  git push -u origin main
  ```

---

### Phase 7：在新環境使用（日後流程）

每次在新環境（新電腦、新 Remote server）只需：

```bash
git clone git@github.com:<your-username>/dotfiles.git ~/dotfiles
~/dotfiles/bootstrap.sh
```

---

## 注意事項

1. **絕對不要提交**：API keys、tokens、`.env` 檔案、任何含密碼的設定
2. **Repo 必須設為 Private**：CLAUDE.md 可能含有私人工作流程資訊
3. **定期同步**：修改設定後記得 `git push`，保持 dotfiles repo 為最新版本
4. **專案層級 CLAUDE.md**：各個專案 repo 根目錄的 CLAUDE.md 不屬於 dotfiles，繼續放在各自的 repo 中

---

## 快速參考

| 用途 | 存放位置 |
|------|----------|
| 全域 Claude 行為設定 | `dotfiles/claude/CLAUDE.md` → `~/.claude/CLAUDE.md` |
| Skill 設定 | `dotfiles/claude/skills/` → `~/.claude/skills/` |
| 專案特定設定 | 各專案 repo 根目錄的 `CLAUDE.md` |
| 機密資訊 | 永遠不進 git，用環境變數或 secret manager |
