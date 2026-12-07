# 乐器音色性格、演奏技法与配器避坑手册

编曲的高级感往往不在“乐器多”，而在**选对精确音色、明确演奏技法（Articulation）并避免频段打架**。本手册提供可直接用于编曲蓝图与 Suno 声学提示词的精准音色词典。

---

## 一、键盘音色矩阵

| 乐器音色 | 情绪性格与适用风格 | Suno 英文精准描述 |
| :--- | :--- | :--- |
| **Felt Piano（毛毡立式钢琴）** | 极私密、温暖、带木槌轻响，适合回忆开场、极简 Art-Pop、主歌叙事 | `intimate Felt Piano with soft hammer warmth` |
| **Acoustic Grand Piano（原声三角钢琴）** | 宽阔、透亮、有宏大感，适合副歌爆发、现代港乐、电影感 Pop-Rock | `bright resonant acoustic grand piano` |
| **Rhodes Mk1（电钢）** | 温润钟琴感、微醺丝滑，适合 R&B、Neo-Soul、City Pop、深夜都会 | `lush vintage Rhodes electric piano seventh and ninth voicings` |
| **Wurlitzer 200A（电钢）** | 比 Rhodes 更亮、带微破音颗粒感，适合 Pop-Soul、Funk-Pop、俏皮反讽 | `warm slightly gritty Wurlitzer electric piano` |
| **Hammond Organ（复古风琴）** | 温暖浑厚铺底，适合 6/8 Soul-Rock、福音感副歌托底 | `subtle warm vintage Hammond organ swell` |

---

## 二、吉他与贝斯音色矩阵

- **吉他**：
  - **尼龙弦木吉他（Nylon-String Acoustic）**：清雅温润、略带呼吸感，适合 Bossa-Nova、拉丁 Tropical、极简诗意民谣（`fingerpicked nylon-string acoustic guitar`）。
  - **钢弦木吉他（Steel-String Acoustic）**：清脆有推进感，适合有机 Pop-Rock、民谣灵魂乐（`crisp strummed steel-string acoustic guitar`）。
  - **清音电吉他切音（Clean Funk Chops）**：干脆弹跳，适合 Funk-Pop、City Pop、香港都会放克（`crisp muted clean electric guitar funk chops`）。
  - **微颤音清音电吉他（Tremolo Clean Guitar）**：复古摇曳、电影感极强，适合 6/8 Soul-Rock 与独立流行（`shimmering clean electric guitar with subtle tremolo`）。
- **贝斯**：
  - **平卷弦电贝斯（Flatwound P-Bass）**：厚暖、木质感、不刺耳，适合 Neo-Soul、复古流行、国民有机乐队（`warm vintage flatwound bass guitar`）。
  - **击弦贝斯（Slap Bass）**：高能量弹跳、俏皮昂贵，适合 Electro-Funk / Disco-Pop（`punchy melodic slap electric bassline`）。
  - **原声立式贝斯（Upright Bass）**：温润贴耳、爵士民谣质感（`warm acoustic upright bass`）。
  - **滑音 808 Sub（Gliding 808 Sub）**：暗沉现代低频，适合 Ambient R&B / Trapsoul（`deep gliding 808 sub-bass`）。

---

## 三、鼓组、管弦与民乐精确区分

- **鼓与打击乐**：
  - `live-room acoustic drums`（自然房间混响真鼓，2025–2026 主流有机流行首选）
  - `dry crisp rimshot`（贴耳干脆边击，都市 R&B / 悬疑滴答感）
  - `brushed snare`（鼓刷轻扫，私密 Bridge / 爵士微醺）
  - `live congas, timbales, shakers`（拉丁热带有机律动）
  - `deep resonant Chinese bass drum & frame drum`（新古典国风，**严禁使用廉价塑料古风电子鼓**）
- **管弦与铜管**：
  - **Solo Cello（独奏大提琴）** 极私密、带弓弦颗粒感；**String Quartet（弦乐四重奏）** 精致现代港乐；**Warm French Horn Pad（温暖圆号长音）** 用于高潮史诗开阔感；**Muted Trumpet / Brass Stabs** 用于 Pop-Soul / Funk / 拉丁轻快点缀。
- **中国民乐精确区分（严禁混用）**：
  - **竹箫（Bamboo Xiao Flute）**：低沉、苍凉、带气声孤寂感，适合夜色、旧事、古风悲情。
  - **竹笛（Bamboo Dizi）**：明亮、高亢、江湖侠气，适合明快或激昂场景。
  - **古筝（Guzheng）**：善用泛音与低音滑弦营造水墨留白，避免从头到尾密集乱扫。
  - **琵琶（Pipa）**：点状颗粒感极强，适合切分节奏与叙事推进。
  - **二胡（Erhu）**：情绪浓度极高，只作克制对位或 Bridge 情绪点睛，切忌全曲拉满显得苦情廉价。

---

## 四、配器频段打架避坑清单（Orchestration Guardrails）

1. **Solo 大提琴 vs. 男中音主唱**：两者同处中低频核心区，容易浑浊打架；有男中音主唱时，大提琴应让位至**气口空拍**或拉高至**中高频歌唱音区**。
2. **重失真摇滚吉他 vs. 九和弦电钢**：高增益失真会直接吞掉 Rhodes/Wurlitzer 精致的七/九和弦泛音；需要和声色彩清晰时，电吉他保持清音或轻微过载（edge-of-breakup）。
3. **钢弦吉他扫弦 vs. 古筝高频**：同为高频拨弦类乐器，同时密集演奏极易显得杂乱，通常二选一或严格错开声像与段落。
4. **主副歌音色升级（换乐器比调音量高级）**：主歌用 Felt Piano / 闷音吉他 / Rimshot，副歌切换为 Acoustic Grand Piano / 开放扫弦 / 完整真鼓与铜管，不动声色就拉出电影级动态反差。
