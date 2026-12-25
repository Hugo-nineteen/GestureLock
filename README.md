# 手势锁 (GestureLock)

一款专为 **iDroid** 及其分支 **FruitFrame** 打造的轻量、离线防误触 Android **LSPosed 模块**（后续将按用户需求持续适配其余 iDroid 分支）。  
由独立开发者 **Hugo** 设计与维护，采用 **免费闭源** 方式通过 GitHub Releases 发布官方正版安装包。

---

## 核心特性

- **专为 iDroid / FruitFrame 场景深度打磨**：自动识别目标进入/退出前台状态并防抖启停，同时保留 **iDroid / FruitFrame 内部上滑操作透传不误拦**，仅精准屏蔽 Android 系统边缘的顶部下拉通知栏与底部上滑返回/多任务手势。
- **2% ~ 30% 屏蔽区可视化调节**：独立开关控制顶部与底部拦截，手势页支持等比护盾预览与像素换算。
- **多路径安全退出**：支持离开目标应用自动退出、锁屏解锁自动退出、控制中心快捷磁贴、常驻通知栏按钮与 App 内总控按钮，锁屏界面无条件放行，手动退出自带短时防秒重开保护。
- **实用系统辅助**：支持手势锁定期间隐藏状态栏、Root 免重启重载模块，以及「停用子进程限制」快捷开关。
- **原生液态玻璃四页 UI**：首页 / 手势 / 日志 / 设置独立深浅色视觉，支持高刷流畅动画、减动效模式与无障碍访问。
- **轻量与隐私优先**：单安装包仅约 **323 KB**，**零网络权限（无 `INTERNET`）**，无广告、无遥测上传；内置本地运行日志与一键脱敏诊断导出。

---

## 下载与正版校验

请仅从本仓库的 **[Releases](https://github.com/Hugo-nineteen/GestureLock/releases)** 页面下载官方签发的 APK，并核对：

| 校验项 | 官方正版值（`v1.0.0`） |
|---|---|
| 应用包名 | `com.gesturelock.app` |
| 发布文件名 | `GestureLock-v1.0.0-release.apk` |
| APK SHA-256 | `91EAB804EB2410C4C6162033B458205705C4CE446E92EB4EE1582A23B71DFC86` |
| 官方签名主体 | `CN=GestureLock, OU=Release, O=GestureLock`（RSA-4096） |
| 证书 SHA-256 指纹 | `de9e22dd5de5fe5003bb28ee9f93d14535f1794bc4720b02a60dc793feb67e96` |

> 如发现文件哈希或签名证书指纹不匹配，请勿安装。

---

## 支持宿主与后续分支计划

- **当前已内置自动联动**：**iDroid** 与 **FruitFrame**（包名 `dev.idroid.panel` / `dev.idroid.ultra`，已在 LSPosed 推荐作用域中内置）。
- **其他 iDroid 分支适配**：后续将根据用户需求持续补充其余分支的自动联动支持，欢迎通过 **[新分支适配申请](https://github.com/Hugo-nineteen/GestureLock/issues/new?template=branch-adapt-request.md)** 提交分支名称与包名。
- **手动控制兜底**：在任何全屏场景下，也随时可通过控制中心快捷磁贴或 App 首页总控按钮手动一键开启/退出。

---

## 使用前配置（LSPosed）

1. 设备需为 **Android 11（API 30）及以上**，并已启用 **LSPosed** 框架。
2. 安装 `GestureLock-v1.0.0-release.apk` 后，在 LSPosed 管理器中启用 **手势锁** 模块。
3. 在模块作用域中勾选：
   - **系统界面**（`com.android.systemui`）
   - **当前系统桌面**（内置推荐列表已覆盖主流厂商桌面）
   - **iDroid / FruitFrame**（`dev.idroid.panel` / `dev.idroid.ultra`，用于自动联动启停）
4. 重启设备，或在 App 首页点击「立即重载」（需 Root）使模块生效。

---

## 兼容性矩阵

我们仅将经过真实物理设备完整测试的系统标注为「已实测通过」：

| 厂商 ROM / 系统 | 状态 | 备注 |
|---|---|---|
| **ColorOS 17（一加 / OPPO）** | **已实测通过** | OnePlus 13T（`PKX110_17.0.2.300` · Android 17）全链路验证通过 |
| **小米 HyperOS / MIUI** | 待真机验证 | 欢迎提交脱敏诊断反馈 |
| **vivo OriginOS** | 待真机验证 | 欢迎提交脱敏诊断反馈 |
| **三星 One UI** | 待真机验证 | 欢迎提交脱敏诊断反馈 |
| **荣耀 MagicOS** | 待真机验证 | 欢迎提交脱敏诊断反馈 |
| **Google Pixel / 类原生 AOSP** | 待真机验证 | 欢迎提交脱敏诊断反馈 |

---

## 问题反馈与分支适配提交

- **多 ROM 适配 / Bug 反馈**：在手势锁 App **首页** 或 **日志页** 点击 **「导出」** 生成脱敏报告（保存于 `Download/GestureLock诊断/`），使用 **[问题与多 ROM 反馈模板](https://github.com/Hugo-nineteen/GestureLock/issues/new?template=rom-bug-report.md)** 提交；
- **其余 iDroid 分支适配申请**：使用 **[新分支适配申请模板](https://github.com/Hugo-nineteen/GestureLock/issues/new?template=branch-adapt-request.md)** 提交分支名称与包名，按需求持续排期支持。

---

## 声明与许可

- 本软件以**免费闭源**形式面向个人用户提供，严禁未经授权的反编译、二次打包、篡改签名或商业倒卖。
- 开发者：**Hugo**
