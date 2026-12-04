# 金曲制作机 · Hit Song Maker

面向 **华语 / 英语 / 韩语 / 日语 / 西语** 等多语种流行市场的原创音乐创作插件（Antigravity Plugin / Agent Skill），集成了 A&R 市场洞察、地道母语词曲创作、声乐指导、编曲制作与 Suno 提示词工程。

## 包含内容

- **Skill (`hit-song-maker`)**：
  - **多语种母语化创作**：支持华语、英语、韩语、日语、西语等市场原创，遵循各语种真实口语、韵律与流行结构，拒绝翻译腔与陈词滥调。
  - **市场与情绪洞察**：按需检索华语、欧美、韩国、日本、拉美等市场最新榜单与流媒体趋势，区分数据事实与创作判断。
  - **原创歌词与诚实 A&R 自检**：注重具体意象、情绪弧线、Hook 记忆点与可唱性，主动指出旋律与制作风险。
  - **声乐与编曲制作方案**：提供声线定位、分段唱法、BPM、乐器动态布局与混音质感建议。
  - **Suno 提示词工程**：输出干净、可直接复制的英文 Style Prompt（含多版本方向）与独立结构化歌词区。

## 安装方式

### 方式一：Antigravity 全局安装（推荐）

直接克隆到 Antigravity 的全局插件目录，下一轮对话即自动生效：

```bash
git clone https://github.com/yangsong0626/hit-song-maker.git ~/.gemini/config/plugins/hit-song-maker
```

如果你安装了 Antigravity CLI (`agy`)，也可以通过 CLI 安装本地克隆目录：

```bash
git clone https://github.com/yangsong0626/hit-song-maker.git
agy plugin install ./hit-song-maker
```

### 方式二：项目级安装（团队共享）

将仓库放入项目根目录的 `.agents/plugins/hit-song-maker`：

```bash
git clone https://github.com/yangsong0626/hit-song-maker.git .agents/plugins/hit-song-maker
```

### 方式三：其他兼容 Agent Skills 的工具

支持开放 Agent Skills 标准的工具（如 Claude Code、Cursor、Gemini CLI 等）可直接添加：

```bash
npx skills add yangsong0626/hit-song-maker
```

或直接复制 `skills/hit-song-maker/SKILL.md` 到对应工具的 skills 目录。

## 使用方法

安装完成后，在对话中直接输入 `/hit-song-maker` 触发，或直接描述你的创作需求：

- 「`/hit-song-maker` 写一首适合都市深夜听的华语 R&B 原创歌，不要鸡汤和老套意象，给我完整歌词和 Suno 提示词」
- 「`/hit-song-maker` 结合当下全球流行趋势，写一首最有爆款潜质的英语或西语流行单曲」
- 「`/hit-song-maker` 写一首适合日本主流流媒体榜单的疾走感 J-Pop Rock，附 Suno Style Prompt」
- 「`/hit-song-maker` 这段副歌感觉太俗套了，帮我做一次 A&R 诊断并重写，同时给出演唱和编曲建议」

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用、修改与二次分享。
