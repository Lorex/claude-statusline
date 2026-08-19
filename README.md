# claude-statusline

Claude Code 的 status line 腳本，Powerlevel10k 風格的三行版面。

```
💛 Opus 5 (1M context) · xhigh │ 📁 my-project │ ⚡ main ✗ │ ████░░░░░░ 42% (84.0k/200.0k) │ $0.83 │ ⏳ 5h 2% (4h45m) · 1w 3%
｜幫我把目前的 statusline 推上 GitHub
⏱  1h 12m [2 sessions]
```

## 版面

### 第一行 — 狀態摘要

| 區段 | 說明 |
| --- | --- |
| `💛 Opus 5 (1M context) · xhigh` | 模型名稱 + reasoning effort。圖示依模型切換：Opus 💛 / Sonnet 💠 / Haiku 🌸 / Fable 💜 / 其他 🔷 |
| `📁 my-project` | 專案目錄的 basename |
| `⚡ main ✗` | git 分支。工作區乾淨為綠色；有未提交變更轉金色並附 `✗` |
| `████░░░░░░ 42% (84.0k/200.0k)` | context window 用量進度條與 token 數 |
| `$0.83` | 本 session 累計花費 |
| `⏳ 5h 2% (4h45m) · 1w 3%` | 5 小時額度（含重置倒數）與週額度 |

百分比配色一致：`< 60%` 綠、`60–80%` 金、`> 80%` 紅。

### 第二行 — 最後一則使用者指令

從 transcript 取最後一則真實使用者訊息，最多 3 行、每行截斷至 80 字。工具結果、meta 訊息、sidechain 與 XML/JSON 形狀的內容會被濾掉。

### 第三行 — 當日累計使用時間

跨 session 統計當天實際互動時間。心跳間隔超過 10 分鐘視為中斷、不計入；同時有多個 session 活躍時附上 `[N sessions]`。

## 安裝

需要 `bash`、`jq`、`git`、`curl`；支援真彩色（truecolor）的終端機顯示效果最佳。

```bash
curl -fsSL https://raw.githubusercontent.com/Lorex/claude-statusline/main/statusline.sh \
  -o ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

在 `~/.claude/settings.json` 加入：

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash \"$HOME/.claude/statusline.sh\""
  }
}
```

## 資料來源

大部分欄位直接來自 Claude Code 由 stdin 餵入的 session JSON payload（模型、目錄、cost、context window、rate limits）。兩項例外：

- **模型專屬的週額度**：payload 只提供 `weekly_all`；若要顯示綁定當前模型的 bucket，腳本會呼叫 OAuth usage API（60 秒 TTL 快取、2 秒 curl 逾時）。存取 token 於執行時從 macOS keychain 讀取，失敗則退回 `~/.claude/.credentials.json`。任何一步失敗都靜默降級回 payload 的數字，不會讓狀態列出錯。
- **context 用量的 fallback**：payload 缺欄位時改由 transcript JSONL 的最後一筆 usage 推算。

腳本本身不含任何憑證。

## 效能考量

狀態列每次刷新都會執行，因此：

- git 分支與 dirty 狀態走 5 秒 TTL 快取，並以目錄為 key
- git 一律加 `--no-optional-locks`，避免與其他 git 操作互相卡鎖
- OAuth usage 查詢有 60 秒 TTL 與 2 秒逾時；keychain 讀取以 `alarm 2` 包住，防止 GUI 授權對話框卡死狀態列
- stdin 的簡單欄位以單一 `jq` 呼叫批次取出，用 `\x1f`（unit separator）分隔而非 tab —— tab 屬於 IFS 空白字元，空欄位會塌陷並讓後續欄位全部位移

## 除錯

每次執行都會把收到的 payload 寫到 `~/.claude/cache/last_payload.json`，可用來確認實際可用的欄位，或離線重跑：

```bash
bash ~/.claude/statusline.sh < ~/.claude/cache/last_payload.json
```

## 參考

版面構想參考 [jackle.pro — Claude Code Status Line](https://jackle.pro/articles/claude-code-status-line)。
