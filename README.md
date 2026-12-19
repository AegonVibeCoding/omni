# ⚡ OmniCopy Pro — 极速跨平台双向复制交易终端

> **当前最新发布版本：`v1.0.2`** · 支持 **ATAS 8 / MT5 / MT4 / Tradovate** 跨平台双向复制跟单

[![下载最新版](https://img.shields.io/badge/下载绿色免安装版-v1.0.2-2563eb?style=for-the-badge)](https://github.com/AegonVibeCoding/omni/releases/latest)

---

## v1.0.2 更新说明

[下载 Windows x64 免安装包](https://github.com/AegonVibeCoding/omni/releases/download/v1.0.2/OmniCopy-v1.0.2-win-x64.zip) · [更新清单](https://github.com/AegonVibeCoding/omni/releases/download/v1.0.2/latest.json)

SHA-256  `37AC554A68002836510A6625E8E9480F7974A0A69AE4FF4F79694FBABA2121F2`

- 优化 MT5 图表 EA 与本地桥的指令传递。本地转发计时从 Hub 回调开始，到 EA 首次调用 `OrderSend` 前结束，面板同时显示有效样本数、均值、P50 和 P95。
- 保留主账户成交到跟单回执、匹配成交的端到端计时，单列券商响应时间。跨系统时间戳可能受时钟偏差影响。
- 加强重复及乱序回执、断线重连和不完整持仓快照的处理。控制台显示待确认指令、重连后结果未知的指令、仓位差异和写库异常。

**验证范围**  本版已通过隔离回归和打包自检，尚未完成真实 MT5 环境验收。本地转发均值低于 2 ms 是优化目标。终端调度、前一笔同步发单排队等仍会影响实际延迟。

### 已有用户升级须知

1. 在维护窗口暂停跟单，核对仓位并确认没有在途指令，备份原程序、`hub/data`、EA 和桥接 DLL。新包的启动脚本会关闭已运行的同名 Hub。
2. **Hub 在线更新不会替换已安装的 MT5 桥接 DLL。** 下载完整压缩包，退出占用 DLL 的 MT5 终端，将 `mt/bin/OmniCopy.MtBridge64.dll` 复制到该终端数据目录的 `MQL5/Libraries`，将 `mt/OmniCopyEA.ex5` 复制到 `MQL5/Experts`。
3. 重新加载 MT5 图表 EA v1.03，同一终端只加载一份，避免与旧版 Service 同时运行。先用模拟账户验证开平仓、重连、回执和仓位一致性。

---

## 📥 下载与安装（绿色免安装 · 解压即用）

1. 前往 [**Releases 发布页**](https://github.com/AegonVibeCoding/omni/releases/latest) 下载最新的 **`OmniCopy-v1.0.2-win-x64.zip（解压后即 OmniCopy-绿色免安装版）`**。
2. 将压缩包**完整解压**到任意文件夹（例如桌面或 `D:\OmniCopy`，适用于 64 位 Windows 10 / 11，无需安装任何运行库）。
3. 双击 **`启动OmniCopy.bat`**，浏览器会自动打开本地控制台：`http://127.0.0.1:18660`。

---

## ✨ 核心特性

- **零配置跨平台品种智能映射**：内置 25+ 主流期货与 CFD 双向自动识别与合约价值等价手数换算（如 `NASUSD / NAS100 / USTEC ↔ MNQ / NQ`、`XAUUSD ↔ MGC / GC`、`SPXUSD / US500 ↔ MES / ES`、`USOUSD / USOIL ↔ MCL / CL` 等，自动兼容 `.p` / `.cash` / `m` 等券商后缀）。
- **毫秒级双向相互跟单（`A <-> B` 同时开启）**：内置防回环成交回声抑制、跨角色物理仓位同步与同终端单主热备锁，任一端开仓均可在另一端手动加减仓、反手或平仓。
- **在线更新**  通过控制台的 **版本更新** 下载并校验安装包，也可导入本地 `.zip`。更新前请备份本地数据，MT5 桥接 DLL 需单独部署。
- **一键脱敏诊断日志导出**：点击控制台右上角 **`导出日志`** 或双击 `导出诊断日志.bat`，一键打包全链路脱敏排查包。

---

## 🚀 快速接入指南

### A. 接入 ATAS 8
1. 在网页控制台点击 **【账户与桥接】→【一键安装 ATAS 插件】**（或双击 `安装ATAS插件.bat`）。
2. 启动 ATAS 打开目标品种图表，在顶部 **【指标 (Indicators) → OmniCopy】** 中添加 **【OmniCopy 极速双向跟单桥】** 即可自动上线。

### B. 接入 MT4 / MT5
1. 启动并登录 MT4 / MT5，在网页控制台 **【账户与桥接】** 点击对应终端右侧 **【一键部署】**。
2. 在 MT4 / MT5 菜单 **【工具 → 选项 → EA 交易】** 勾选 **允许自动交易/算法交易** 与 **允许 DLL 导入**。
3. 在左侧导航器右键刷新 **【EA 交易】**，将 **`OmniCopyEA`** 拖到**任意 1 张图表**即可自动接管全品种。

### C. 接入 Tradovate（含 Topstep / FundedNext / Apex 等账户）
- 点击网页右上角 **【连接 Tradovate】**，按向导登录即可自动同步会话与实时持仓。

---

> **风险提示**：首次配置或更换券商品种后，请务必先使用模拟盘最小手数测试开平仓，确认品种映射与手数比例符合预期后再投入正式交易。
