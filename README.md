# Scan Input Desktop Release Packages

**Scan Input** turns an Android, iOS, or HarmonyOS phone into a barcode and QR
code scanner. All three mobile apps can send scans over the local network to
Scan Input Desktop. Android and supported HarmonyOS devices can also send scans
directly to the active cursor using Bluetooth HID.

**Language:** English (default) · [简体中文](README.zh-CN.md)

## Current release contents

Desktop 1.0.3 (build 103)

| Platform | Version | Package | Requirements |
| --- | --- | --- | --- |
| macOS Apple silicon | 1.0.3 | [DMG](ScanInput-arm64.dmg) · [SHA-256](ScanInput-arm64.dmg.sha256) | macOS 13 or later with Apple silicon |
| macOS Intel | 1.0.3 | [DMG](ScanInput-x86_64.dmg) · [SHA-256](ScanInput-x86_64.dmg.sha256) | macOS 13 or later with an Intel processor |
| Windows x64 | 1.0.3 | [ZIP](ScanInput-windows-x64.zip) · [SHA-256](ScanInput-windows-x64.zip.sha256) | 64-bit Windows |
| Linux x86_64 | 1.0.3 | [tar.gz](ScanInput-linux-x86_64.tar.gz) · [SHA-256](ScanInput-linux-x86_64.tar.gz.sha256) | x86_64 Linux with a graphical session. Built on Ubuntu 22.04 LTS. |

**Qt 6.11.1 corresponding source for both macOS DMGs (LGPLv3)**

[Qt Base](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtbase-everywhere-src-6.11.1.tar.xz) · [Qt SVG](https://download.qt.io/official_releases/qt/6.11/6.11.1/submodules/qtsvg-everywhere-src-6.11.1.tar.xz) · [Build notes](https://codescanner.xinyanruanjian.com/downloads/qt/6.11.1/BUILDING_QT.txt) · [SHA-256](https://codescanner.xinyanruanjian.com/downloads/qt/6.11.1/SHA256SUMS.txt)

Mobile downloads are available through the platform stores.
[Google Play](https://play.google.com/store/apps/details?id=com.xinyanruanjian.droidcodescanner) · [App Store](https://apps.apple.com/app/id6819703196) · [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=com.xinyanruanjian.codescanner)

Desktop 1.0.3 lets you choose the network interface used in the connection QR
code and keeps the connection running when you close the window while the
tray icon is available. With updated mobile clients, Wi-Fi scans keep the
configured Enter or Tab key for typing while storing the original scan text
in desktop history.

The macOS Qt component list is in
`Contents/Resources/legal/THIRD_PARTY_COMPONENTS.txt` inside the app bundle.
The Windows package uses Qt 5.15.2 with MinGW 8.1. The Linux AppImage uses
Ubuntu Qt 5.15.3. Each archive includes a `DEPLOYMENT_MANIFEST.txt` with build
details and carries its own Qt source and license information under `legal`.

## System design and connection methods

The mobile app recognizes codes from the camera or an image, saves the result
locally, and sends it through the selected output route.

| Method | Data path | Best for |
| --- | --- | --- |
| Bluetooth HID | Android or supported HarmonyOS device → Bluetooth keyboard → active cursor | Digits, letters, and standard keyboard characters without installing the desktop app |
| Local Wi-Fi | Android, iOS, or HarmonyOS → Scan Input Desktop over TCP → active cursor | Full scan text, including Chinese or other characters HID cannot map |

Only the selected connection needs to be configured. Wi-Fi uses TCP port
`9876` by default, and the desktop app displays a connection QR code containing
the current IP address and port.

## Installing the desktop app

### macOS

1. Download the package matching your Mac's processor.
2. Open the DMG and drag `Scan Input Desktop.app` to `Applications`.
3. Launch the app from the Applications folder.
4. The apps in these DMGs use ad hoc signing. If macOS blocks the first launch, see
   [Apple’s instructions for opening apps you trust](https://support.apple.com/en-us/102445).
5. Allow Scan Input Desktop under **System Settings → Privacy & Security →
   Accessibility**. This permission lets the app type scan results at the
   active cursor.

### Windows

1. Extract `ScanInput-windows-x64.zip` to a folder. Keep the extracted folder
   structure intact.
2. Run `DroidCodeScannerPC.exe`.
3. If Windows Firewall asks for access, allow local-network connections.

If the application does not start, run the bundled `diagnose_release.bat` and
include the generated log when requesting support. The deployment manifest is
also included in the package.

### Linux

1. Extract `ScanInput-linux-x86_64.tar.gz`.
2. Open the extracted `ScanInput-linux-x86_64` directory (the exact
   directory name is shown in the archive).
3. Install the runtime dependencies listed in `RUN_GUIDE.txt`.
4. Run:

   ```bash
   chmod +x ScanInputDesktop-x86_64.AppImage
   ./ScanInputDesktop-x86_64.AppImage
   ```

If FUSE is unavailable, follow the extraction-and-run instructions in
`RUN_GUIDE.txt`.

The desktop app provides the local TCP connection service, a QR code and IP
display, active-cursor keyboard input, and a separate local scan-history page.

## Choose a connection method

### Bluetooth HID

Bluetooth HID makes the phone act like a Bluetooth keyboard. Android requires
Android 9 or later for HID. On HarmonyOS, check whether the app offers
**Bluetooth HID** on your device. The steps below are for Android.

1. Install the Android app from Google Play and allow the
   requested Nearby devices permissions.
2. Open the connection menu and choose **Bluetooth HID**.
3. If the computer is not listed, choose **Can't find my device or having
   connection problems?**, then **Start Bluetooth discovery/pairing**.
4. Start pairing from the computer's Bluetooth settings and confirm the
   pairing on both devices.
5. Return to Scan Input and select the paired computer to enable the HID keyboard
   channel.
6. Place the cursor in the target input field and scan.

HID sends standard keyboard characters. For Chinese text or other characters
that cannot be mapped to the current keyboard layout, use Wi-Fi mode instead.

#### Windows HID repair

If Windows says the phone is connected but Scan Input still shows it as
disconnected, do not repeatedly click the ordinary Bluetooth connection. Open
the Bluetooth HID help and choose **Fix connection problem**. Follow the HID
binding result: remove stale pairing on both devices when an old host is
bound; when no host is bound, the app publishes the HID service and waits for
Windows to pair again. Complete the new pairing during the approximately
five-minute waiting window.

### Local Wi-Fi

Wi-Fi mode requires Scan Input Desktop on the computer.

1. Start Scan Input Desktop and open its connection service.
2. Connect the phone and computer to the same local network.
3. Scan the connection QR code shown by the desktop app with Scan Input on
   your phone. If the computer has several IP addresses, select one the phone
   can reach before scanning.
4. Check the displayed IP address and port, then confirm the connection.
5. Place the cursor in the target input field and scan.

The default TCP port is `9876`. If the QR code cannot be scanned, choose
Wi-Fi connection in the mobile app and enter the desktop app's displayed IP
address and port manually. Guest networks, VPNs, firewalls, and networks with
client isolation may prevent devices from connecting.

## Scanning, history, and export

- The Android app recognizes barcodes and QR codes from the live camera or a
  local gallery image.
- When several codes are detected in one camera frame, the preview is frozen
  and the user selects the code to process.
- Scan history is stored locally on Android and can be searched, copied,
  deleted, cleared, or exported as CSV or Excel files. A connection QR code is
  used for pairing and is not added to scan history.
- Scan Input Desktop keeps its own local history of received scans. It supports
  pagination, multi-selection, deletion, clearing, and CSV or Excel export;
  phone and desktop history are separate local records.
- Scan output can use no suffix, Enter, or Tab. Vibration, sound feedback,
  automatic connection restoration, and automatic opening of scanned HTTP(S)
  URLs can be configured in the Android app.

## Privacy and official documentation

Camera frames are processed on the phone. Scan records and connection settings remain local unless
you explicitly send, copy, export, open, or back them up through the operating
system. Scan data sent through Bluetooth or the local network does not pass
through a Scan Input server.

- [Official website](https://codescanner.xinyanruanjian.com/)
- [Guides](https://codescanner.xinyanruanjian.com/guides/)
- [Bluetooth HID guide](https://codescanner.xinyanruanjian.com/guides/bluetooth-hid.html)
- [Wi-Fi connection guide](https://codescanner.xinyanruanjian.com/guides/wifi-connect.html)
- [Scanning and export guide](https://codescanner.xinyanruanjian.com/guides/scan-and-export.html)
- [Support](https://codescanner.xinyanruanjian.com/support.html)
- [Privacy policy](https://codescanner.xinyanruanjian.com/privacy.html)

The macOS app bundles open-source notices, third-party licenses, Qt source
download links, SBOMs, and library replacement instructions in its `legal`
directory.
