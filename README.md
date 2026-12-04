# 金曲制作机 · Hit Song Maker

面向华语及英语流行市场的原创流行音乐创作插件（Antigravity Plugin / Agent Skill），集成了 A&R 市场洞察、词曲创作、声乐指导、编曲制作与 Suno 提示词工程。

## 包含内容

- **Skill (`hit-song-maker`)**：
  - **市场与情绪洞察**：按需检索华语、欧美等市场流行趋势，提炼真实情绪切口与反常识观察。
  - **原创歌词与 A&R 自检**：拒绝陈词滥调与翻译腔，注重意象、情绪弧线、Hook 记忆点与可唱性。
  - **声乐与演唱指导**：推荐声线定位、分段情绪处理、咬字与气息细节。
  - **编曲与制作方案**：提供 BPM、拍号、调性起点、乐器进出动态与混音质感建议。
  - **Suno 提示词**：输出干净、可直接复制的英文 Style Prompt 与独立歌词区。

## 安装方式

### 方式一：Antigravity 全局安装（推荐）

直接克隆到 Antigravity 的全局插件目录，重启或下一轮对话即自动生效：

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
- 「`/hit-song-maker` 根据近期欧美流行趋势，创作一首英语原创单曲，并附带完整 Suno Style Prompt」
- 「`/hit-song-maker` 这段副歌感觉太俗套了，帮我做一次 A&R 诊断并重写，同时给出演唱和编曲建议」
