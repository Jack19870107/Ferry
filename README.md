# Ferry · 渡口

**一个可核的 AI 成果集：结论可复跑，边界可检查。**

这份仓库只做一件事：**把"能验的东西"放出来，把"不能验的话"收回去。**

---

## 下载

| 文件 | 大小 | sha256 |
|---|---|---|
| [`渡口-公开成果集-v0.6.zip`](./渡口-公开成果集-v0.6.zip) | 367,488 B | 见 [`SHA256SUMS`](./SHA256SUMS) |

## 三步验证（PowerShell，3 分钟）

```powershell
# 1) 校验
certutil -hashfile .\渡口-公开成果集-v0.6.zip SHA256   # 与 SHA256SUMS 对照

# 2) 解压
Expand-Archive .\渡口-公开成果集-v0.6.zip -DestinationPath .\x

# 3) 跑门
powershell -NoProfile -ExecutionPolicy Bypass -File .\x\verify.ps1
# 期望最后一行：PASS=10 FAIL=0

powershell -NoProfile -ExecutionPolicy Bypass -File .\x\verify.ps1 -SelfTest
# 期望：PASS=12 FAIL=0（注入封条必须被抓出来）
```

> `-SelfTest` 是**判决实验**：往包里塞一行真封条，门必须 FAIL。门不是空的，这条能自己验。

## 包里有什么

| 目录 | 内容 |
|---|---|
| `bench/` | 30 题评测集（20 常规 + 10 诱答）+ 判分器 |
| `mvp/` | 多机控制 MVP：B 端服务 + A 端客户端 + 自测 |
| `cards/` | 判据卡 / 职业卡 / 性格卡 |
| `show/` | 三张可当场看的牌（并发天花板 / 多轮注水 / 模型差异） |
| `tools/` | 通用小工具（轻量助手入口、守侧检查器） |
| `docs/` | 交付规格 / 接口 / 边界 |
| `verify.ps1` | 十项门（含 anchors 扫描与版本头校验） |

## 不含什么

- **核心（Gate）、系统架构、仪轨**：不公开；
- **客户名 / 真 IP / SSID / 本机路径**：`verify.ps1` 的 anchors 扫这类锚，0 命中；
- 详见 [`BOUNDARY.md`](./BOUNDARY.md) 与 [`NOTICE.md`](./NOTICE.md)。

## 一句诚实声明

**"小模型 vs API"的三臂实验（A/B/C）尚未运行，结果是 0 条。**
[`RELEASE-NOTES.md`](./RELEASE-NOTES.md) 里只公开**设计与预注册阈值**，不写结论。
现在就写"接近"，是拿设计冒充结果——我们不做。

## 引用格式

`文件:行 + sha8 + 日期`，三者缺一视为陈旧。
例：`README.md:3 + 4f7e94e9 + 2026-11-28`

## 许可

MIT + 保留条款，见 [`LICENSE`](./LICENSE)。
文字类材料 CC BY 4.0（见 [`NOTICE.md`](./NOTICE.md)）。

---

*English: see [`README.en.md`](./README.en.md). Chinese documents are authoritative.*
