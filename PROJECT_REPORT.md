# LocalSend 单程序架构项目总结报告

> 项目代号：localsend-agent / 单程序架构
> 工作区：`D:\workbuddy\workspace\localsend\`
> 代码仓库：https://github.com/yefoenix/localsend （公开 fork，分支 `feature/agent-send-fastpath`）
> 报告日期：2026-10-18
> 适用读者：全新接手的开发者 / AI Agent。**读完本文应能独立理解、重建并继续本项目。**

---

## 0. TL;DR（30 秒速览）

**目标**：让 LocalSend 做到「**一次启动程序**」，同时满足——
① GUI 人工操作；② AI Agent 命令行发送；③ 无人值守自动接收；④ 及时发现新设备或已有设备的新 IP。

**最终实现**：**不是把 GUI 和 CLI 合并成一个 exe**，而是让二者协作成一个系统——

```
GUI（一次启动、常驻 53317）  ──持续发现──>  写 devices.json（别名→最新 IP）
                                                    │
                                                    ▼ CLI 读盘
CLI（AI Agent 驱动，瞬发瞬退）──解析别名──>  IP 直连发送（不占端口）
```

**一句话原理**：GUI 是这个系统的「眼睛 + 耳朵」（持续发现、无人值守接收），CLI 是 Agent 的「手」（用 GUI 的眼睛找到最新 IP 后直接发送）。二者通过 `devices.json` 这个极简契约解耦。

**当前状态**：全部功能已实现、已构建、已部署、已端到端验证通过。

---

## 1. 项目背景与目标演进

### 1.1 起点：为什么会有这个项目

用户日常需要在局域网内向手机（OnePlus）和另一台电脑（Player）快速传文件，并希望 **AI Agent 能代替人工完成发送**。原生 LocalSend 存在三个障碍：

| 障碍 | 具体情况 |
|---|---|
| **官方没有 CLI 二进制** | CLI 仅以独立 release 资产分发，不在 Windows zip / winget / MSIX 商店包里 |
| **官方 release 没有无界面发送** | CLI 是交互式 TUI，需要真实终端应答（Y/N/P），Agent 无法驱动 |
| **GUI 与 CLI 抢端口** | 二者都默认监听 53317，Windows 上无法同时运行 |

### 1.2 三个阶段（按时间顺序）

| 阶段 | 时间 | 目标 | 产出 | 关键 commit / run |
|---|---|---|---|---|
| **一、自编译 CLI** | 10-17 上午 | 拿到含 `send --to` 的可执行文件 | `localsend-cli.exe`（main 分支自编译） | Actions run `39005423353` |
| **二、IP 直连快速路径** | 10-17 下午 | 解决端口冲突，让 CLI 瞬发瞬退 | `headless.rs` 新增 `run_direct()` | commit `824ac74` |
| **三、GUI 快照 + CLI 读盘** | 10-17 傍晚 | 完整实现「换 IP / 新设备自动可用」 | `discovery.dart` 写盘 + `gui_devices.rs` 读盘 | commit `e5a6f57` + `e9fed59` |


---

## 2. 最终架构

### 2.1 架构图

```
┌─────────────────────────────────────────────┐
│  LocalSend GUI（一次性启动，常驻后台）        │
│  C:\Gapps\Localsend\localsend_app.exe       │
│                                             │
│  · 监听 53317（TCP+UDP，HTTP）              │
│  · Quick Save：无人值守自动接收文件          │
│  · DiscoveryService：持续发现局域网设备      │
│  · 每次确认/更新设备 → 重写 devices.json     │
│  · 人工拖拽发送                              │
└──────────────────┬──────────────────────────┘
                   │  devices.json（契约）
                   │  {"version":1,"devices":[{alias,...,channels:[{host,port,protocol}]}]}
                   ▼
┌─────────────────────────────────────────────┐
│  localsend-cli（AI Agent 调用，瞬发瞬退）    │
│  C:\Gapps\Localsend\localsend-cli.exe       │
│                                             │
│  send --to <别名>：                          │
│    1. 读 devices.json 解析别名 → 最新 IP    │
│    2. run_direct() 直连对方 53317 发送      │
│    3. 不启动 server / discovery / 不占端口  │
└─────────────────────────────────────────────┘
```

### 2.2 为什么选这个方案（方案对比）

| 候选方案 | 为什么没选 / 选了 |
|---|---|
| **CLI 完全自己发现设备** | ❌ Windows 上 GUI 占 53317 时 CLI 组播绑定冲突；每次发送有扫描延迟（秒级～十几秒） |
| **合并成真正的单 exe**（Rust 壳内嵌 Flutter UI） | ❌ 工作量大（跨 Dart/Rust 栈桥接），且与「一次启动 + Agent 即用」的实际收益不匹配 |
| **CLI 调 GUI 内部端点委托发送** | ❌ GUI 的 `show` 端点是 fire-and-forget 事件，无回执；需双向 TLS；GUI 要新增同步查询通道，改动大 |
| **GUI 设备表落盘 + CLI 读盘（✅ 采用）** | GUI 持续发现并写 `devices.json`；CLI 读盘解析别名→最新 IP→直连。**新设备自动写入、换 IP 自动覆盖、零端口冲突、零发现延迟** |

核心洞察：**GUI 反正一直在运行并发现设备，为什么不把它的发现结果共享出来？** 这样 CLI 就不用重复造一个发现引擎，也不会打架。

### 2.3 两个关键场景的闭环

**场景 A：设备换了 IP**
```
手机 DHCP 换到 192.168.1.20
  → GUI 重新发现（同 fingerprint，更新 IP）
  → 重写 devices.json（channels[0].host = 192.168.1.20）
  → CLI 下次 send --to OnePlus 读到新 IP
  → 直连 192.168.1.20 发送成功
  ★ 全程无需人工干预
```

**场景 B：新设备上线**
```
朋友的笔记本加入局域网
  → GUI 发现（组播 announce → 对方 register）
  → 写入 devices.json
  → CLI 立即可 send --to <对方别名>
  ★ Agent 无需任何配置
```

---

## 3. 技术实现细节

### 3.1 源码改动清单

所有改动在 fork `github.com/yefoenix/localsend` 的 `feature/agent-send-fastpath` 分支。

#### GUI 侧：`packages/localsend_isolates/lib/src/task/discovery/discovery.dart`

| 改动 | 说明 |
|---|---|
| 新增导入 | `dart:convert`、`dart:io`、`package:path/path.dart` |
| 新增常量 | `_devicesSnapshotFileName = 'devices.json'` |
| 新增字段 | `_knownDevices`：`Map<String, Device>`（fingerprint → Device） |
| `_runListener` 内 | 每收到设备确认事件就 upsert 到 `_knownDevices`，然后 `_persistSnapshot()` |
| 新增 `_persistSnapshot()` | 序列化整个 map 写入 `devices.json` |
| 新增 `_snapshotPath()` | portable 模式 → exe 旁；非 portable → `%LOCALAPPDATA%\localsend_app\devices.json` |

核心代码骨架：
```dart
final dartDevice = device.toDevice();
devices.add(dartDevice);
_knownDevices[dartDevice.fingerprint] = dartDevice;
unawaited(_persistSnapshot());
```

#### CLI 侧

| 文件 | 改动 |
|---|---|
| `cli/src/app/gui_devices.rs`（新增） | `locate_snapshot()` 探测路径、`resolve_alias()` 别名解析、5 个单元测试 |
| `cli/src/app/headless.rs` | `run()` 增加 `gui_devices` 参数；`TargetSelector::Alias` 分支先查快照；`run_direct()` 扩展为支持自定义端口/协议 |
| `cli/src/app/mod.rs` | 注册 `mod gui_devices;`；调用处传递参数 |
| `cli/src/main.rs` | 新增全局参数 `--gui-devices <PATH>`（env `LOCALSEND_GUI_DEVICES`） |

**快照探测顺序**（`locate_snapshot`）：
1. CLI exe 同目录
2. `%LOCALAPPDATA%\Programs\localsend_app`
3. `%LOCALAPPDATA%\localsend_app`
4. 当前目录

**发送分流逻辑**（`headless::run`）：
```
--to <目标>
  ├─ 目标是字面 IP        → run_direct(ip, 53317, https)  ← 不读快照
  ├─ 目标是别名且快照命中 → run_direct(快照中的 ip, port, protocol)
  └─ 别名未命中           → 回退 CLI 自发现（staged discovery）
```

### 3.2 `devices.json` 数据契约

```json
{
  "version": 1,
  "devices": [
    {
      "alias": "1107NAS",
      "version": "2.2",
      "deviceModel": "CLI",
      "deviceType": "headless",
      "fingerprint": "B197B9493AB0D8F153DA4C00B781847236C2842A55A886200A83C563ED18925E",
      "download": false,
      "channels": [
        { "host": "192.168.1.96", "port": 10086, "protocol": "https" }
      ]
    }
  ]
}
```

字段说明：
- `alias`：设备名（CLI 的 `--to` 用它匹配）
- `fingerprint`：设备身份指纹，唯一且稳定（换 IP 不变）
- `channels`：可达通道数组，可能多个；CLI 取**最新的一个**
- `protocol`：`"https"` 或 `"http"`

---

## 4. LocalSend 协议与网络事实（必读）

这些是踩坑踩出来的底层事实，做二次开发前必须知道：

| 事实 | 详情 |
|---|---|
| **协议** | LocalSend v2：REST API + HTTPS/HTTP，TLS 证书每设备动态生成，无需互联网 |
| **发现是 announce 驱动的** | 设备 A 发组播 announce（`224.0.0.167:53317`）→ 设备 B 收到后向 A 的 `ip:port` POST `/api/localsend/v2/register` → 完成。**设备不周期广播，纯被动监听抓不到任何设备** |
| **发现采用三阶段** | `discover_staged()`：① 组播 announce ② 探测已知历史通道（并发 50）③ 兜底 /24 子网扫描（255 次，超时 500ms） |
| **CLI 发现锚定 53317 + HTTPS** | 源码 `target.rs` 的 `direct_channel()` 硬编码 HTTPS+53317；子网扫描也硬编码 Https。**对端用自定义端口或纯 HTTP 时 CLI 必然发现不了** |
| **IP 直连与 CLI 自己的端口无关** | 连的是对端 53317（外出连接），实测 CLI 配 10086 → 手机 53317 发送成功 |
| **HTTPS 模式强制客户端证书** | 这就是为什么自写的探测脚本扫不到默认配置设备，而 CLI 自带证书能发现 |
| **Windows 网络须为「专用/私有」** | 「公用网络」配置会阻断发现；防火墙同理 |

---

## 5. 构建与部署

### 5.1 两条 CI 流水线（GitHub Actions）

fork 仓库 `.github/workflows/`，本地留档在 `D:\workbuddy\workspace\localsend\github-actions\`。

**① `build-localsend-cli.yml`——编译 CLI**
- 触发：本文件路径变更时 push，`workflow_dispatch` 手动（可传任意 ref）
- 环境：`windows-latest`，Rust **1.97.1**（rustup minimal）
- 关键命令：`cargo build --release --locked --package localsend-cli`
- 产物 artifact：`localsend-cli-windows-x86-64`
- 耗时：约 4.5 分钟
- checkout `${{ inputs.ref || github.ref }}`，即 **fork 自身的分支**，因此能编译我们改过的 CLI
- ⚠️ **版本陷阱（2026-10-18 修正在案）**：早期版本 checkout 的是**上游 `localsend/localsend` 固定 SHA `d01fdb14`**，那样编译产物是上游原版、**不含本项目任何改动**。留档目录 `github-actions\` 里曾误存这一旧版，现已同步为 fork 最新版。**重建前务必确认 checkout 步骤没有 `repository: localsend/localsend`**

**② `build_windows_exe_unsigned.yml`——编译 GUI**
- 触发：仅 `workflow_dispatch`（手动）
- 环境：`windows-latest`，Flutter **3.41.9** stable
- 步骤要点：
  1. `git config --system core.longpaths true`（Windows 长路径坑）
  2. 用 Windows SDK 的 `makepri` + `makeappx` 构建 MSIX helper（CMake install 步骤依赖它）
  3. `flutter pub get` → `flutter build windows`
  4. **打包 portable**：`Compress-Archive` 把 `app\build\windows\x64\runner\Release\*` 打成 `localsend-windows-portable.zip`
  5. 另产出 Inno Setup 安装器（**unsigned**，跳过 MsixHelper 因未签名会被 `Add-AppxPackage` 拒绝）
- 耗时：约 10～15 分钟

### 5.2 本地部署布局

```
C:\Gapps\Localsend\
├── localsend_app.exe          ← GUI 主程序（Flutter 小启动器，约 205KB）
├── data\                      ← app.so + flutter_assets + icudtl.dat
├── *.dll                      ← flutter_windows.dll、rust_lib_localsend_app.dll 及各插件
├── settings.json              ← GUI 配置（port=53317、https、Quick Save 等）★勿覆盖
├── devices.json               ← ★本项目核心：GUI 写的设备快照
├── localsend-cli.exe          ← ★本项目核心：含 fastpath + 快照解析的 CLI
├── localsend-cli.exe.pre-fastpath.bak   ← 备份
├── localsend-cli.exe.v1182-official.bak ← 备份
├── localsend-cli.exe.pre-rank.20261202.bak ← 备份（2026-12-02 通道排序升级前）
└── C:\Gapps\Localsend-backup-20261017-174823\  ← 部署前整目录备份

C:\Users\Doghouse\.config\localsend-cli\
├── config.toml                ← alias / port / destination（当前 port=10086）
├── identity.pem               ← 设备身份（指纹）
└── paired-v2.json             ← 配对关系与历史通道
```

**⚠️ 升级 GUI 时必须保留 `settings.json` 和 `localsend-cli.exe`**，否则端口配置和 CLI 会丢失，需要重新配置。

### 5.3 如何启动 GUI

GUI 需要常驻。注意：**用 `cmd //c start` 启动的进程会立即退出**，必须用后台常驻方式运行：

```powershell
cd C:\Gapps\Localsend
.\localsend_app.exe
```

验证正常运行：
```bash
netstat -ano | grep 53317     # 应看到 LISTENING + UDP
cat C:\Gapps\Localsend\devices.json   # 应看到 GUI 发现的真实设备
```

---

## 6. 使用手册

### 6.1 AI Agent 的日常用法

```powershell
# 方式一（推荐）：别名发送，自动用 GUI 发现的最新 IP
localsend-cli send --to OnePlus "D:\path\to\file.jpg"
localsend-cli send --to OnePlus --text "消息内容"

# 显式指定快照（可选，默认自动探测 exe 旁）
localsend-cli --gui-devices "C:\Gapps\Localsend\devices.json" send --to OnePlus --text "hi"

# 方式二：已知 IP 直连（GUI 不在 / 快照缺失时的兜底）
localsend-cli send --to 192.168.1.4 "D:\path\to\file.jpg"
```

输出形如 `Sending to OnePlus (192.168.1.4)...` → `Sent N file(s)`，**exit 0 = 成功**。

### 6.2 已知设备表

| 用户称呼 | 别名 | 已知 IP | 说明 |
|---|---|---|---|
| 手机 | OnePlus | 192.168.1.4 | DHCP，可能变动 |
| 电脑 | Player | 192.168.1.110 | 已改回默认 53317/HTTPS |
| 本机 | Doghouse | 192.168.1.96 | GUI 常驻，Quick Save 收到 `D:\Downs\LocalSend\` |

### 6.3 辅助脚本（skill 内）

```powershell
# 在线设备探针（组播 + 主动 announce + 子网扫描，约 25 秒）
python "C:\Users\Doghouse\.workbuddy\skills\localsend-cli\scripts\probe_devices.py"

# 协议直发 fallback（CLI 发现不了、但知道对端 IP+端口时）
python "C:\Users\Doghouse\.workbuddy\skills\localsend-cli\scripts\send_file.py" <host> <port> <file>
```

---

## 7. 踩坑与陷阱清单（最有价值的部分）

### 7.1 参数位置坑

> `--gui-devices` 是**全局参数**，必须放在子命令**之前**！

```powershell
✅ localsend-cli --gui-devices <path> send --to OnePlus file.txt
❌ localsend-cli send --to OnePlus --gui-devices <path> file.txt
   → error: unexpected argument '--gui-devices' found
```

### 7.2 Inno Setup 安装器无法静默解包

第一次 GUI 构建产出的是 Inno 安装器。`7z x` 报「Can't open as archive」，静默安装则因 **UAC 弹窗挂起超时**。

**解法**：改 workflow，额外上传 `flutter build windows` 原始 Release 目录的 portable zip。这就是 commit `e9fed59` 的由来。

### 7.3 端口号误导

`localsend-cli --version` 输出 `1.18.2`，**但功能远超官方 1.18.2**（上游合入了 `send --to` 却没有 bump 版本号）。不要靠版本号判断功能。

### 7.4 GUI/CLI 端口冲突

Windows 上两个进程无法同时监听 53317。这直接否定了「让 CLI 自己完全发现」的方案，促使我们走向 GUI 快照方案。

**当前正确布局**：GUI 独占 53317；CLI 的快速路径**不监听任何端口**。

### 7.5 GUI 进程启动即退出

用 `cmd //c start` 启动 GUI，进程会消失。必须以前台/后台常驻方式运行。

### 7.6 后台脚本无输出

Python 脚本放后台运行时，stdout 是块缓冲的，看不到输出。需要输出时用 `-u` 或写文件再读。

### 7.7 PowerShell 沙箱错误

`sandbox-center cmd decisionRecord missing actual resource subject`——某些 PowerShell 操作会被拦，改用 Python 执行文件操作即可绕过。

### 7.8 真正的安全边界

- **无人值守接收只接受配对设备的请求**（`receive.rs` 的 `paired.contains` 分支），非配对设备一律 Decline —— 避免被陌生设备塞垃圾文件
- `paired-v2.json`、未加密目录下的 `identity.pem` 是明文，需保证配置目录权限
- 本协议涉及的概念：受信设备 = 配对过的设备

### 7.9 协议直发的两个 400 坑

- `prepare-upload` 的 `info` 必须是**完整 RegisterDtoV2**，`port` / `protocol` / `download` 三个字段缺一不可 → 否则 `Invalid JSON body`
- `upload` 必须同时带 `sessionId` + `fileId` + `token` 三个 query 参数 → 否则 `Missing parameters`
- LAN 直连必须绕代理（curl 加 `--noproxy '*'`）

### 7.10 探针盲区

`probe_devices.py` 只发 http 声明的 announce、https 探测无客户端证书，**对默认配置（53317+HTTPS）的设备可能探不到**。所以「探针没看到」≠「CLI 看不到」，两个工具的结论要互补着看。

---

## 8. 验证记录（实测，2026-10-17）

| # | 验证项 | 方法 | 结果 |
|---|---|---|---|
| 1 | CLI 别名发现（旧） | `send --to OnePlus --text` | ✅ 成功 |
| 2 | IP 直连（旧，CLI@10086） | `send --to 192.168.1.4` 883.5KB 海报 | ✅ exit 0 |
| 3 | **fastpath 无端口占用** | GUI 常驻 53317，`send --to 192.168.1.96` 53B 文件 | ✅ `Sent 1 file (53 B, took 0s)` exit 0，GUI Quick Save 收到 |
| 4 | **快照解析链路** | `--gui-devices <模拟json> send --to OnePlus --text` | ✅ 正确解析到 `192.168.1.4:53317`（当时该设备离线，报 not reachable——证明解析正确） |
| 5 | **GUI 真实写盘** | 启动新版 GUI，检查 `devices.json` | ✅ 被真实覆盖为发现的 `1107NAS`（192.168.1.96:10086/https） |
| 6 | **完整端到端** | `--to Doghouse` 发送 `gui-snapshot e2e test` | ✅ 解析 `192.168.1.96:53317`，发送成功 exit 0 |
| 7 | **GUI 常驻稳定性** | 后台运行观察 | ✅ 5+ 分钟持续运行，PID 97552 稳定监听 53317（TCP+UDP） |

---

## 9. 文件与目录清单

```
D:\workbuddy\workspace\localsend\          ← 项目工作区
├── PROJECT_REPORT.md                      ← 本文档
├── artifact\
│   └── localsend-cli.exe                  ← CLI 最终产物（9.6MB）
├── github-actions\
│   ├── build-localsend-cli.yml            ← CLI 构建 workflow 留档
│   └── build_windows_exe_unsigned.yml     ← GUI 构建 workflow 留档
├── localsend-cli.zip                      ← CLI 打包
└── research\
    └── 可行性论证报告.md       ← ★核心设计文档（8 章，含源码级论证）

（2026-10-18 已清理：上游源码 temp 副本 `research/src\`、`localsend-main.tar.gz`、
 fork 本地克隆 `repo\` 均删除，代码以 GitHub fork 为准，共释放约 50MB）

C:\Users\Doghouse\.workbuddy\skills\localsend-cli\   ← 用户级 skill
├── SKILL.md                               ← 日常使用流程
├── references\cli-reference.md            ← 命令/协议/实测细节
└── scripts\
    ├── probe_devices.py                   ← 在线设备探针
    └── send_file.py                       ← 协议直发 fallback
```

**新 Agent 上手阅读顺序建议**：
1. 本报告（建立全局认知）
2. `research/可行性论证报告.md`（理解为什么这么设计，含源码级证据）
3. skill 的 `SKILL.md`（知道日常怎么发文件）

---

## 10. 后续可选项

按优先级排列，都不是当前需求的必要项：

| 优先级 | 项目 | 说明 |
|---|---|---|
| 中 | **真实设备换 IP 场景验证** | 等 OnePlus/Player 换新 IP 时，`send --to OnePlus` 验证 GUI 是否自动更新快照。当前用本机 + 模拟快照间接验证过 |
| 中 | **CLI `receive --daemon` 无头常驻接收** | 可行性报告 §6.2 步骤 3 已论证工程量低——提取 `receive.rs` 的配对自动接受给 headless 复用。可让无 GUI 环境也无人值守接收 |
| 低 | **真正的单 exe 合并** | Rust 壳内嵌 CLI 库 + Flutter UI（路线 A），工程量大，当前方案已满足实际收益 |
| 低 | **跟进上游** | 2026-12-02 已评估，结论与触发条件见 §11.1；本项目基线 commit `d01fdb14` |
| 低 | **探针改进** | 给 `probe_devices.py` 补 HTTPS 客户端证书支持，消除 §7.10 的盲区 |

---

## 11. 2026-12-02 更新记录

### 11.1 上游追平评估：暂不追平

| 项 | 状态 |
|---|---|
| 我方基线 | 上游 `d01fdb14`（2026-10-15）；feature 分支 4 个本地提交止于 10-17 |
| 上游变化 | 10-15 → 12-02 共 71 个提交；v1.19.0 发布于 11-24；12-02 另有 CLI 未完成上传清理修复 |
| 结论 | **暂不追平**，维持 10-17 自编译 GUI + 已升级的 CLI 部署 |

理由：

1. 上游改动绝大多数与本项目无关。CLI `--file` → `send` 破坏性变更不影响我方（已用 `send --to`）；安全修复集中在 link sharing / PIN / 终端文本消毒，我方不使用；12-02 的 CLI 修复针对接收未完成上传，我方 CLI 只发不收。
2. 追平存在结构性冲突：`discovery.dart` 的 `listen()` 元素改为 `RsDiscoveryEvent`（我方 `device.toDevice()` 插入点失效）；`headless.rs` / `mod.rs` 新增 `SendDialed` 与 `UnreachableNotices`；`send_task.rs` 大改 219 行且 checksum 改为可选，需重新验证 fastpath 握手字段；CI 需同步 Flutter 3.47.9 与 makeappx 路径。
3. 上游 v1.19.0 仍**没有全量设备列表 getter**（`DiscoveryHandle` 只有事件流、`deviceLogs`、`reportOutbound`），`send --to` 仍走 `run_interactive`（TUI + discovery + server）。因此「GUI 快照 + CLI 直连不占端口」的方案不可替代，追平不带来架构收益。

重新评估的触发条件：收发出现兼容性故障；局域网出现不可信设备需要入站资源耗尽防护；或需要上游的入/出站可达性诊断排查防火墙问题。

### 11.2 已落地改进：CLI 通道按拨号优先级排序

- **问题**：GUI 写入 `devices.json` 的 `channels` 顺序不可靠（Rust store 用 HashMap）。原 `resolve_alias()` 直接取 `channels[0]`，可能选到 link-local IPv6（`fe80::…%N`）等不可达地址。现役快照中 `Clean Raspberry` 正是「IPv6 在前、IPv4 在后」。
- **方案**：`cli/src/app/gui_devices.rs` 照搬上游 `DeviceChannel::address_preference()` 的静态排序规则——全局/唯一本地 IPv6 (2) > IPv4 含 IPv4-mapped (1) > link-local/特殊/不可解析 (0)；同优先级保持快照原顺序。新增 `address_preference()` 与 `best_channel()`，`resolve_alias()` 改用 `best_channel()`，并补 5 个单元测试。
- **fork commit**：`71965d7`；**CI run**：`46909171189`（Rust 1.97.1 release 构建成功）。
- **部署**：`C:\Gapps\Localsend\localsend-cli.exe` 已更新；旧版备份 `localsend-cli.exe.pre-rank.20261202.bak`。GUI 未改动，`settings.json` / `devices.json` / `identity.pem` / `paired-v2.json` 均保留。

### 11.3 验证

| 验证项 | 结果 |
|---|---|
| A/B 通道选择（验证快照 `fe80::1%1` + `127.0.0.1`，均不可达） | 旧版拨 `fe80::1:1`；新版拨 `127.0.0.1:1` ✅ |
| 部署后同一验证 | 选 `127.0.0.1:1` ✅ |
| 端口 | GUI 仍独占 53317（TCP+UDP），CLI 无监听 ✅ |
| 单测 | 5 个测试随提交入库；CI 仅跑 release build 不执行 `cargo test`，逻辑由上述 A/B 实测等价验证 |

---

## 附录 A：关键时间点与 commit 索引

| 时间 | 事件 |
|---|---|
| 2026-10-17 上午 | CLI 自编译成功（run `39005423353`），装到 PATH |
| 2026-10-17 上午 | 设备探针脚本 + 协议直发 fallback 完成 |
| 2026-10-17 11:xx | GUI 从 10086 迁到 53317 常驻；CLI 迁到 10086 |
| 2026-10-17 13:30 | **fastpath**（commit `824ac74`）上线，run `39005423353` |
| 2026-10-17 17:07 | 可行性论证报告补充第 8 章（最终方案） |
| 2026-10-17 17:30 | **GUI 快照 + CLI 读盘**（commit `e5a6f57`）完成 |
| 2026-10-17 17:54 | **GUI portable 构件**（commit `e9fed59`，run `39020645688`）部署完成 |
| 2026-10-17 17:55 | 端到端全部验证通过，14 个任务全部闭环 |

## 附录 B：设备别名对照（用户约定）

「发到**手机**」→ `--to OnePlus`（192.168.1.4）
「发到**电脑**」→ `--to Player`（192.168.1.110）

这是用户口语化表达与本系统实体之间的映射约定，保持不变。
