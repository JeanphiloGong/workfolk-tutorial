# App Package 契约

App 定义自己的领域规则和状态。通过已注册的 Package 获取执行权限，再向 Host 提供命令与投影。A1 建立接入，E0 增加版本生命周期。 [A1 接口](../tutorials/05-app-sdk/v1/api.md) · [E0 接口](../tutorials/08-extensibility/v1/api.md)

## 安装和作用域

| 接口 | 字段与责任 |
| --- | --- |
| `Manifest` | `id`、`name`、正整数 `version`、`sdkVersion: 1`、`capabilities` |
| `AppPackage.open` | 接收 `ScopedRun`、实例 ID，E0 升级时可接收上一版导出状态。返回 App 实例 |
| `AppInstance` | `commands` 提供处理函数，`project()` 提供 JSON 读模型，E0 可声明 `exportState()` |
| `ScopedRun` | 从实例和 Manifest 填入 Task 的 ID 与 App ID，把 Grant 绑定到这次 Task。E0 每次启动前核对当前实例 ID |
| `Frame` | App 版本、`revision`、命令名、投影和该次命令产生的 Kernel 事件。E0 升级帧可附 `proposalId` |

App ID 为小写字母开头，余下使用小写字母、数字或连字符。注册的 App 是本机可信 TypeScript 代码。SDK 为其绑定 Task 和 Capability，业务角色与工具 Grant 由 App 的可信命令处理器确定。

## 命令与读模型

```text
HTTP JSON → Host 命令名和 expectedRevision → App 输入与策略
          → 可选的 ScopedRun → App 状态 → Projection 与 Kernel Event → Frame
```

同一 App 每次只运行一个命令。Host 在提交前校验当前 revision。命令的领域拒绝返回明确错误，成功处理后追加一帧。有些命令会把 Kernel 的运行失败写入新的业务投影，调用者应检查业务状态和事件。回放按提交顺序读取帧，控制室可回看对应事件。A1 的帧在 Host 进程内保存，K2 的文件回放属于 Kernel 执行日志。

`GET /api/apps` 列出 Manifest，`GET /api/apps/{id}/current` 返回一帧，`GET /api/apps/{id}/replay` 返回帧数组。命令入口为 `POST /api/apps/{id}/commands`，接受 JSON `{name,input,expectedRevision}`。旧 revision 返回 409，控制室重新读取历史并保留输入，不自动重交。

## 生命周期

E0 的 Registry 管理当前进程加载的包。升级校验 revision、SDK、版本和状态导出，打开候选版本并生成读模型后再切换。单步回滚用升级前的包和快照创建新实例，App 帧仍保留升级轨迹。卸载移除实例和帧，进程内重装从新的作用域与 revision 开始。未挂载和已退出的实例都不能用 `ScopedRun` 创建新 Run，已开始的 Run 仍服从 Kernel 的取消与租约规则。

App Builder 通过显式提案 ID 和目标 revision 绑定操作者批准。候选速记标签先在独立 Host 通过迁移检查，获准的工具再应用到目标实例。Builder 按目标升级帧的提案 ID、版本及 revision 核对是否生效，独立报告执行日志异常。历史不足时 `activated: null`，禁止自动重做或覆盖提案。默认 Host 不落盘；文件模式只留存 Kernel 事件。 [E0 实施](../tutorials/08-extensibility/v1/08-extensibility.md)
