# 金曲制作机 · Hit Song Maker (`v2.5.0`)

面向 **华语 / 英语 / 韩语 / 日语 / 西语** 等多语种流行市场的原创音乐创作插件（Antigravity Plugin / Agent Skill），将 **音乐理论作曲思维（和声色彩、旋律轮廓、律动口袋、动态编曲）** 与 **A&R 流行市场洞察、Suno 声学转译工程** 融合为一，兼顾高音乐性与大众传唱度。

## 核心能力

- **精确乐器音色与配器避坑**：覆盖键盘（Felt Piano / Grand / Rhodes / Wurlitzer）、吉他、贝斯（平卷弦 / Slap / Upright）、鼓组、管弦与民乐（竹箫 vs. 竹笛区分）的精确音色性格与频段避让，大幅拉高编曲蓝图与 Suno 出片质感。
- **流行文化与听歌场景洞察**：按通勤、开车、KTV、短视频自然切片、全场景破圈等真实场景设计结构与多层情绪投射，覆盖华语/粤语/英语/日语/韩语/西语审美基因，严守“反廉价热梗”红线。
- **人类词曲高阶技法（打破 AI 模板）**：内置具象成语活用与拆骨翻新、甜曲冷词（词曲反讽）、同一句副歌三次变味、奇数乐段与刻意脱韵、反逻辑意识流跳跃，以及拒绝强行和解的悬空结局设计。
- **反俗五律与高级诗意中线**：兼顾“去俗清冷”与“歌词美感”——通过朋友圈文案测试、剥除自我感动人设、反四层糖浆叠浇、七分写满留三分余味；同时严防掉入“二手网文感伤”或“琐碎大白话段子”两极，坚持大众光影意象、4–9 字极简炼字与鲜活「我/你」对话感。
- **粤语港乐深度适配**：严守真实粤拼押韵、协音与入声字金石感，规避普通话硬套与异义词陷阱。
- **80% 流行骨架 + 20% 音乐惊喜**：内置分风格和声色板（模态借用 `IV -> iv`、`bVI/bVII`、延伸音 7/9/11、固定低音蓄力、副属与经过减七和弦、克制转调），告别平庸口水歌，同时避免晦涩炫技。
- **词曲同步与真人气口工程**：先定音区阶梯（Verse → Pre-Chorus → Chorus 开口元音大跳）、长短句呼吸留白、高音前深气口与器乐/和声接力，再落笔写词；面向真人录制时支持输出带 `∨ / '` 气口标记的演唱版歌词。
- **双轨输出（给人 × 给 Suno）**：
  - 给创作者 / DAW / 乐手：清晰呈现调式、和声进行、旋律跳进、律动 Pocket 与频段动态蓝图；
  - 给 Suno：自动将乐理转译为高执行率的英文声学 Style Prompt + 轻量歌词动态标签与括号和声。
- **多语种母语化原创**：覆盖华语、英语、韩语、日语、西语五大市场，遵循各语种真实口语、韵律与流行结构，拒绝翻译腔与陈词滥调。
- **双维 A&R 诚实自检**：同时审视“词曲流行传播度”与“音乐性/可唱性风险”，不吹嘘爆款。

## 目录结构（Progressive Disclosure）

```text
hit-song-maker/
├── plugin.json
├── README.md
├── LICENSE
├── assets/logo.svg
└── skills/hit-song-maker/
    ├── SKILL.md                                # 精炼主流程与双维 A&R 规则
    └── references/
        ├── poetics_and_imagery.md              # 现代歌词诗学、三砍炼字法、人称对话与陈词升维
        ├── human_craft_techniques.md           # 人类词曲高阶技法：成语翻新、甜曲冷词、三次变味、反工整与悬空结局
        ├── harmony_and_melody.md               # 分曲风和声色板、调式情绪/拍号曲式、旋律与真人气口
        ├── instruments_and_timbre.md           # 精确乐器音色矩阵、中西乐器区分、频段打架避坑与 Suno 音色词典
        ├── groove_and_arrangement.md           # 律动 Pocket、器乐动机、频段留白与动态能量曲线
        ├── pop_culture_and_contexts.md         # 听歌场景结构设计、跨语种文化审美图谱与反廉价热梗红线
        └── suno_theory_translation.md          # 乐理 → Suno 声学词典与元标签牵引指南
```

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

或直接复制 `skills/hit-song-maker/` 整个目录（含 `SKILL.md` 与 `references/`）到对应工具的 skills 目录。

## 使用方法

安装完成后，在对话中直接输入 `/hit-song-maker` 触发：

- 「`/hit-song-maker` 写一首兼具爵士和声高级感与高传唱度的华语都市流行歌，附音乐理论蓝图、完整歌词与 Suno 提示词」
- 「`/hit-song-maker` 结合当下全球流行趋势，写一首最有爆款潜质的英语或西语流行单曲」
- 「`/hit-song-maker` 写一首适合日本主流流媒体榜单的疾走感 J-Pop Rock，附 Suno Style Prompt」
- 「`/hit-song-maker` 这段副歌和声和词都太套路了，帮我做一次词曲与乐理双维诊断并重写」

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用、修改与二次分享。
