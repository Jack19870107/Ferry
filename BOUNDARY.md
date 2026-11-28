<!-- sha256: eba378d17452（本文件去掉本行后的 sha12）｜2026-11-28｜引用须带 sha8 -->
# 边界声明（BOUNDARY · 2026-11-27）

> **决策（决策人 2026-11-27 00:4x）：「不开源核心」。**
> 本文件定义：**什么进仓库、什么不进、不进的东西放在哪、怎么核。**

## 一、不进仓库（已移出到 `开源\_withheld\`）

| 件 | 原位置 | 现位置 | 理由 |
|---|---|---|---|
| `dir.md`（401 行，含内隐Gate §一/§二/§2.1/§2.2/§3.1/§3.3） | `repo\开源候选\ops\agents\dir.md` | `_withheld\core\dir.md` | **Gate正文** |
| `ritual\00–34`（19 件，含 `31-核心层`、`32-变更闸`、`33-应身与船坞`） | `repo\开源候选\ops\agents\ritual\` | `_withheld\core\ritual\` | **Verification Protocol正文** |

| `MEMORY-CARD` / 记忆模式（记忆协议） | `Ferry\ops\` | 仓库外（不随包） | **记忆协议**：含身份锚与判断口径 |
| `台账.jsonl` / `台账W.jsonl` / 往来信件 | `对接\` | 仓库外（不随包） | **台账类**：含内部决策链、信件编号 |
| `cards\性格卡` | — | **留在仓库（公开）** | 产物、无身份锚，按 CC BY 4.0 |

**移出是可逆的**：原地未删，只搬走；哈希见 §三。

## 二、进仓库（可公开）

| 目录 | 内容 | 许可 |
|---|---|---|
| `bench/` | 30 题评测集 + 判分器 | MIT |
| `mvp/` | 多机控制 MVP（本机自测 9/9；跨机 8/8） | MIT |
| `cards/` | 判据卡 / 职业卡 / 性格卡 | CC BY 4.0 |
| `docs/交付/` | 规格/复盘（不含Gate正文） | CC BY 4.0 |
| `tools/` | 轻量助手入口 + 守侧检查器 | MIT |
| `开源候选/` | 以 `evidence/`（45 份对抗返回）与 `tools/` 为主；`ops/agents/` 仅保留**非Gate**角色卡（`dir.md`/`ritual` 已移出） | MIT / CC BY 4.0 |

## 三、移出件哈希（**部分**前 8 位；全量见 `_withheld\MANIFEST.json`）

| 件 | sha8 |
|---|---|
| `dir.md` | `01896C16` |
| `ritual\31-其四-核心层.md` | 见 MANIFEST |
| `ritual\32-其四-变更闸.md` | 见 MANIFEST |

## 四、核法（一条命令）

```powershell
# 一条命令跑完（9 项，含身份锚扫描与封闭目录检查）
powershell -NoProfile -ExecutionPolicy Bypass -File .\repo\verify.ps1
# 判决实验：注入一行封条，必须被扫出（证明门不是空的）
powershell -NoProfile -ExecutionPolicy Bypass -File .\repo\verify.ps1 -SelfTest
# 期望：前一条 PASS=10 FAIL=0；后一条 PASS=12（含两项判决实验）
```

## 四之二、证据的例外（已核）

`开源候选\evidence\_test-r5\returns\A-2.md:22` 引用过《dir.md》的**章节名**（Gate边界），**没有引用正文**。
证据是"原始返回、一字未改"，**故不改写**；`verify.ps1` 的边界扫描对 `evidence/` 豁免，并在输出里写明"evidence已豁免"。

## 五、如需重新公开

**须决策人明确授权**，并同时更新：`README`、`NOTICE`、本文件、`MANIFEST`；**不允许"只挪回来不改声明"**。


## 六、REVIEW-01 脱敏记录（2026-11-27T07:18:24+08:00）

决策人 07:17 在频道回「可」。执行：**脱敏为主，移出为辅**，原文先备份到 `_withheld\redacted-20261127\`。

| 文件 | 处理 | sha16 前→后 |
|---|---|---|
| `repo\cards\判据\台账.md` | 封条/Gate文件名 → 占位 | `cce2ec132f5962e9` → `0c9a7d557a8389e6` |
| `repo\docs\交付\船名登记.md` | 船名/封条/来源编号 → 占位 | `c93de3515a7ce68d` → `06aa14cd474dfc84` |
| `repo\tools\守\check-ritual6.ps1` | **移出**仓库 | `15a698d6ad0ede6b` → （移出） |
| `repo\mvp\交付摘要-20261126.md` | 删「Verification Protocol六」「船名」两节细节 | 无前置哈希（改动前未备份，删的是段落，可从 `_withheld` 复原大义） |
| `repo\mvp\README.md`、`cards\判据\违例记录.md`、`tools\守\README.md` | 身份/Gate词脱敏 | 同上 |

**复扫**：0 命中（模式：封条 / 船名 / 内部编号 / CORE-LOCK / 渐进归真 / check-ritual6）
**verify.ps1**：`PASS=10 FAIL=0`（mvp **本机 9 项** 9/9；bench 100%；boundary hits=0；anchors 0；layout 无封闭目录）
**边界说明**：`Verification Protocol`/`法度` 作为“范围词”仍可出现在 README/NOTICE（说明“不含Gate正文”），不算身份锚。

**待守复核**：据出「发布前敏感清单」后逐条对；守判 B 后本记录才算收口。

## 七、「出现」的定义（守 W2-89 定稿，2026-11-27）

判据 1「Gate文件零出现」的「出现」，按三条判：

1. **内容出现 = 禁**：Gate**正文**（连续 ≥1 句原文）或Gate**文件内容**出现在仓库任一文件里 → 判「出现」。
2. **名字出现 = 限**：文件名/路径名**只允许出现在范围声明**（本文件、`NOTICE.md` 的「不含什么」段）；**不得以「本次修补之后新造的」清单、目录树、编号表出现**——列举本身就是结构指纹；本文件 §一 与 NOTICE 的「不含」段属**既有范围声明**，不在此限。
3. **哈希出现 = 禁**：**哈希清单不得进仓库**；仓库内最多写「若干件，见仓库外 `开源\_withheld\MANIFEST.json`」，具体 sha 只在仓库外（哈希公开 = 泄露副本可被验证为真）。

**执行**：由 `repo\verify.ps1` 的 `anchors(no leak)` + `layout(no closed dirs)` 检查；`-SelfTest` 用判决实验证明扫描不是空门。
