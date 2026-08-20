# Android Temperature Dashboard

**单页温度 / 降频状态监控 App —— Kotlin + Jetpack Compose 原生实现**

一个简洁的 Android 监控面板：实时看当前温度和系统降频状态，配合可自定义阈值的通知提醒，并把数据长期记录下来，方便回看"什么时候开始热、热到什么程度、持续了多久"。

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-29%20(Android%2010)-blue)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4)
![License](https://img.shields.io/badge/license-MIT-green)

## 截图

<img width="1440" height="3168" alt="Screenshot_20260820_154750" src="https://github.com/user-attachments/assets/328ac950-f95a-4411-88d1-37c16f67f754" />
<img width="1440" height="3168" alt="Screenshot_20260820_154752" src="https://github.com/user-attachments/assets/77bf5dcd-06ca-409c-9958-190941a3d379" />
<img width="1440" height="3168" alt="Screenshot_20260820_154754" src="https://github.com/user-attachments/assets/dcb025ff-0653-40a3-a188-1e115234b16c" />


## 功能特性

### 实时监控
- 首页大字号显示当前设备温度与降频状态（基于电池温度传感器 + `PowerManager` Thermal API）
- 降频状态按系统原生 7 档（NONE / LIGHT / MODERATE / SEVERE / CRITICAL / EMERGENCY / SHUTDOWN）逐档展示，不做简化合并
- 首页自带最近 1 小时实时波形图：温度折线 + 降频阶梯区域共享同一条时间轴，一眼看出"温度升到多少度开始降频"
- 图表支持按住/拖动查看任意时刻的温度、降频状态与时间（十字线交互，不是只能点固定标记点）

### 历史记录
- 基于 Room 的历史数据库，自动保存每日温度/降频波形，最多保留 30 天，自动清理更早的数据
- 历史记录采样间隔可在 5 / 10 / 15 分钟之间选择；真正的每日峰值（最高温度、最严重降频）不受该间隔限制，一旦打破当天记录立即写入，不会因为没对齐采样节拍而漏记真实峰值
- 历史页支持按日期前后翻看，展示当天最高温度、最严重降频状态与完整波形
- 页面顶部同时展示"最近 30 天"最高温度与最严重降频的统计及发生日期

### 通知提醒
- 温度过高提醒与降频提醒可分别开关，阈值（温度 °C / 降频档位）均可自定义
- 通知内容同时展示温度与降频状态，避免只看到一半信息
- 常驻通知实时显示当前温度与降频状态，随刷新间隔更新，不是一句不变的"监测中"文案
- 内置阈值回滞（hysteresis），避免数值在临界点附近抖动导致重复轰炸通知

### 后台可靠性
- 采样与通知判断全部在前台服务（Foreground Service）内完成，不依赖 Activity/Compose 生命周期
- 前台服务持有唤醒锁（`PARTIAL_WAKE_LOCK`），解决"锁屏后台收不到通知，回到前台才补发"的常见问题
- 正确处理 Android 10~16 的前台服务类型差异（`ServiceCompat.startForeground`）
- 设置内提供电池优化白名单、厂商自启动管理（小米/华为/OPPO/vivo/三星/一加）的一键跳转入口
- 用户离开 App 时自动销毁 Activity 释放 Compose 占用的内存，前台服务不受影响、继续在后台运行；重新打开是一次轻量冷启动，不丢数据

### 其他
- **系统温控 API 异常检测**：部分深度定制 ROM 未正确实现标准 Thermal HAL，导致系统无论设备多烫都恒报"未降频"。当检测到设备已经发热（≥40°C）却持续 3 分钟未降频时，会提示用户这很可能是系统本身的读数异常，而不是本 App 判断错误；一旦之后观测到任意一次真实的非"未降频"状态，标记立即清除
- 多任务隐藏：可选择让 App 不出现在最近任务/多任务切换界面
- "关闭软件"按钮：需要彻底退出时一键停止后台监测并移除任务，和普通退到后台是两回事

## 技术栈

| 分类 | 选型 |
|---|---|
| 语言 | Kotlin 2.1.20 |
| UI | Jetpack Compose + Material 3（单 Activity，弹层式设置/历史页面，无 Navigation 依赖） |
| 图表 | 自绘 Canvas（未引入第三方图表库） |
| 持久化 | Room 2.7.1（历史数据）+ Jetpack DataStore（设置项） |
| 异步 | Kotlin Coroutines + Flow |
| 构建 | AGP 8.9.1 + KSP 2.1.20-2.0.1 |

## 系统要求

- **运行设备**：Android 10（API 29）及以上，重点适配 Android 16（API 36）
- **构建环境**：Android Studio（建议较新版本，需支持 Kotlin 2.1.x / KSP）、JDK 17
- 如本地 SDK Manager 尚未安装 Android 16 平台，可将 `app/build.gradle.kts` 中的 `compileSdk` 临时改为 `35` 先行编译，不影响功能


## 权限说明

| 权限 | 用途 |
|---|---|
| `POST_NOTIFICATIONS` | Android 13+ 发送通知需要的运行时权限 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` | 后台监测前台服务，Android 14+ 要求显式声明服务类型 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 引导用户将 App 加入电池优化白名单，提升后台监测可靠性 |
| `WAKE_LOCK` | 前台服务运行期间持有唤醒锁，防止锁屏后 CPU 休眠打断采样循环 |

不申请任何存储、位置、网络等权限——App 完全离线运行，所有数据只存在本地。

## 项目结构

```
app/src/main/java/com/thermalguard/app/
├── MainActivity.kt              # 唯一 Activity，负责启动页/权限申请/组装UI
├── ThermalGuardApp.kt           # Application：初始化通知渠道、恢复后台监测状态
├── data/
│   ├── MonitorRepository.kt     # 采样状态单例 + 实时波形内存缓冲区
│   ├── SettingsRepository.kt    # 用户设置持久化（DataStore）
│   ├── ThermalApiHealthRepository.kt  # 温控 API 异常检测的诊断状态
│   ├── TemperatureReader.kt     # 电池温度读取
│   ├── ThermalStatusMapper.kt   # Thermal Status 文案/颜色/图表压缩档位映射
│   └── history/                 # Room 历史数据层（entity/dao/database/repository）
├── notification/
│   └── NotificationHelper.kt    # 通知渠道与三类通知的构建/发送
├── service/
│   └── MonitorService.kt        # 前台服务：唯一的采样/通知判断/历史写入入口
├── ui/
│   ├── MainScreen.kt            # 首页
│   ├── SettingsScreen.kt        # 设置页（弹层）
│   ├── HistoryScreen.kt         # 历史记录页（弹层）
│   ├── chart/                   # 自绘温度+降频组合图表
│   └── theme/                   # Compose 主题
└── util/                        # 后台保活、多任务隐藏等系统交互工具
```

## 设计说明

- **"手机温度"取自电池温度传感器**：Android 未向普通第三方 App 开放整机/主板温度的公开 API，电池温度是业界通行、无需权限、几乎全机型可用的替代方案。
- **单进程架构，非分离进程**：前台服务与 UI 运行在同一进程中，实现简单、状态共享方便，代价是即使 UI 已销毁，Compose 框架类仍会常驻进程直到结束——这是已知的权衡，不是内存泄漏。
- **数据只存本地**：不上传任何数据到服务器，没有网络权限。

## License

[MIT](LICENSE)
