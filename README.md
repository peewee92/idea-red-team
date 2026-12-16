# Idea Red-Team (`idea-red-team`) v2.0

> **面向独立开发者、出海站长与 AI 副业探索者的“七关双审毒舌证伪” Agent Skill。**
> 拒绝“用 AI 快速做出没有用户和收入的高级娱乐”，在写下第一行代码之前，用实时联网数据冷酷排雷伪需求、标价幻觉与维护黑洞。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-blue.svg)](#安装方式)
[![Version](https://img.shields.io/badge/version-v2.0-green.svg)](#v20-更新亮点)

---

## 为什么做这个 Skill？

在 AI 编程（Cursor / Codex / Claude Code）把“写一个纯前端小工具”的成本压缩到几个小时的今天，独立开发最大的坑不再是“做不出来”，而是**“把没有分发、没有用户的自嗨，从无收入但慢，加速成了无收入但快”**；以及**“看起来痛点很真、竞品标价很高，但实际没人买单、或单兵根本扛不住维护黑洞”**的隐性深坑。

与此同时，大量成熟的 B2B SaaS 与上下游行业巨头都在执行**“工程即营销（Engineering as Marketing）”**——把过去独立开发者能卖 $9–$29 的老词单点小工具做成 **100% 免费、免登录** 的获客诱饵。

**`idea-red-team`** 不是一个帮你夸点子、画大饼的头脑风暴提示词，而是一名**冷酷、实证导向的商业红队审查官**：默认你的点子是错的，强制 Agent 实时联网检索现存免费竞品、SEO/GEO 水位、社区真实吐槽、付费竞品真实评价数与技术准确率，用事实把它打死——**打不死，且扛过二次反证，才配立项。**

---

## 核心方法论：七关双审毒舌证伪漏斗

```text
[输入点子 / 副业方向 / 出海词]
   ▼
Gate 0: 个人约束与赛道属性 ──(彩票赛道 / 高SLA重系统 / 超精力)──▶ 移出赚钱主线 / KILL
   ▼
Gate 1: 免费诱饵、免费额度与平台原生吞噬 ──(跨行业免费站 / 免费额度喂饱小客 / 平台将原生化)──▶ 一票否决 (KILL)
   ▼
Gate 2: 双轨生命周期与 SEO/GEO 体检 ──(分流: 飙升新词 vs. 常青稳定词 + 哥飞判词)──▶ 过峰/高DR/政策摇摆 -> KILL
   ▼
Gate 3: 真实付费验真与留存结构 ──(0-5条评论标价幻觉 / 一次性用完即走 / 买兜底非买工具)──▶ KILL 或 PIVOT
   ▼
Gate 4: 技术准确率、维护黑洞与法务风险 ──(LLM准确率惨淡 / 高频政策变动 / 强合规赔付)──▶ 一票否决 (KILL)
   ▼
Gate 5: 分发鱼塘、平台准入壁垒与48h触达 ──(高审核门槛 / 0评冷启动死局 / 社区反AI)──▶ 降级或重构获客
   ▼
Gate 6: Pre-GO 强制二次反证熔断 ──▶ 扛过反证才发 🟢 GO，锁定最轻验证路径 + 14天冷酷止损线
```

### 内置特性
- **5 条反讨好硬铁律**：强制实时联网实证、拒绝和稀泥、默认排查“标价幻觉”与免费诱饵、严格执行 Pre-GO 二次反证熔断、先读内置墓地校准尺度。
- **强制联网实证**：严禁 AI 凭旧记忆拍脑袋，必须列出具体竞品域名/应用名、定价、免费额度、真实评价数与免费替代品。
- **双轨生命周期 + SEO/GEO 判词体系**：明确区分“飙升新词（7–30 天黄金窗口）”与“常青稳定词（政策/生态/复购三稳定法则）”，内置 SERP 前排结构、KDRoi、新词生命周期与流量天花板判断。
- **付费验真：标价 ≠ 成交**：必须核查付费竞品的真实评价数、近 90 天新增评价与一次性流失风险；上架 3–12 个月仍只有 0–5 条评价的“定价页炮灰”视为市场已证伪。
- **技术准确率与“毒复杂度”一票否决**：区分好复杂度（脏数据清洗、多步骤编排、API 桥接）与毒复杂度（AI 准确率惨淡、高频政策维护黑洞、强合规赔付风险），命中毒复杂度直接 KILL。
- **Pre-GO 二次反证熔断**：任何拟给 `🟢 GO` 的方向，必须强迫自己站在死对头立场完成一轮致命反证检索，扛过反证才配放行。
- **自带“反面教材墓地”（5 个真实案例）**：内置 GEO/`llms.txt` 体检站、`csv to qbo` 转换站、Steam 封面裁切站、2026-12 飙升新词站群，以及 v1.0 误判 GO → 复审 KILL 的 Shopify 10 位 HTS 关税工具案例，用来校准 AI 的评审严苛尺度，并支持你持续追加自己的踩坑记录。
- **单文件零依赖**：所有规则与案例全部自包含在唯一的 `idea-red-team/SKILL.md` 中，跨平台同步零心智负担。

---

## v2.0 更新亮点

- **六关 → 七关双审**：新增 Gate 4（技术准确率、维护黑洞与法务/合规风险）与 Gate 6（Pre-GO 强制二次反证熔断）。
- **Gate 1 扩围**：新增“免费额度喂饱效应（Freemium Kill）”与“宿主平台原生吞噬风险”核查，要求排查近 90 天上下游行业新出的免费引流网页。
- **Gate 2 双轨制**：把需求强制归类为“飙升新词 / 事件红利词（7–30 天窗口）”或“常青稳定词（政策/生态/复购三稳定）”，禁止混为一谈。
- **Gate 3 反“标价幻觉”**：看到 $19–$129/月定价页不再算付费验证，强制核查真实评论数、头部赢家的真实卖点与一次性流失风险。
- **Gate 5 平台准入**：新增插件商店/应用商店审核门槛、0 评价冷启动死局与社区反 AI 风险核查。
- **约束可配置**：用户提供的时间/预算/能力背景优先；默认单兵约束调整为 10–20 小时/周。

---

## 支持的 AI Agent

遵循通用 Agent Skills 开放规范，原生兼容：
- **OpenAI Codex CLI**
- **Cursor**
- **Claude Code / Claude Desktop**
- **Gemini CLI / Antigravity**
- **其他支持 `SKILL.md` 的 Agent 或任意网页版大模型**（可直接复制正文作为 System Prompt）

---

## 安装方式

### 方式一：使用通用 Skills CLI 一键安装（推荐）

```bash
npx -y skills add peewee92/idea-red-team --skill idea-red-team
```

### 方式二：Git Clone + 软链接（适合多 Agent 同步）

```bash
git clone https://github.com/peewee92/idea-red-team.git ~/my-agent-skills/idea-red-team-repo

# 按你实际使用的 Agent 执行对应软链接命令：
ln -s ~/my-agent-skills/idea-red-team-repo/idea-red-team ~/.codex/skills/idea-red-team
ln -s ~/my-agent-skills/idea-red-team-repo/idea-red-team ~/.cursor/skills/idea-red-team
ln -s ~/my-agent-skills/idea-red-team-repo/idea-red-team ~/.claude/skills/idea-red-team
ln -s ~/my-agent-skills/idea-red-team-repo/idea-red-team ~/.agents/skills/idea-red-team
```

### 方式三：网页版 AI 直接使用
打开本仓库中的 [`idea-red-team/SKILL.md`](./idea-red-team/SKILL.md)，全选复制正文，粘贴到 ChatGPT / Claude / Gemini 的新对话或自定义指令中即可使用。

---

## 使用示例

安装完成后，在支持联网搜索的 Agent 中直接触发：

- **Codex CLI：**
  ```text
  $idea-red-team 帮我评审一下这个方向：做一个面向跨境卖家的亚马逊差评情绪分析小工具，卖 $19/月。
  ```
- **Cursor / Claude Code：**
  ```text
  /idea-red-team 帮我调研一下“小红书爆款封面自动生成工具”值不值得做，是不是红海？
  ```

### 标准输出包含
1. **一锤定音裁决**：`🔴 KILL` / `🟡 PIVOT` / `🟢 GO`（GO 必须已通过二次反证）
2. **Gate 0–Gate 6 七关体检总表**
3. **竞品真相、免费诱饵与付费留存实证表**（含真实评价数/流量水位，戳破标价幻觉）
4. **风险与生命周期深度拆解**：飙升新词 vs 常青稳定词 + 技术准确率/平台原生吞噬/政策/社区情绪风险
5. **相邻真钱切口挖掘**（哪怕判 KILL，也指出该领域别人真正靠什么赚钱）
6. **48 小时最小验证动作 + 14 天冷酷止损指标**（仅 PIVOT / GO 输出）

---

## 仓库结构

```text
.
├── idea-red-team/
│   └── SKILL.md       # 核心 Skill 定义（含 YAML Frontmatter、七关双审流程与 5 个墓地案例）
├── README.md          # 项目说明文档
├── LICENSE            # MIT 开源协议
└── .gitignore         # 忽略本地杂项文件
```

---

## 持续进化与贡献

欢迎提交 PR，将你亲手排雷掉的“伪需求”或“免费红海坑”追加到 `idea-red-team/SKILL.md` 末尾的**历史毙掉的伪方向墓地**中，帮助更多独立开发者少走弯路。

## License

[MIT](./LICENSE)
