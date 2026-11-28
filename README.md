<!-- sha256: 4f7e94e9f78c（本文件去掉本行后的 sha12）｜2026-11-28｜引用须带 sha8 -->
# Ferry · 公开成果集

> 一个"可复跑"的成果集合：判据卡、职业卡、性格卡、评测集、多机控制 MVP。
> 每个子目录都有 README；先跑通最小的那个，再往下看。

## 目录

| 目录 | 内容 | 许可 |
|---|---|---|
| `bench/` | 30 题评测集（20 常规 + 10 诱答）、判分器、协议 | 代码 MIT |
| `mvp/` | 多机控制 MVP：B 端服务 + A 端客户端 + 自测脚本 | MIT |
| `cards/判据/` | 判据卡（人路径验收等） | CC BY 4.0 |
| `cards/职业卡/` | 职业卡 + 索引 | CC BY 4.0 |
| `cards/性格卡/` | 性格卡 + 索引 | CC BY 4.0 |
| `docs/交付/` | 规格/接口/船名登记 | CC BY 4.0 |
| `tools/` | 通用小工具（轻量助手入口 + 守侧检查器） | MIT |
| `开源候选/` | 早期候选材料：**仅** `evidence/`（45 份对抗原始返回）与 `tools/` | 代码 MIT / 文字 CC BY 4.0 |
| **`show/`** | **三张可当场看的牌**：并发天花板 2500 / 多轮注水锚定 / 模型差异判定 | CC BY 4.0 |

## 不含什么（2026-11-27 边界收紧）

- **不含Gate正文**、**不含Verification Protocol正文**、**不含核心基线**、**不含 `MEMORY.md`**；
- 以上均移出到仓库外的 `开源\_withheld\`（可逆、有哈希）；**重新公开须决策人授权**；
- 详见仓库外 `../BOUNDARY.md`。

## 一条命令自检

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\verify.ps1
```

期望 `PASS=10 FAIL=0（10 项，含 anchors/layout/version；-SelfTest 时 12）`（python / mvp 9-0 / bench 判分 / 三组卡片 / 边界扫描）。

## 三条原则

1. **可复跑**：结论要能用一条命令重算，不贴"我觉得"；
2. **可撤回**：改动留痕，错了能回滚；
3. **不冒充**：不知道就写"未核"，不给编造的数与出处。

## 快速开始（Windows / PowerShell）

```powershell
# 0) 若 python 不在 PATH，先指定
$env:PYTHON = "C:\path\to\python.exe"

# 1) MVP 自测（自己起停服务，占 8720）
cd mvp
powershell -NoProfile -ExecutionPolicy Bypass -File .\test-all.ps1
# 期望最后一行：PASS=10 FAIL=0

# 2) 评测集判分（答案文件名必须是 T*.txt）
cd ..\bench
powershell -NoProfile -ExecutionPolicy Bypass -File .\score.ps1 -Answers .\fixtures\answers
# 期望：OK=3 BAD=0 NA=0 total=3 / compliance=100%
```
