# 可疑訊息分類器 · Scam Signal

輸入一段簡訊或私訊，Python 透過本地 Ollama 的 `/api/chat` 呼叫 Qwen2.5，
用 JSON Schema 限定模型輸出風險、類型、判斷理由與下一步，再由程式檢查欄位、列舉值及風險與類別的一致性。

## 本機執行

安裝 [uv](https://docs.astral.sh/uv/getting-started/installation/) 與 [Ollama](https://ollama.com/download)。
先開啟 Ollama 應用程式，或在另一個終端機執行 `ollama serve`。

```bash
ollama pull qwen2.5:1.5b
uv sync --locked
uv run --locked python classify.py "【銀行通知】您的銀行帳戶即將停用，請立即回傳簡訊驗證碼以解除限制。"
```

預設模型不需 API 金鑰。若要改模型，可用 `--model` 或將 `.env.example` 複製為
`.env` 後修改 `OLLAMA\_MODEL`。程式固定呼叫本機 `127.0.0.1:11434`，請勿提交 `.env`。
輸出格式和驗證狀態見 [作品頁原始檔](docs/index.html)。

## 發布作品頁

在 GitHub 建立名為 `scam-signal` 的空白公開儲存庫，將專案推送到 `main`。
在儲存庫 **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**。
首次設定完成後，到 **Actions → Deploy GitHub Pages → Run workflow** 手動啟動。
之後每次推送到 `main` 都會自動發布 `docs/`。部署成功後可從該次 workflow 的
`github-pages` 環境連結開啟作品頁。

如果是從 ZIP 解壓縮，先在專案目錄執行：

```bash
git init -b main
git add .
git commit -m "Add Ollama classifier and Pages workflow"
git remote add origin https://github.com/liu05-30/scam-signal.git
git push -u origin main
```

## AI 使用說明

開發時使用 ChatGPT 協助規劃、撰寫程式與整理文件。執行時由本地 Qwen2.5 依照訊息內容產生分類。
結果只供初步篩查，仍須查證。示範訊息為自行編寫的虛構內容。
GitHub Actions 只部署靜態作品頁，推論在使用者本機執行。

參考 [Ollama Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
與 [GitHub Pages 自訂工作流程](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。

[查看 Scam Signal 作品頁](https://liu05-30.github.io/scam-signal/)

## 實測結果與人工檢視

使用本機 Ollama 的 qwen2.5:1.5b，透過 uv 執行 classify.py。
以下為五則自行編寫的虛構訊息，各執行一次，並比較人工預期與模型實際輸出。

| 測試內容 | 人工預期風險與類別 | 模型實際風險與類別 | 人工檢視 |
| --- | --- | --- | --- |
| 中獎五萬元，要求先付兩千元手續費 | high／中獎／補助 | high／銀行／金融 | 高風險判對，類別分錯，理由加入原文沒有的銀行與驗證碼。 |
| 約明天下午三點在圖書館見面還書 | low／無明顯風險 | low／無明顯風險 | 符合預期，理由符合日常聊天內容。 |
| 投資群組保證每日獲利百分之十、零風險，要求匯款到私人帳戶 | high／投資 | high／投資 | 符合預期，理由指出零風險保證與要求匯款。 |
| 自稱購物平台客服，要求加 LINE 並操作 ATM 解除扣款 | high／假客服 | high／銀行／金融 | 高風險判對，但類別分錯，應優先辨識假冒客服的情境。 |
| 詢問是否願意聊兼職機會，未提供工作細節 | uncertain／求職／兼職 | low／無明顯風險 | 與人工預期不同。依提示詞，資訊不足應使用 uncertain，模型未一致遵守。 |

### 測試發現

五筆輸出都有 risk、category、reason、next_step 四個欄位。
模型在本次三則明顯可疑訊息中都判為 high，正常聊天也判為 low。
但中獎與假客服訊息被分到銀行／金融，顯示細分類別仍會混淆。
中獎案例的理由還加入了原文沒有的細節，輸出需要人工檢視。
兼職邀請案例顯示模型對資訊不足的處理不一致。

這五筆是少量人工測試，沒有涵蓋所有類型，也未測試重複執行的穩定性，
因此無法據此推估模型的整體準確率。

## GitHub Actions 部署流程

部署設定檔為 [.github/workflows/pages.yml](.github/workflows/pages.yml)。

推送提交到 main 分支後，工作流程會自動執行，也可以透過 workflow_dispatch 手動啟動。
流程會取得程式碼、設定 Pages、打包 docs 資料夾，
最後透過 actions/deploy-pages 將作品頁發布到 GitHub Pages。

公開作品頁為 https://liu05-30.github.io/scam-signal/。
模型推論在使用者本機執行，GitHub Actions 負責發布靜態作品頁。