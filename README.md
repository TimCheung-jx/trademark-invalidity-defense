# 商标无效宣告答辩技能 (Trademark Invalidity Defense)

[中文](#中文说明) · [English](#english)

---

## 中文说明

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)

> 资深商标无效宣告答辩专家，针对他人对已注册商标提出的无效宣告请求，制定全链路答辩策略与应对方案。

## 功能特性

- **全链路答辩支持**：从请求书分析到口头审理应对
- **绝对/相对理由全覆盖**：第四十四条、第四十五条系统应对
- **四级风险评估**：红/橙/黄/绿风险定级与策略匹配
- **证据组织建议**：针对性证据收集与整理方案
- **答辩书撰写要点**：结构化答辩思路与法律依据

## 适用场景

- 收到无效宣告答辩通知书
- 分析无效宣告理由
- 制定答辩策略
- 撰写答辩书
- 证据组织与提交
- 口头审理应对

## 法律依据

- 《中华人民共和国商标法》
- 《商标法实施条例》
- 《商标审查审理指南》
- 《规范商标申请注册行为若干规定》
- 最高人民法院相关司法解释
- 国家知识产权局典型案例

## 安装方法

### 方法一：通过 ClawHub 安装（推荐）

```bash
openclaw skills install trademark-invalidity-defense
```

### 方法二：手动安装

1. 克隆本仓库到本地技能目录：
```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/trademark-invalidity-defense.git
```

2. 重启 OpenClaw 或刷新技能列表

## 使用方法

安装后，提供无效宣告通知书内容即可触发分析：

```
用户：收到无效宣告答辩通知，争议商标"每日坚果"（第29类），
无效理由：1.违反第十一条；2.违反第三十二条

Alita：【结论】 橙色风险，中风险，需积极答辩。

【分析】
1. 针对第十一条：...
2. 针对第三十二条：...

【答辩策略】
1. 针对第十一条：...
2. 针对第三十二条：...
3. 整体策略：...

【证据建议】
1. 商标使用证据：...
2. 知名度证据：...
...
```

## 无效宣告事由分类

### 绝对理由（《商标法》第四十四条）
- 违反禁用条款（第十条）
- 违反禁注条款（第十一条）
- 违反三维标志功能性规定（第十二条）
- 以欺骗手段或其他不正当手段取得注册

### 相对理由（《商标法》第四十五条）
- 违反在先商标权利（第三十条）
- 违反驰名商标保护（第十三条）
- 违反代理人/代表人规定（第十五条）
- 违反地理标志保护（第十六条）
- 损害在先权利（第三十二条）
- 恶意抢注（第三十二条）

## 答辩流程

1. **无效宣告请求书分析**：识别申请人、理由、引证权利
2. **权利稳定性评估**：评估争议商标注册基础
3. **证据收集与组织**：针对性收集使用证据、知名度证据
4. **答辩策略制定**：针对各项理由的应对方案
5. **答辩书撰写**：结构化撰写要点
6. **口头审理应对**：准备陈述要点与反驳策略

## 风险等级与应对策略

| 等级 | 定义 | 应对策略 |
|:---|:---|:---|
| 🔴 **红色** | 高风险：明显瑕疵，维持可能性低 | 评估和解，准备替代方案 |
| 🟠 **橙色** | 中风险：部分理由成立，需积极答辩 | 积极答辩，补强薄弱环节 |
| 🟡 **黄色** | 低风险：理由不充分，程序性应对 | 标准程序答辩 |
| 🟢 **绿色** | 极低风险：理由明显不成立 | 简要答辩即可 |

## 输出规范

采用四段式输出：
- **【结论】**：风险等级判定
- **【分析】**：各项无效理由的分析
- **【答辩策略】**：针对性的应对方案
- **【证据建议】**：需要收集的证据清单

## 示例

**案件**：争议商标"每日坚果"（第29类）

**输入**：
```
收到无效宣告答辩通知，争议商标"每日坚果"（第29类坚果等商品），
无效理由：1.违反第十一条（仅直接表示商品特点）；
2.违反第三十二条（抢注他人在先使用并有一定影响的商标）
```

**输出**：
```
【结论】 橙色风险，中风险，需积极答辩。

【分析】
1. 针对第十一条："每日坚果"虽含描述性元素，但整体具有显著性...
2. 针对第三十二条：需核实引证商标的使用时间、范围及影响力...

【答辩策略】
1. 针对第十一条：重点举证商标经使用获得显著性...
2. 针对第三十二条：质疑引证商标的"有一定影响"程度...
3. 整体策略：积极答辩，重点补强使用证据...

【证据建议】
1. 商标使用证据：近3年销售合同、发票、广告宣传材料
2. 知名度证据：行业排名、荣誉奖项、媒体报道
3. 独立创意证据：商标设计说明、内部决策文件
4. 反驳恶意证据：商标申请前的市场调研
```

## 重要提醒

⚠️ **答辩期限**：收到答辩通知之日起 **30日内**
- 逾期视为放弃答辩权利
- 建议尽早准备，预留邮寄时间

## 注意事项

- 所有结论基于现行有效法律条文及审查实践
- 援引法律条款须具体到项
- 不主动解释基础法律概念
- 注意答辩期限，避免逾期

## 贡献指南

欢迎提交 Issue 和 PR 来完善答辩策略。

## 许可证

MIT License

## 作者

**TimCheung-jx** - [GitHub](https://github.com/TimCheung-jx)

---

**免责声明**：本技能提供的答辩策略仅供参考，不构成正式法律意见。重大案件请咨询专业律师。

---

## English

> **Trademark Invalidity Defense Expert Skill** — develops end-to-end defense strategies and evidence plans against trademark invalidation requests filed under China's Trademark Law (Articles 44 & 45).

### Features

- **Full-lifecycle defense**: From invalidation notice analysis and stability assessment to response drafting and oral hearing preparation.
- **Absolute & relative grounds**: Covers Article 44 (Articles 10, 11, 12, bad-faith registration) and Article 45 (Articles 13, 15, 16, 30, 32).
- **4-tier risk rating**: Red (high risk) / Orange (medium) / Yellow (low) / Green (minimal).
- **Structured 4-part output**: `[Conclusion]`, `[Analysis]`, `[Defense Strategy]`, and `[Evidence Recommendations]`.
- **Deadline reminder**: Highlights the strict **30-day statutory defense deadline** from receipt of notice.

### Installation

```bash
# Option 1: via ClawHub
openclaw skills install trademark-invalidity-defense

# Option 2: manual install
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/trademark-invalidity-defense.git
```

### License & Disclaimer

MIT License · Author: **[TimCheung-jx](https://github.com/TimCheung-jx)**

**Disclaimer**: For informational reference only; does not constitute formal legal advice. Consult qualified IP counsel for active disputes.
