# 念安科研漫画配图 Agent Skill (nianan-scientificfig-skills)

> **Fork of [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)**
>
> 本项目基于 Ian 小黑配图技能（ian-xiaohei-illustrations）改造而来，在保留原有手绘风格 DNA 的基础上，针对**材料化学、能源科学、电池研究、AI4S**等领域进行了深度专业化定制，包括领域专属构图模板、科研动作映射、专业术语旁白规范及严格的科研精准度质检机制。

这是一个专为**材料化学、能源科学、AI4S、电池研究**等领域打造的专属 Agent Skill。它能够将枯燥硬核的顶刊论文机理，转化为**原汁原味的"小黑宇宙"马克笔手绘风漫画**。

## 🎨 核心特色

1. **顶级科研内核 🤝 低幼物理隐喻**
   抛弃了传统的“高冷 3D 渲染”和“极简矢量图”，采用最具童趣的低科技物理玩具（传送带、大漏斗、判断杆）来解构复杂的电子转移、界面反应或高通量筛选机制。
   
2. **专属极简 IP：念安 (Nian'an)**
   一个没有嘴巴、纯黑身体的极简火柴人。他赤手空拳上阵，亲自在画面中搬砖、拉电线、扭阀门，用真实的物理互动帮你讲解科研故事。

3. **自带中文吐槽旁白的解说图**
   拒绝干瘪无聊的纯英文缩写标注！画面强制搭配“接地气的中文吐槽/旁白 + 严谨科研术语”（如：`漏斗大开！(NiN2-3)`），让读者像看漫画一样秒懂顶刊机制。

4. **双模式工作流**
   - **⚡ 快速出图模式**：你已经有具体的设想，AI 迅速执行。
   - **🔬 深度共创模式**：AI 扮演苏格拉底，帮你梳理论文逻辑主线，陪你一起头脑风暴，推演出最佳的视觉隐喻规划书。

5. **铁血防跑偏机制**
   内置极度严格的 QA 质检清单（`qa-checklist.md`），任何带有“冰冷 3D 感”、“大头娃娃吉祥物”或“鬼画符乱码”的图像都会在后台被直接拦截重绘，确保最终交付给你的每一张图风格都绝对统一。

## 📂 核心文档说明

- `SKILL.md`: Agent 运行的总控指令（入口点）。
- `references/nianan-ip.md`: 念安角色设定与标准动作库（15个核心科研动作映射）。
- `references/style-dna.md`: 纯白背景与马克笔手绘涂鸦风的绝对基因库。
- `references/prompt-template.md`: AI 生成图像时使用的防跑偏底层模板。
- `references/composition-patterns.md`: 构图指南与经典隐喻素材库。
- `references/qa-checklist.md`: 图像生成的底线质检单。

## 🚀 如何使用

将本仓库克隆到你的本地 Agent Skills 目录中，在与 Agent 对话时触发（触发词：科研配图、机制图、念安、科研漫画等）。你可以直接丢给它一篇 JACS 或 Angew 的摘要/机制段落，让它用"三步原创法"帮你画出通俗易懂的漫画解说图！

## 🙏 致谢

本项目改造自 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)，感谢原作者提供的优秀手绘风格基因库与小黑 IP 基础设定。
