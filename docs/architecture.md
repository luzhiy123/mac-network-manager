# 开发架构

## 技术选型与职责

使用 SwiftUI、Swift Concurrency、Xcode 和 Swift Package。桌面 App 负责呈现和编辑，`launchd` 后台助手负责需要持续运行或系统权限的操作。两个网络依赖保留各自的发行和升级方式。

```mermaid
flowchart LR
    UI["SwiftUI 菜单栏与管理窗口"] <-->|"XPC 命令与状态"| AG["后台助手"]
    AG -->|"安装和读取状态"| USB["usb-android-tethering"]
    AG <-->|"进程管理与本地 API"| MH["Mihomo TUN"]
    AG -->|"地址变更、计数与绑口探测"| MAC["macOS 网络接口"]
    USB -->|"USB 会话与 DHCP"| MAC
    MH -->|"本地 SOCKS5"| MP["MonoProxy"]
    MH -->|"按规则绑定出口"| MAC
```

| 模块 | 职责 |
| --- | --- |
| `App` | SwiftUI 菜单栏、窗口、共享状态和表单交互 |
| `NetworkCore` | 网卡、代理和规则模型，规则校验与排序，出口选择策略，Mihomo 配置生成 |
| `NetworkAgent` | 组件生命周期、网络事件与探测、流量采集、配置应用和回滚 |
| `Adapters` | macOS 网络接口、USB 组件命令和 Mihomo 本地控制接口的适配 |
| `IPC` | App 与后台助手共享的命令、事件和状态数据类型 |

后台助手持有运行状态并处理连续的网络变化。界面经 XPC 请求安装、更新、启停和应用规则，订阅状态快照。系统授权由 macOS 处理，后台助手接受固定的组件操作和经过校验的配置。 [Apple Service Management](https://developer.apple.com/documentation/servicemanagement/smappservice)

## 依赖管理与运行接口

| 依赖 | 首版集成方式 |
| --- | --- |
| `usb-android-tethering` | 使用 Homebrew 公式构建，经系统授权注册上游 `launchd` 服务。通过 `status --json` 读取组件和设备状态，并从 macOS 获取接口、IP 和计数信息。服务负责连接手机和恢复 DHCP。[安装和状态接口](https://github.com/frosty-universe/usb-android-tethering/tree/v0.2.1#install) |
| Mihomo | 下载对应架构的官方发行包并核对摘要。由后台助手启停 TUN，通过本地 API 应用配置、切换出口及读取规则、连接和日志。[发行包](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.34) · [本地 API](https://github.com/MetaCubeX/mihomo/blob/v1.19.34/hub/route/server.go#L124) |
| MonoProxy | 读取本地 SOCKS5 端点。代理测试使用实际请求，代理进程的上游连接由专门规则直连选定的公网出口。 |

Mihomo 控制接口使用受限的本地 Unix socket。代理凭据如需保存，使用 macOS 钥匙串。用户配置和已生效的 Mihomo 配置各自具有版本记录，便于确定回滚目标。

## 健康探测与流量采样

后台监听接口和 IP 地址变化，并执行绑定指定接口的公网探测。USB 在取得有效 IPv4 且通过公网探测后进入可用状态。接口缺失或地址失效触发立即重新判断，短暂的探测失败采用连续采样确认。Wi-Fi 公网探测与 GitLab 探测各自维护状态。USB 恢复时通过控制 API 切换公网出口，运行中的 TUN 保持。新连接使用新的出口决策。

物理网卡速率由 macOS 64 位接口字节计数器与采样间隔计算。接口被重建或计数回退时重设采样基线。USB 配对接口只统计系统侧接口。Mihomo 的连接数据用于展示规则与逻辑出站，物理出口按可取得的接口或连接证据确认。

## 配置应用

```mermaid
flowchart TD
    Edit["编辑代理或规则"] --> Validate["生成并校验候选配置"]
    Validate -->|"通过"| Reload["通过本地 API 重载"]
    Validate -->|"失败"| Error["显示错误并保留生效配置"]
    Reload -->|"成功"| Store["保存生效版本并同步状态"]
    Reload -->|"失败"| Rollback["恢复上一份可用配置"]
    Rollback --> Error
```

运行时选路和用户配置更新是独立操作。健康状态变化切换已定义的出口，用户编辑规则才生成新配置。后台串行处理组件操作和配置应用，界面区分编辑中的配置与已生效版本。 [Mihomo 配置重载接口](https://github.com/MetaCubeX/mihomo/blob/v1.19.34/hub/route/configs.go#L391)
