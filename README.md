# MelRain

Independent developer. I build AI products with coding agents: Claude Code, Codex and OpenClaw.

I write the spec and the constraints, review the diff and ship. Agents write most of the code.

## How I work

- Claude Code and Codex write code, run tests and review changes, usually from a written spec.
- OpenClaw runs long-lived assistants on my own machines and connects them to chat and local tools.
- I write skills (SKILL.md) and MCP servers so agents get the rules and tools a project needs.

## Stack

- Agents: Claude Code, Codex, OpenClaw, MCP, Claude Agent SDK
- App: TypeScript, Next.js, React, Tailwind CSS, NestJS, Tauri 2, React Native
- Data: PostgreSQL, Prisma, Drizzle, Redis, BullMQ, WebSocket
- Models: Claude, GPT, DeepSeek, Qwen, Gemini, MiniMax
- Infra: Docker Compose, systemd, Caddy, Cloudflare Tunnel, Tailscale

## Projects

Most product repos are private. Public repos are linked.

- [film-skill](https://github.com/Melrain/film-skill): SKILL.md library for video agents. Covers video parsing, script continuation, beat boards, shot images and character lock.
- Lumina: canvas AI video workbench with text, image and video nodes, MiniMax models and FFmpeg render.
- legal-app: case files to OCR and LLM extraction to an element-based court complaint (要素式起诉状), with sources kept.
- court_room_app: text-based first-instance criminal trial simulation. The model plays judge, prosecutor and witnesses; verdict logic is plain code.
- kids-english: realtime voice English classroom for young learners on Doubao realtime voice.
- [xiaozhi-local-server](https://github.com/Melrain/xiaozhi-local-server): local OTA and WebSocket server for XiaoZhi ESP32 voice devices, bridged to Qwen-Omni Realtime.
- translate_app: realtime Chinese to Burmese voice translation on Gemini Live.

## Contact

Email: [yezhenyuyejiali@gmail.com](mailto:yezhenyuyejiali@gmail.com)

---

## 中文

独立开发者，做 AI 产品。日常写作靠 agent harness：Claude Code、Codex、OpenClaw。

我写规格、定约束、审改动、负责上线，代码大部分由 agent 写。

### 工作方式

- Claude Code 和 Codex 写代码、跑测试、做代码审查，通常从一份写好的规格开始。
- OpenClaw 是跑在自己机器上的长期助手，接聊天入口和本地工具。
- 我会写 skill（SKILL.md）和 MCP server，把项目需要的规则和工具交给 agent。

### 技术栈

- Agent：Claude Code、Codex、OpenClaw、MCP、Claude Agent SDK
- 应用：TypeScript、Next.js、React、Tailwind CSS、NestJS、Tauri 2、React Native
- 数据：PostgreSQL、Prisma、Drizzle、Redis、BullMQ、WebSocket
- 模型：Claude、GPT、DeepSeek、Qwen、Gemini、MiniMax
- 运维：Docker Compose、systemd、Caddy、Cloudflare Tunnel、Tailscale

### 项目

产品仓库大多私有，公开仓库已加链接。

- [film-skill](https://github.com/Melrain/film-skill)：给视频 agent 用的 SKILL.md 方法库，含视频解析、剧本续写、分镜节奏、分镜出图、角色定妆。
- Lumina：画布式 AI 视频工作台，文本、图像、视频节点，接 MiniMax 模型，FFmpeg 成片。
- legal-app：案件材料经 OCR 和 LLM 抽取，生成要素式起诉状，抽取结果保留出处。
- court_room_app：中国刑事一审的文字庭审模拟。模型扮演审判长、公诉人和证人，判决逻辑由代码计算。
- kids-english：幼小衔接英语语音课，接豆包实时语音。
- [xiaozhi-local-server](https://github.com/Melrain/xiaozhi-local-server)：小智 ESP32 语音设备的本机 OTA 和 WebSocket 服务，桥接到 Qwen-Omni Realtime。
- translate_app：中缅实时语音翻译，基于 Gemini Live。

### 联系

Email: [yezhenyuyejiali@gmail.com](mailto:yezhenyuyejiali@gmail.com)
