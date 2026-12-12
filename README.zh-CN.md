# 手机扫码枪桌面端发布包

手机扫码枪（Scan Input）可在 Android、iOS 和鸿蒙手机上识别条码与二维码，并通过
局域网发送到桌面端。Android 和支持蓝牙 HID 的鸿蒙设备也可以像蓝牙键盘一样，
直接将结果输入电脑当前光标。

**语言：** [English（默认）](README.md) · 简体中文

## 当前发布内容

桌面端 1.0.3（构建号 103）

| 平台 | 版本 | 发布包 | 系统要求 |
| --- | --- | --- | --- |
| macOS Apple 芯片 | 1.0.3 | [DMG](ScanInput-arm64.dmg) · [SHA-256](ScanInput-arm64.dmg.sha256) | 使用 Apple 芯片的 Mac，macOS 13 或更高版本 |
| macOS Intel 芯片 | 1.0.3 | [DMG](ScanInput-x86_64.dmg) · [SHA-256](ScanInput-x86_64.dmg.sha256) | 使用 Intel 芯片的 Mac，macOS 13 或更高版本 |
| Windows x64 | 1.0.3 | [ZIP](ScanInput-windows-x64.zip) · [SHA-256](ScanInput-windows-x64.zip.sha256) | 64 位 Windows |
| Linux x86_64 | 1.0.3 | [tar.gz](ScanInput-linux-x86_64.tar.gz) · [SHA-256](ScanInput-linux-x86_64.tar.gz.sha256) | 需要图形桌面环境，在 Ubuntu 22.04 LTS 上构建 |

**两份 macOS 安装包的 Qt 6.11.1 对应源代码（LGPLv3）**

[Qt Base](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtbase-everywhere-src-6.11.1.tar.xz) · [Qt SVG](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtsvg-everywhere-src-6.11.1.tar.xz) · [构建说明](https://codescanner.xinyanruanjian.com/downloads/qt/6.11.1/BUILDING_QT.txt) · [SHA-256](https://codescanner.xinyanruanjian.com/downloads/qt/6.11.1/SHA256SUMS.txt)

手机端请通过各平台商店下载。
[Google Play](https://play.google.com/store/apps/details?id=com.xinyanruanjian.droidcodescanner) · [App Store](https://apps.apple.com/app/id6819703196) · [华为应用市场](https://appgallery.huawei.com/app/detail?id=com.xinyanruanjian.codescanner)

桌面端 1.0.3 支持选择连接二维码使用的网卡 IP。系统托盘可用时，关闭窗口后
连接服务会继续运行。搭配已更新的手机端通过 Wi-Fi 扫码时，仍可按配置输出
回车或 Tab，桌面扫码历史仅保存原始扫码内容。

macOS 的 Qt 组件清单位于应用包内的
`Contents/Resources/legal/THIRD_PARTY_COMPONENTS.txt`。Windows 包使用 Qt 5.15.2
和 MinGW 8.1，Linux AppImage 使用 Ubuntu Qt 5.15.3。两个归档的构建信息见包内
`DEPLOYMENT_MANIFEST.txt`，Qt 源码和许可证信息见 `legal` 目录。

## 系统设计与连接方式

手机端可通过相机或相册识别条码和二维码，在本地保存结果，再通过选中的方式发送。

| 方式 | 数据路径 | 适用场景 |
| --- | --- | --- |
| 蓝牙 HID | Android 或支持 HID 的鸿蒙设备 → 蓝牙键盘 → 电脑当前光标 | 无需安装桌面端即可输入数字、字母和标准键盘字符 |
| 局域网 Wi-Fi | Android、iOS 或鸿蒙 → 手机扫码枪桌面端 TCP 服务 → 电脑当前光标 | 传输中文或 HID 无法映射的完整文本 |

只需配置当前使用的连接方式。Wi-Fi 默认使用 TCP 端口 `9876`，桌面端会
显示包含当前 IP 地址和端口的连接二维码。

## 安装桌面端

### macOS

1. 根据 Mac 芯片下载对应的 DMG。
2. 打开 DMG，将 `Scan Input Desktop.app`（中文系统显示为“手机扫码枪PC端”）拖到
   `Applications`（应用程序）。
3. 从“应用程序”文件夹启动应用。
4. DMG 内的应用使用临时签名。如果 macOS 阻止首次打开，请参阅
   [Apple 关于安全打开受信任应用的说明](https://support.apple.com/zh-cn/102445)。
5. 在 **系统设置 → 隐私与安全性 → 辅助功能** 中允许手机扫码枪PC端。该权限
   用于将扫码结果输入当前光标位置。

### Windows

1. 解压 `ScanInput-windows-x64.zip`，并保持解压后的目录结构不变。
2. 运行 `DroidCodeScannerPC.exe`。
3. 如果 Windows 防火墙询问是否允许访问，请允许局域网连接。

如果应用无法启动，请运行压缩包内的 `diagnose_release.bat`，并在寻求支持
时一并提供生成的日志。`DEPLOYMENT_MANIFEST.txt` 也在包内。

### Linux

1. 解压 `ScanInput-linux-x86_64.tar.gz`。
2. 进入解压后的 `ScanInput-linux-x86_64` 目录（具体目录名以包内
   实际内容为准）。
3. 按照包内 `RUN_GUIDE.txt` 安装运行所需的依赖。
4. 运行 AppImage。

   ```bash
   chmod +x ScanInputDesktop-x86_64.AppImage
   ./ScanInputDesktop-x86_64.AppImage
   ```

如果系统没有 FUSE，请按照 `RUN_GUIDE.txt` 中的解包运行说明操作。

桌面端负责提供局域网 TCP 连接服务、连接二维码和 IP 显示，将收到的扫码
内容输入当前光标，并维护独立的本地扫码记录。

## 选择连接方式

### 蓝牙 HID

蓝牙 HID 让手机充当蓝牙键盘。Android 需要 Android 9 或更高版本。鸿蒙设备可
在手机端确认是否显示「蓝牙 HID」入口。下列步骤适用于 Android。

1. 从 Google Play 安装手机扫码枪，并按提示允许“附近的设备”权限。
2. 打开连接菜单，选择 **蓝牙 HID**。
3. 如果列表中没有电脑，选择 **没有我的设备或连接异常？**，再选择
   **开启蓝牙发现/配对**。
4. 在电脑的系统蓝牙设置中发起配对，并在电脑和手机两端确认。
5. 返回手机扫码枪，在已配对设备中选择电脑，以启用 HID 键盘通道。
6. 将电脑光标放到目标输入框，然后使用手机扫码。

HID 只能发送标准键盘能够映射的字符。如果扫码内容包含中文或其他无法通过
当前键盘布局输入的字符，请改用 Wi-Fi 模式。

#### Windows HID 连接异常修复

如果 Windows 显示手机已连接，但手机扫码枪仍显示未连接，不要在普通蓝牙连接
上反复点击。进入蓝牙 HID 帮助并选择 **连接状态异常修复**，根据 HID 绑定
检查结果处理：如果绑定到了旧设备，先清除手机和电脑两端的旧配对；如果没有
绑定设备，App 会发布 HID 服务并等待 Windows 重新配对。请在约 5 分钟的等待
时间内完成新的系统配对。

### 局域网 Wi-Fi

Wi-Fi 模式需要在电脑上运行手机扫码枪桌面端。

1. 启动手机扫码枪桌面端并打开连接服务。
2. 确认手机和电脑连接到同一个局域网。
3. 用手机扫码枪扫描桌面端的连接二维码。电脑有多个 IP 时，先选一个手机可访问的地址。
4. 核对手机显示的 IP 地址和端口，然后确认连接。
5. 将电脑光标放到目标输入框，然后使用手机扫码。

默认 TCP 端口为 `9876`。如果无法扫描二维码，在手机端选择 Wi-Fi
连接，手动填写桌面端显示的 IP 地址和端口。访客 Wi-Fi、VPN、防火墙或启用
客户端隔离的网络可能会阻止设备互相连接。

## 扫码、历史与导出

- Android App 支持实时相机扫码和相册图片识别条码、二维码。
- 同一相机画面识别到多个码时，应用会冻结画面，让用户选择要处理的码。
- 扫码历史保存在 Android 手机本地，可搜索、复制、删除、清空，或导出为
  CSV、Excel 文件。连接二维码只用于建立连接，不会写入扫码历史。
- 手机扫码枪桌面端保存收到的扫码记录，支持分页、多选、删除、清空，以及
  CSV、Excel 导出；手机端和桌面端是相互独立的本地记录。
- 扫码输出支持无后缀、回车或 Tab。Android 设置还可以控制震动、声音、自动
  恢复上次连接，以及扫描到有效 HTTP(S) 地址时自动打开网页。

## 隐私与官方文档

相机画面在手机端处理。扫码记录
和连接设置保存在本机，除非你通过系统主动发送、复制、导出、打开或备份。通过
蓝牙或局域网发送的扫码数据不会经过手机扫码枪服务器。

- [官网](https://codescanner.xinyanruanjian.com/)
- [官方教程](https://codescanner.xinyanruanjian.com/guides/)
- [蓝牙 HID 教程](https://codescanner.xinyanruanjian.com/guides/bluetooth-hid.html)
- [Wi-Fi 连接教程](https://codescanner.xinyanruanjian.com/guides/wifi-connect.html)
- [扫码与导出教程](https://codescanner.xinyanruanjian.com/guides/scan-and-export.html)
- [技术支持](https://codescanner.xinyanruanjian.com/support.html)
- [隐私政策](https://codescanner.xinyanruanjian.com/privacy.html)

macOS 应用在 `legal` 目录中附带开源声明、第三方许可证、Qt 对应源代码下载链接、
软件物料清单（SBOM）和库替换说明。
