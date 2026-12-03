# Human V1.0 — Carbon-Based Agent Launchpad

> 不是更聪明，是更懂怎么管住 AI。

一套苹果发布会风格的「人脑大模型」官宣网站与 Artificial Analysis v5.0.1 跑分榜单卡片生成器。专为独立开发者与 AI 工程从业者设计，自带 **Deploy Your Own Brain** Agent 裂变提示词闭环。

## 在线预览

- **发布会官网**：`https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/`
- **跑分榜单卡片生成器**：`https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/card.html`

## 核心组成

| 文件 | 作用 |
| --- | --- |
| `index.html` | Human V1.0 发布会官网（跑分对标、碰基功耗模式、防破产 ROI 计算器、One More Thing 与裂变部署区） |
| `card.html` | Artificial Analysis v5.0.1 榜单卡片生成器，支持实时重排、Neon 认证印章与 2x 高清 PNG 导出 |
| `prompt.md` | 丢给任意 AI / Agent 的通用评测与发推提示词 |

## 玩法：30 秒发布你的「人脑大模型」

1. 打开 [`prompt.md`](./prompt.md) 复制完整提示词。
2. 丢给你的日常主力 AI 或 Agent（ChatGPT / Claude / Gemini / Cursor / OpenClaw 等）。
3. AI 会基于你的过往协作记录，为你评估 **裸考分数** 与 **挂载外挂后的等效 Intelligence Index**，生成同款榜单卡片与官宣推文。
4. 导出高清卡片，发推寻找需要人形 Harness 的老板。

## 本地运行

纯静态零依赖，直接用浏览器打开 `index.html` 或 `card.html` 即可；如需本地预览可运行：

```bash
python -m http.server 8080
```

## 部署说明

仓库已内置 `.github/workflows/pages.yml`。推送到 `main` 分支后，在 GitHub 仓库 **Settings → Pages → Build and deployment** 中将 Source 设为 **GitHub Actions** 即可自动上线。
