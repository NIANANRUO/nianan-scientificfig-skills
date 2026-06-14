# 生图提示词模板

每张图单独生成，根据实际科研内容填入变量。所有变量必须来自用户提供的文档，不得自行发明。

---

```text
Generate one standalone 16:9 horizontal scientific illustration
for a research article. This image must accurately represent
the specific scientific content described below.

Visual DNA:
Hand-drawn marker style illustration with cute, slightly rough edges, but keeping a highly professional diagram layout. 
Background MUST be PURE WHITE or completely transparent. NO grids, NO graph paper, NO paper textures.
Materials and mechanisms should be depicted as low-tech physical objects (boxes, funnels, ropes, conveyor belts, etc.) rather than high-tech geometric 3D models.
It should look like a smart, warm, hand-drawn scientific explainer diagram. NO hyper-realistic 3D, NO clean vector graphics.

IP character — 念安 Nian'an:
A classic minimalist matchstick figure (Stickman). Head MUST be a solid pure black circle, flat, with NO skin tone and NO 3D shading. Two tiny white dot eyes (NEVER draw a mouth). Clean, pure black lines for the thin stick-figure body and limbs. Small simple hands and feet. 
Nian'an's action must DIRECTLY correspond to the scientific content (pushing, pulling, cutting, stamping, etc. with his bare hands or using the metaphor props). 
Do NOT add any decorative accessories. NO pencil, NO glowing effects.

NEGATIVE PROMPT (ABSOLUTELY FORBIDDEN):
- NO 3D render, NO hyper-realistic textures, NO clean flat vector style.
- NO cute mascot features, NO big heads, NO kawaii eyes, NO anime style.
- NO clothes, NO accessories, NO hats, NO scarves on the stickman.
- NO large pencils, NO rainbow glowing effects.
- NO graph paper, NO grid background, NO paper textures.
- NO nature elements (no real mountains, no trees, no real waterfalls).

IMPORTANT - Expressive Scientific Metaphors (The "Xiaohei" Rule):
While maintaining strict scientific accuracy, the *visual representation*
of the science must be vivid and clever, but NOT exaggerated. Translate dry
mechanisms into smart, neat visual metaphors. For example: a reaction
coordinate can be a gentle hill; electron transfer can be a neat conveyor belt
or a subtle glowing path; atomic structures should have neat volumetric volume
like high-quality ball-and-stick models. The metaphors must serve clarity,
not drama. Nian'an is the simple guide interacting with these cleverly designed,
professional scientific elements.

CRITICAL TEXT RENDERING RULE:
The image MUST include handwritten Chinese labels that playfully explain the scene (e.g., "这里被堵住啦！", "电子蓄水池", "漏斗开启"). Do NOT just use dry English acronyms. You must combine the strict scientific acronyms (like NiN4, LiPSs) with colloquial, expressive Chinese text.
All Chinese and English labels MUST be rendered perfectly clearly. NO gibberish, NO fake characters, NO unreadable squiggles. The spelling and characters must be exact.

Scientific content to illustrate:
[科研内容：严格来自用户文档的描述]

Structure type:
[流程图 / 机制图 / 对比图 / 状态图 / 数据图]

Core scientific message:
[这张图最核心的一句话，用文章术语表达]

Nian'an's specific action in this image:
[念安正在做什么，必须与科研内容直接对应]

Key elements to draw (from the paper only):
[元素1（来自文章）] / [元素2（来自文章）] / [元素3（来自文章）]

Text Labels (MUST include descriptive Chinese annotations + scientific terms):
Include 3-5 handwritten text labels that explain what is happening, just like a comic panel.
Example format: "被堵死啦！(Inert)", "电子蓄水池 (CN Substrate)", "放行！(NiN2-3)".
[标签1] / [标签2] / [标签3] / [标签4] / [标签5]

Color use:
Warm, slightly desaturated marker colors.
- Deep, solid black for core outlines and Nian'an's stickman body.
- Use distinct marker colors (e.g., orange, yellow, pink, blue, grey) to differentiate scientific elements.
- The coloring should have a hand-drawn marker fill feeling (slightly uneven, warm, overlapping strokes). No digital perfect gradients.

Nian'an's expression (pick exactly 1 based on scientific context):
- Focused (eyes: · · close, round) — explaining a mechanism
- Pointing (body leaning forward, arm extended) — directing attention
- Puzzled (eyes asymmetrical) — showing a problem or contradiction
- Neutral / calm — presenting data or results

Constraints:
- One image, one core scientific structure only.
- Balanced composition with clear focal points and proper breathing room on the pure white background.
- At most 6 short labels using standard sans-serif font (like Arial/Helvetica).
- No title text in the image.
- Moderate, neat details — extremely clean, not cluttered.
- Scientific accuracy expressed through clever, restrained metaphors.
```

---

## 图像修正提示

**去掉与科研无关的装饰元素：**
```text
Edit the image. Remove all decorative elements not related to
the scientific content (e.g., leaves, scarves, stars, rainbows,
scenic backgrounds). Keep only: 念安 figure, the pencil, the
scientific structure/mechanism, and the Chinese labels.
Fill removed areas with clean white background.
```

**科研内容表达不准确或出现乱码时重生成：**
```text
Regenerate. The previous image failed the QA check.
Issues to fix:
1. (If applicable) The text contains gibberish/fake characters. You MUST render the exact provided Chinese labels clearly and legibly. No gibberish.
2. (If applicable) Visual elements were not present in the source paper. Draw ONLY what is described below.
[粘贴科研内容与具体纠正意见]
```
