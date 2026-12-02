# localsend 单程序架构 —— 成果归档

> 归档时间：2026-10-18
> 源工作区：`D:\workbuddy\workspace\localsend\`（已清空并删除）

## 入口

**`PROJECT_REPORT.md`** —— 项目总览，新读者从这里开始。
需要源码级设计论证再看 `research/可行性论证报告.md`（8 章）。

## 归档内容

| 路径 | 说明 |
|---|---|
| `PROJECT_REPORT.md` | 项目总结报告（入口文档，10 章 + 2 附录） |
| `research/可行性论证报告.md` | 源码级可行性论证 + 最终方案（§8） |
| `artifact/localsend-cli.exe` | CLI 最终产物（9.6MB，含 IP 直连 + 快照解析） |
| `localsend-cli.zip` | CLI 打包 |
| `github-actions/*.yml` | 两条 CI 构建流水线（重建必需） |
| `skill-localsend-cli/` | 用户级 skill 副本（留档） |

## ⚠️ 现役位置（成果仍在生效，此处仅为归档副本）

归档不等于卸载。以下组件仍在系统中正常工作：

- **GUI**：`C:\Gapps\Localsend\localsend_app.exe`（常驻 53317，写 `devices.json`）
- **CLI**：`C:\Gapps\Localsend\localsend-cli.exe`（2026-12-02 起含通道排序改进，commit `71965d7`）
- **设备快照**：`C:\Gapps\Localsend\devices.json`
- **skill（现役）**：`C:\Users\Doghouse\.workbuddy\skills\localsend-cli\`
- **源码**：GitHub fork `github.com/yefoenix/localsend`，分支 `feature/agent-send-fastpath`

## 2026-12-02 更新

- 完成上游追平评估：结论**暂不追平 v1.19.0**，理由与触发条件见 `PROJECT_REPORT.md` §11。
- 实施 CLI 快照通道排序改进：fork commit `71965d7`，CI run `46909171189`；新版 CLI 已部署，旧版备份为 `C:\Gapps\Localsend\localsend-cli.exe.pre-rank.20261202.bak`。
- `artifact/localsend-cli.exe` 与 `localsend-cli.zip` 是 2026-10-17 的归档副本，**不是现役版本**。
- 本目录 Markdown 文档线上归档于 `yefoenix/localsend` 仓库 `docs/archive` 分支。

## 一句话回顾

GUI 是系统的眼睛耳朵（持续发现 + 无人值守接收），CLI 是 AI Agent 的手（读 `devices.json` 拿到最新 IP 后直连发送）。二者的契约就是那个 `devices.json`。
