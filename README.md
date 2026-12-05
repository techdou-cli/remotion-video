# Remotion Video — Agent 驱动的视频生成项目服务

<!-- techdou-show:begin -->

[English](README.en.md)

![Remotion Video 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

把带时间码的 SRT 字幕拆成分镜，生成 React 动画场景并渲染为 MP4。Agent 可以通过模型上下文协议（MCP）提交任务，用户可以在本机控制台查看进度和产物。

改编自 B 站 [YangAgent](https://space.bilibili.com/) 分享的 Remotion 视频生成方案，扩展了 MCP 和异步任务队列。

## 快速开始

需要 Node.js 18 或更新版本。可选配音依赖 Python 3.9 或更新版本，合并语音需要 ffmpeg。服务端使用 SQLite（`better-sqlite3`）、Express 和 `@modelcontextprotocol/sdk`。

### 安装

```bash
git clone https://github.com/techdou/remotion-video.git
cd remotion-video
npm install
cd web-ui && npm install && cd ..
cd template && npm install && cd ..
```

### 构建

```bash
npm run build
npx esbuild web-ui/public/app.jsx --bundle --format=iife --jsx=transform \
  --outfile=web-ui/public/app.js
```

### 启动

在一个终端运行 `node dist/index.js`，启动 API、Worker 和 Web 控制台，打开 `http://127.0.0.1:3210`。Agent 从另一进程运行 `node dist/mcp.js`，通过标准输入输出连接 MCP 服务。

## 从字幕到视频

将 SRT 文件的绝对路径交给 Agent。Agent 按 [SKILL.md](SKILL.md#main-workflow) 初始化项目，生成 `storyboard.json` 和各分镜的 `SceneXXX.tsx`，生成场景注册表并校验。默认模板为 1920 × 1080、30 fps。校验通过后，在生成的项目目录中渲染。

```bash
npx remotion render Main out/output.mp4
```

`Main.tsx` 和 `Root.tsx` 属于宿主层，常规流程应保留。`generated-scenes.ts` 由脚本生成。改模板或重渲染时，参见[模板切换](references/theme-template-switching.md)和[调试与重渲染](references/debug-and-rerender.md)。

## 可选配音

复制 [`.env.example`](.env.example) 为本机 `.env`，按服务设置 `TTS_PROVIDER`。启用配音时，字幕文本会交给所选服务。

| Provider | 配置 |
| --- | --- |
| `openai`（默认） | OpenAI 语音接口或兼容平台，设置 `TTS_API_KEY`、`TTS_BASE_URL`，按需设置 `TTS_MODEL` 和 `TTS_VOICE` |
| `mimo` | 小米 MiMo Chat Completions 接口，设置 `MIMO_API_KEY`，其余选项见配置模板 |
| `edge` | 本机安装 `edge-tts` 客户端，无需 API Key，输出 MP3 |

[语音合成和合并脚本](tts/)按 SRT 的起始时间放置各段配音。配音超出该段时长会提示，音频保留原长。

## 服务与产物

- [MCP 服务](server/mcp/index.ts)提供 17 个工具，包括 `get_project_context`、`get_capabilities`、`start_run`、`get_run_status`、`cancel_run`、`list_artifacts`、`set_artifact_status` 和 `test_provider`。长任务提交后返回 `runId`，可查状态或取消。
- [核心服务](server/core/)把任务保存在 SQLite，记录 Worker 租约和心跳，并在重启时恢复或标记超时任务。脚本、配音和渲染由各自的 Provider 封装。
- [Web 控制台](web-ui/)显示项目、流程、任务和产物版本，也能查看服务能力并配置配音。产物记录其来源任务、父版本和当前状态。
- [项目模板](template/)、[工作流脚本](scripts/)和 [Remotion 编写规则](rules/)用于创建和校验项目。

Domain Service 仅绑定 `127.0.0.1`，跨源请求仅允许本机来源。服务校验项目路径，读取配置时对密钥脱敏。

## 测试

```bash
npx tsx --test server/core/tests/storage.test.ts server/core/tests/advanced.test.ts
```

覆盖项目存储、任务生命周期、并发版本校验、Worker 租约、崩溃恢复及 Provider 错误处理。

## 许可

[MIT](LICENSE) © 2026 [techdou](https://github.com/techdou)
