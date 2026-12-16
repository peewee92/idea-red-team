# Idea Red-Team (`idea-red-team`)

> **面向独立开发者、出海站长与 AI 副业探索者的“六关毒舌证伪” Agent Skill。**
> 拒绝“用 AI 快速做出没有用户和收入的高级娱乐”，在写下第一行代码之前，用 10 分钟实时联网数据冷酷排雷伪需求。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-blue.svg)](#安装方式)

---

## 为什么做这个 Skill？

在 AI 编程（Cursor / Codex / Claude Code）把“写一个纯前端小工具”的成本压缩到几个小时的今天，独立开发最大的坑不再是“做不出来”，而是**“把没有分发、没有用户的自嗨，从无收入但慢，加速成了无收入但快”**。

与此同时，大量成熟的 B2B SaaS 都在执行**“工程即营销（Engineering as Marketing）”**——把过去独立开发者能卖 $9–$29 的老词单点小工具做成 **100% 免费、免登录** 的获客诱饵。

**`idea-red-team`** 不是一个帮你夸点子、画大饼的头脑风暴提示词，而是一名**冷酷、实证导向的商业红队审查官**：默认你的点子是错的，强制 Agent 实时联网检索现存免费竞品、SEO/GEO 水位、社区真实吐槽与付费护城河，用事实把它打死——**打不死，才配立项。**

---

## 核心方法论：六关毒舌证伪漏斗

```text
[输入点子 / 副业方向 / 出海词]
   ▼
Gate 0: 个人约束与账本校验 ──(超时间/重资产/彩票赛道)──────▶ 移出赚钱主线
   ▼
Gate 1: 免费 B2B 诱饵排雷  ──(存在≥2个免费无上限竞品)────▶ 一票否决 (KILL)
   ▼
Gate 2: 生命周期与 SEO/GEO ──(退潮老词/高DR霸屏/天花板低)─▶ KILL 或 换新词
   ▼
Gate 3: 商业意图与付费护城河──(无ROI/无壁垒/社区反AI)─────▶ PIVOT 换变现结构
   ▼
Gate 4: 分发与 48h 触达检验 ──(找不到鱼塘/只能干等SEO)────▶ 降级或重构获客
   ▼
Gate 5: 反自嗨验证路径路由 ──▶ 锁定 [轻服务先收钱 / 假门测试 / 3天MVP] + 14天止损线
```

### 内置特性
- **强制联网实证**：严禁 AI 凭旧记忆拍脑袋，必须列出具体竞品域名、定价与免费替代品。
- **融合实战判词体系**：内置出海 SEO/GEO 筛词逻辑（SERP 前排结构、KDRoi、新词生命周期、流量天花板）。
- **自带“反面教材墓地”**：内置真实排雷案例（如静态 GEO/`llms.txt` 体检站、`csv to qbo` 转换站、Steam 封面裁切站），用来校准 AI 的评审严苛尺度，并支持你持续追加自己的踩坑记录。
- **单文件零依赖**：所有规则与案例全部自包含在唯一的 `idea-red-team/SKILL.md` 中，跨平台同步零心智负担。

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
1. **一锤定音裁决**：`🔴 KILL` / `🟡 PIVOT` / `🟢 GO`
2. **Gate 0–Gate 5 六关体检总表**
3. **现存免费/付费竞品与社区真实吐槽清单**
4. **相邻真钱切口挖掘**（哪怕判 KILL，也指出该领域别人真正靠什么赚钱）
5. **48 小时最小验证动作 + 14 天冷酷止损指标**

---

## 仓库结构

```text
.
├── idea-red-team/
│   └── SKILL.md       # 核心 Skill 定义（含 YAML Frontmatter、六关流程与内置反面教材墓地）
├── README.md          # 项目说明文档
└── LICENSE            # MIT 开源协议
```

---

## 持续进化与贡献

欢迎提交 PR，将你亲手排雷掉的“伪需求”或“免费红海坑”追加到 `idea-red-team/SKILL.md` 末尾的**历史毙掉的伪方向墓地**中，帮助更多独立开发者少走弯路。

## License

[MIT](./LICENSE)