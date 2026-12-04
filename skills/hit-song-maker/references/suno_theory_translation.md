# 乐理 → Suno 听感转译指南

Suno 等 AI 音乐生成引擎对**抽象乐理符号**（如直接写 `Fmaj9 - E7#9b13 - Am11`）响应不稳定，但对**清晰的声学质感、和声色彩描述、演唱动态词以及歌词区结构标签**响应极佳。

使用本对照表，把高水准乐理设计“翻译”成 Suno 听得懂、执行率高的英文 Style Prompt 与歌词区牵引标记。

---

## 一、和声与旋律 → Suno 英文 Style Prompt 转译表

| 乐理设计 | 不要直接这样写进 Style Prompt | 推荐转译为 Suno 高执行率描述 |
| :--- | :--- | :--- |
| 爵士延伸和弦（maj9 / m11 / 13） | `maj9 m11 altered dominants` | `lush jazz-inflected seventh and ninth chord voicings, rich warm Rhodes/piano harmonies` |
| 大四转小四 / 模态借用（`IV -> iv`, `bVI`） | `modal interchange IV to iv` | `bittersweet unexpected harmonic lifts, melancholic warm chord turns` |
| 固定低音蓄力（Pedal Point） | `dominant pedal in pre-chorus` | `building suspenseful pre-chorus with sustained bass tension` |
| 副属七 / 经过减七和弦（华丽过渡） | `secondary dominant #IVdim7` | `sophisticated flowing chord changes, soulful harmonic twists, smooth chromatic bass movement` |
| 副歌大跳高音锚点 | `sixth interval leap on beat 1` | `soaring uplifting chorus melody, expressive upper-register vocal lift, crisp falsetto flips` |
| 克制转调（Final Chorus 升调） | `modulate up a semitone` | `dramatic uplifting key lift into the final chorus, triumphant full-band climax` |
| 微拖拍律动（Laid-back Pocket） | `snare delayed by 18ms` | `laid-back behind-the-beat pocket, swung sixteenth-note neo-soul groove` |
| 器乐签名动机（Signature Riff） | `2-bar motif in Dorian` | `memorable signature clean electric guitar riff, melodic groovy bass fills, call-and-response horn accents` |
| 频段留白与动态对比 | `high-pass at 120Hz, -3dB mid cut` | `intimate dry close-mic verses with sparse instrumentation opening into a wide lush layered chorus` |

---

## 二、歌词区结构标签与牵引技巧（Suno Lyrics Area）

在保持歌词干净可读的前提下，适度使用**轻量、明确的英文结构标签**和**括号和声**，可以有效牵引 Suno 做出编曲留白、乐器过门与高潮跃迁：

1. **轻量动态标签（克制使用，避免塞满长句子）**：
   - `[Intro: warm electric piano riff, tight bass pickup]`
   - `[Verse 1: intimate close-mic, sparse groove]`
   - `[Pre-Chorus: rising tension, drums build, brief pause]`
   - `[Chorus: soaring melody, wide harmonies]`
   - `[Post-Chorus: rhythmic chant, signature guitar riff]`
   - `[Bridge: stripped back, piano and vocal only, bittersweet turn]`
   - `[Final Chorus: quiet opening drop into full-band key-lift climax]`
   - `[Outro: signature riff fades, soft whispered ending]`
2. **人声叠层与回应（括号语法）**：
   - 在副歌或 Post-Chorus 适度加入短促的括号和声或呼应，如 `(ooh, stay right there)`、`(keep the change)`，能显著增强 R&B / Pop-Soul 的制作丰富度。
3. **呼吸留白与节奏暗示**：
   - 用换行和短句拆分制造自然断句与切分，不在同一行塞进过长无呼吸的句子；
   - 中/日/韩歌词中尽量把阿拉伯数字和易误读缩写改写成对应母语读音（如韩语 `삼 분`、日语 `カード` / `タイムライン`）。

---

## 三、Style Prompt 写作纪律

- **简洁有效**：控制在清晰有力的声学描述内（通常 400–750 字符效果最佳），不要堆砌互相矛盾的风格词。
- **必须包含**：核心曲风融合、BPM 与拍号、律动 Pocket、人声声线与演唱层次、标志性乐器与和声色彩、结构动态变化、混音质感、以及明确的排除项（`No ...`）。
- **保持诚实**：始终说明 Suno 不一定每次 100% 精准执行所有转调或细节；建议连抽 2–3 次，优先挑选**副歌旋律跃升最自然、和声色彩最惊艳**的一版，再用 Replace Section 微调局部段落。
