# 🤖 LLM 新聞摘要小程式 (AI News Summarizer)

本專案為人工智慧應用實作作業，透過 Python 呼叫 Google Gemini API（`gemini-3.5-flash-lite`）對科技新聞進行自動化重點摘要，並採用 **Streaming（串流輸出）** 技術即時呈現生成過程，最後透過 GitHub Actions 自動部署至 GitHub Pages。

---

## 🛠️ 專案結構與技術規格
- **程式語言**：Python 3.10+
- **核心套件**：`google-genai`、`python-dotenv`
- **套件管理**：`uv` (`pyproject.toml`)
- **自動化部署**：GitHub Actions (`deploy.yml`) -> GitHub Pages
- **資安防護**：使用 `.env` 存放 API 金鑰，並透過 `.gitignore` 排除避免金鑰外洩

---

## 🚀 執行步驟

1. **安裝依賴套件（使用 uv）**
   ```bash
   uv sync
