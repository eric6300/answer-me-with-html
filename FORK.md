# 我的 fork：安裝與維護

這是 [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) 的 fork。所有安裝都從這個 repo（`eric6300/answer-me-with-html`）來，不依賴任何本機檔案，換電腦照下面做即可。

## 新電腦安裝

前置需求：Node.js 20 以上（`node --version`；macOS 可用 `brew install node`）。

### Claude Code（插件，含 `/answer-me-with-html:config`、`/answer-me-with-html:clean`）

```bash
claude plugin marketplace add eric6300/answer-me-with-html
claude plugin install answer-me-with-html@answer-me-with-html
```

裝完開新 session，或在現有 session 執行 `/reload-plugins`。

確認：

```bash
claude plugin list | grep -A3 answer-me-with-html   # 應顯示 enabled
```

### 其他 agent（Codex、Cursor、OpenCode…）

```bash
npx -y skills add eric6300/answer-me-with-html -g -y -a <agent 名稱>
```

agent 名稱見 `npx -y skills add --help`。同一個 agent 只裝一種方式（插件或 skill 擇一），否則會重複載入。

## 更新已安裝的版本

這個 repo 有新 commit 之後（不論是自己改的，或從 upstream 合併來的）：

```bash
claude plugin marketplace update answer-me-with-html
claude plugin update answer-me-with-html@answer-me-with-html
```

## 跟上原作者的更新

需要一份 clone（任何電腦都可以）：

```bash
git clone git@github.com:eric6300/answer-me-with-html.git
cd answer-me-with-html
git remote add upstream https://github.com/QingYunA/answer-me-with-html.git
git fetch upstream
git merge upstream/main
git push origin main
```

也可以不 clone，直接在 GitHub 的 fork 頁面按「Sync fork」。

## 自訂 skill

主要檔案：

- `skills/answer-me-with-html/SKILL.md`：skill 的指示（何時產出頁面、怎麼寫草稿）
- `skills/answer-me-with-html/references/`：設定、程式碼庫、影片相關的補充說明
- `skills/answer-me-with-html/scripts/am.mjs`：已打包的 CLI（由 `npm run build` 從 `src/` 產生，不要手改）

改完 commit、push 到這個 repo，再照「更新已安裝的版本」執行即可。
