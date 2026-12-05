# Remotion Video — Agent 驱动的视频生成项目服务

<!-- techdou-show:begin -->

[简体中文](README.md)

![Remotion Video project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Turn a timed SRT file into a storyboard and animated React scenes, then render an MP4. Agents can submit jobs over the Model Context Protocol (MCP), and users can track progress and outputs in a local console.

Adapted from [YangAgent](https://space.bilibili.com/)'s Remotion workflow on Bilibili, with an MCP service and asynchronous job queue.

## Quick start

Requires Node.js 18 or later. Optional voiceover requires Python 3.9 or later, and audio merging requires ffmpeg. The server uses SQLite via `better-sqlite3`, Express, and `@modelcontextprotocol/sdk`.

### Install

```bash
git clone https://github.com/techdou/remotion-video.git
cd remotion-video
npm install
cd web-ui && npm install && cd ..
cd template && npm install && cd ..
```

### Build

```bash
npm run build
npx esbuild web-ui/public/app.jsx --bundle --format=iife --jsx=transform \
  --outfile=web-ui/public/app.js
```

### Start

Run `node dist/index.js` in one terminal to start the API, worker, and web console at `http://127.0.0.1:3210`. The agent connects to the MCP server over standard input and output by running `node dist/mcp.js` in a separate process.

## From subtitles to video

Give the agent the absolute path to the SRT file. Following the [skill workflow](SKILL.md#main-workflow), it initializes a project, builds `storyboard.json` and the `SceneXXX.tsx` components, generates the scene registry, and validates the project. The template defaults to 1920 × 1080 at 30 fps. After validation passes, render from the generated project directory.

```bash
npx remotion render Main out/output.mp4
```

Keep the host files `Main.tsx` and `Root.tsx` intact in the normal workflow. The script generates `generated-scenes.ts`. See [template switching](references/theme-template-switching.md) and [debugging and rerendering](references/debug-and-rerender.md) for those operations.

## Optional voiceover

Copy [`.env.example`](.env.example) to a local `.env` and set `TTS_PROVIDER`. With voiceover enabled, subtitle text goes to the selected service.

| Provider | Configuration |
| --- | --- |
| `openai` (default) | For OpenAI's speech API or a compatible provider, set `TTS_API_KEY` and `TTS_BASE_URL`. Configure `TTS_MODEL` and `TTS_VOICE` as needed. |
| `mimo` | For Xiaomi MiMo's Chat Completions API, set `MIMO_API_KEY` and see the template for other options. |
| `edge` | Install the local `edge-tts` client. It needs no API key and produces MP3. |

The [speech and merge scripts](tts/) place each segment at its SRT start time. A segment that runs long produces a warning and keeps its original length.

## Service and outputs

- The [MCP server](server/mcp/index.ts) exposes 17 tools, including `get_project_context`, `get_capabilities`, `start_run`, `get_run_status`, `cancel_run`, `list_artifacts`, `set_artifact_status`, and `test_provider`. Long jobs return a `runId` for tracking or cancellation.
- The [core service](server/core/) persists jobs in SQLite, tracks worker leases and heartbeats, and recovers or marks timed-out jobs on restart. Separate providers handle workflow scripts, speech, and rendering.
- The [web console](web-ui/) shows projects, pipeline stages, jobs, and artifact versions, and lets you inspect providers and configure voiceover. Artifacts retain their source run, parent version, and current status.
- The [project template](template/), [workflow scripts](scripts/), and [Remotion writing rules](rules/) support project creation and validation.

The domain service binds only to `127.0.0.1` and limits cross-origin requests to local origins. It validates project paths and redacts API keys in configuration responses.

## Tests

```bash
npx tsx --test server/core/tests/storage.test.ts server/core/tests/advanced.test.ts
```

The tests cover project storage, the job lifecycle, concurrent revisions, worker leases, crash recovery, and provider failures.

## License

[MIT](LICENSE) © 2026 [techdou](https://github.com/techdou)
