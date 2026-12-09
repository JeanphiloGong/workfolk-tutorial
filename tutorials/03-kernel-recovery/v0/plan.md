# kernel/recovery/V0

- id: kernel/recovery/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K1 的已重放改动
- files: [design.md]

## 目标与现状

K1 的授权、请求和结果事件只保存在内存中。

持久化有完整性标记的事件，第二个进程可还原 Run，安全的失败或过期任务可以创建新尝试。

## 边界与前置

教学存储使用本地单写入者文件和原子替换。多写入者协调、电源故障持久性和外部副作用对账需要生产存储与工具协议。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [K1](../../02-kernel-runtime/v1/02-kernel-runtime.md)

## 设计验收与交接

持久化一个失败 Run，启动新 Kernel 并重试成功，再用第二个 Node 进程核对两个 Run 和序号。模拟过期、迟到、取消后未知工具效果、截断、版本不匹配和 Checkpoint 不一致。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
