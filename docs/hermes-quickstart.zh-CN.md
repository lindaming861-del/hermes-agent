# Hermes 快速啟動指南（中文）

> 5 分鐘從零到能對話。適合 WSL / Linux / macOS 新手。

## 1) 安裝

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh
```

## 2) 設定 API Key

選一種：

```bash
# Google Gemini（免費層 1500 req/天）
echo 'GOOGLE_API_KEY=你的key' >> .env

# 或 Anthropic
echo 'ANTHROPIC_API_KEY=sk-...' >> .env
```

`.env` **只放密鑰**，行為設定進 `config.yaml`。

## 3) 啟動

```bash
hermes
```

## 4) 常用指令

| 指令 | 用途 |
|------|------|
| `hermes` | 開始對話 |
| `hermes --model gemini-2.5-flash` | 指定模型 |
| `hermes config get model` | 看當前模型設定 |
| `hermes config set model.default gemini-2.5-flash` | 換預設模型 |
| `hermes tools` | 管理擴展工具 |
| `hermes mcp add <server>` | 加 MCP 伺服器 |

## 5) 進階：換 Provider

```bash
# 看所有可用 provider
hermes config get providers

# 切換到 NVIDIA 免費層
hermes config set model.provider nvidia
hermes config set model.default deepseek-ai/deepseek-v4-pro
```

## 6) WSL 注意事項

- Python 用 `python3`，不是 `python`
- LM Studio 裝在 Windows 端，WSL 透過 `http://172.23.48.1:1234` 存取
- NVIDIA GPU 透通需裝 Windows 版 CUDA driver

## 下一步

- `docs/` 有完整英文文件
- `README.zh-CN.md` 有詳細中文 README
- `AGENTS.md` 是給 AI 貢獻者看的規範（英文）