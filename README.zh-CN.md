# 卓码大师发布包

卓码大师（Zhuoma）把 Android 手机变成条码和二维码扫码枪。手机端负责在
本地识别扫码内容，再通过蓝牙 HID 或局域网 Wi-Fi 将结果发送到电脑当前光标。

**语言：** [English（默认）](README.md) · 简体中文

## 当前发布内容

本仓库当前只包含桌面端发布包：

| 平台 | 发布包 | 系统要求 |
| --- | --- | --- |
| macOS Apple 芯片 | [`ScanInput-arm64.dmg`](ScanInput-arm64.dmg) | macOS 13 或更高版本；M 系列 Mac |
| macOS Intel 芯片 | [`ScanInput-x86_64.dmg`](ScanInput-x86_64.dmg) | macOS 13 或更高版本；Intel Mac |
| Windows | [`ScanInput-windows-x64.zip`](ScanInput-windows-x64.zip) | 64 位 Windows |
| Linux | [`ScanInput-linux-x86_64.tar.gz`](ScanInput-linux-x86_64.tar.gz) | 64 位 Linux；请阅读包内 `RUN_GUIDE.txt` |

Android APK 已从本仓库删除，此处不再提供直接下载。Android App 正在上架
Google Play；上架后请通过[官网](https://codescanner.xinyanruanjian.com/)
的最新入口进入 Google Play。请不要从非官方来源下载 Android 安装包。

当前 macOS 发布包对应桌面端 1.0.1，Windows 和 Linux 包内清单标注桌面端
1.0.2。每个发布包的准确版本、架构、构建工具链和文件清单，以包内的
`DEPLOYMENT_MANIFEST.txt` 为准。

## 系统设计与连接方式

Android App 可以使用相机或相册识别条码、二维码，在手机本地保存扫码结果，
再通过选中的输出路径发送：

| 方式 | 数据路径 | 适用场景 |
| --- | --- | --- |
| 蓝牙 HID | Android → 蓝牙键盘连接 → 电脑当前光标 | 不安装电脑端；数字、字母和标准键盘字符 |
| 局域网 Wi-Fi | Android → 卓码大师桌面端 TCP 服务 → 电脑当前光标 | 需要传输中文或 HID 无法映射的完整文本 |

只需配置当前使用的连接方式。Wi-Fi 默认使用 TCP 端口 `9876`，桌面端会
显示包含当前 IP 地址和端口的连接二维码。

## 安装桌面端

### macOS

1. 根据 Mac 芯片下载对应的 DMG。
2. 打开 DMG，将 `Scan Input Desktop.app`（中文系统显示为“卓码大师PC端”）拖到
   `Applications`（应用程序）。
3. 从“应用程序”文件夹启动应用。
4. 如果 macOS 阻止首次打开，请在 Finder 中按住 Control 点击应用并选择
   **打开**，或进入 **系统设置 → 隐私与安全性 → 仍要打开**。当前发布包
   使用临时签名，尚未完成 Apple 公证。
5. 在 **系统设置 → 隐私与安全性 → 辅助功能** 中允许卓码大师PC端。该权限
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
4. 执行：

   ```bash
   chmod +x DroidCodeScannerPC-x86_64.AppImage
   ./DroidCodeScannerPC-x86_64.AppImage
   ```

如果系统没有 FUSE，请按照 `RUN_GUIDE.txt` 中的解包运行说明操作。

桌面端负责提供局域网 TCP 连接服务、连接二维码和 IP 显示，将收到的扫码
内容输入当前光标，并维护独立的本地扫码记录。

## 选择连接方式

### 蓝牙 HID

蓝牙 HID 会让 Android 手机表现为蓝牙键盘，不需要安装卓码大师桌面端。HID
要求 Android 9 或更高版本；Android 6.0～8.0 仍可使用 Wi-Fi 模式。

1. Android App 上架后，从 Google Play 安装，并按提示允许“附近的设备”权限。
2. 打开连接菜单，选择 **蓝牙 HID**。
3. 如果列表中没有电脑，选择 **没有我的设备或连接异常？**，再选择
   **开启蓝牙发现/配对**。
4. 在电脑的系统蓝牙设置中发起配对，并在电脑和手机两端确认。
5. 返回卓码大师，在已配对设备中选择电脑，以启用 HID 键盘通道。
6. 将电脑光标放到目标输入框，然后使用手机扫码。

HID 只能发送标准键盘能够映射的字符。如果扫码内容包含中文或其他无法通过
当前键盘布局输入的字符，请改用 Wi-Fi 模式。

#### Windows HID 连接异常修复

如果 Windows 显示手机已连接，但卓码大师仍显示未连接，不要在普通蓝牙连接
上反复点击。进入蓝牙 HID 帮助并选择 **连接状态异常修复**，根据 HID 绑定
检查结果处理：如果绑定到了旧设备，先清除手机和电脑两端的旧配对；如果没有
绑定设备，App 会发布 HID 服务并等待 Windows 重新配对。请在约 5 分钟的等待
时间内完成新的系统配对。

### 局域网 Wi-Fi

Wi-Fi 模式需要在电脑上运行卓码大师桌面端，支持 Android 6.0 或更高版本。

1. 启动卓码大师桌面端并打开连接服务。
2. 确认手机和电脑连接到同一个局域网。
3. 使用 Android 端卓码大师扫描桌面端显示的连接二维码。
4. 核对手机显示的 IP 地址和端口，然后确认连接。
5. 将电脑光标放到目标输入框，然后使用手机扫码。

默认 TCP 端口为 `9876`。如果无法扫描二维码，在 Android App 中选择 Wi-Fi
连接，手动填写桌面端显示的 IP 地址和端口。访客 Wi-Fi、VPN、防火墙或启用
客户端隔离的网络可能会阻止设备互相连接。

## 扫码、历史与导出

- Android App 支持实时相机扫码和相册图片识别条码、二维码。
- 同一相机画面识别到多个码时，应用会冻结画面，让用户选择要处理的码。
- 扫码历史保存在 Android 手机本地，可搜索、复制、删除、清空，或导出为
  CSV、Excel 文件。连接二维码只用于建立连接，不会写入扫码历史。
- 卓码大师桌面端保存收到的扫码记录，支持分页、多选、删除、清空，以及
  CSV、Excel 导出；手机端和桌面端是相互独立的本地记录。
- 扫码输出支持无后缀、回车或 Tab。Android 设置还可以控制震动、声音、自动
  恢复上次连接，以及扫描到有效 HTTP(S) 地址时自动打开网页。

## 隐私与官方文档

相机画面在 Android 设备端处理，卓码大师不会保存或上传原始画面。扫码记录
和连接设置保存在本机，除非你通过系统主动发送、复制、导出、打开或备份。通过
蓝牙或局域网发送的扫码数据不会经过卓码大师服务器。

- [官网](https://codescanner.xinyanruanjian.com/)
- [官方教程](https://codescanner.xinyanruanjian.com/guides/)
- [蓝牙 HID 教程](https://codescanner.xinyanruanjian.com/guides/bluetooth-hid.html)
- [Wi-Fi 连接教程](https://codescanner.xinyanruanjian.com/guides/wifi-connect.html)
- [扫码与导出教程](https://codescanner.xinyanruanjian.com/guides/scan-and-export.html)
- [技术支持](https://codescanner.xinyanruanjian.com/support.html)
- [隐私政策](https://codescanner.xinyanruanjian.com/privacy.html)

桌面端应用在 `legal` 目录中附带开源声明、第三方许可证、Qt 源代码书面要约、
软件物料清单（SBOM）和重新链接说明。
