# Scan Input Desktop Release Packages

**Scan Input (卓码大师)** turns an Android phone into a barcode and QR code
scanner. The phone recognizes codes locally, then routes each result to the
active desktop cursor through Bluetooth HID or through Scan Input Desktop over a
local Wi-Fi network.

**Language:** English (default) · [简体中文](README.zh-CN.md)

## Current release contents

This repository currently contains desktop packages only:

| Platform | Package | Requirements |
| --- | --- | --- |
| macOS Apple silicon | [`ScanInput-arm64.dmg`](ScanInput-arm64.dmg) | macOS 13 or later; M-series Mac |
| macOS Intel | [`ScanInput-x86_64.dmg`](ScanInput-x86_64.dmg) | macOS 13 or later; Intel Mac |
| Windows | [`ScanInput-windows-x64.zip`](ScanInput-windows-x64.zip) | 64-bit Windows |
| Linux | [`ScanInput-linux-x86_64.tar.gz`](ScanInput-linux-x86_64.tar.gz) | 64-bit Linux; see the bundled `RUN_GUIDE.txt` |

The Android APK has been removed from this repository and is not available
as a direct download here. The Android app is coming to Google Play. After it
is listed, use the latest Google Play entry on the [official
website](https://codescanner.xinyanruanjian.com/). Do not download Android
installers from unofficial sources.

The macOS packages are Desktop 1.0.1. The Windows and Linux deployment
manifests identify Desktop 1.0.2. For every package, the bundled
`DEPLOYMENT_MANIFEST.txt` is the authority for the exact version, architecture,
toolchain, and payload.

## System design and connection methods

The Android app performs camera or gallery recognition, stores the scan result
locally, and sends it through the selected output route:

| Method | Data path | Best for |
| --- | --- | --- |
| Bluetooth HID | Android → Bluetooth keyboard connection → active cursor | No desktop app; digits, letters, and standard keyboard characters |
| Local Wi-Fi | Android → TCP service on Scan Input Desktop → active cursor | Full scan text, including Chinese or other characters HID cannot map |

Only the selected connection needs to be configured. Wi-Fi uses TCP port
`9876` by default, and the desktop app displays a connection QR code containing
the current IP address and port.

## Installing the desktop app

### macOS

1. Download the package matching your Mac's processor.
2. Open the DMG and drag `Scan Input Desktop.app` to `Applications`.
3. Launch the app from the Applications folder.
4. If macOS blocks the first launch, Control-click the app in Finder and
   choose **Open**, or use **System Settings → Privacy & Security → Open
   Anyway**. The current package is temporarily signed and has not completed
   Apple notarization.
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
   chmod +x DroidCodeScannerPC-x86_64.AppImage
   ./DroidCodeScannerPC-x86_64.AppImage
   ```

If FUSE is unavailable, follow the extraction-and-run instructions in
`RUN_GUIDE.txt`.

The desktop app provides the local TCP connection service, a QR code and IP
display, active-cursor keyboard input, and a separate local scan-history page.

## Choose a connection method

### Bluetooth HID

Bluetooth HID makes the Android phone act like a Bluetooth keyboard. The
desktop app is not required. Android 9 or later is required for HID; Android
6.0–8.0 can still use Wi-Fi mode.

1. After the Android app is listed, install it from Google Play and allow the
   requested Nearby devices permissions.
2. Open the connection menu and choose **Bluetooth HID**.
3. If the computer is not listed, choose **Can't find my device or having
   connection problems?**, then **Start Bluetooth discovery/pairing**.
4. Start pairing from the computer's Bluetooth settings and confirm the
   pairing on both devices.
5. Return to Zhuoma and select the paired computer to enable the HID keyboard
   channel.
6. Place the cursor in the target input field and scan.

HID sends standard keyboard characters. For Chinese text or other characters
that cannot be mapped to the current keyboard layout, use Wi-Fi mode instead.

#### Windows HID repair

If Windows says the phone is connected but Zhuoma still shows it as
disconnected, do not repeatedly click the ordinary Bluetooth connection. Open
the Bluetooth HID help and choose **Fix connection problem**. Follow the HID
binding result: remove stale pairing on both devices when an old host is
bound; when no host is bound, the app publishes the HID service and waits for
Windows to pair again. Complete the new pairing during the approximately
five-minute waiting window.

### Local Wi-Fi

Wi-Fi mode requires Scan Input Desktop on the computer and supports Android 6.0
or later.

1. Start Scan Input Desktop and open its connection service.
2. Connect the phone and computer to the same local network.
3. Scan the connection QR code shown by the desktop app with Zhuoma on
   Android.
4. Check the displayed IP address and port, then confirm the connection.
5. Place the cursor in the target input field and scan.

The default TCP port is `9876`. If the QR code cannot be scanned, choose
Wi-Fi connection in the Android app and enter the desktop app's displayed IP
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

Camera frames are processed on the Android device and are not saved or
uploaded by Zhuoma. Scan records and connection settings remain local unless
you explicitly send, copy, export, open, or back them up through the operating
system. Scan data sent through Bluetooth or the local network does not pass
through a Zhuoma server.

- [Official website](https://codescanner.xinyanruanjian.com/)
- [Guides](https://codescanner.xinyanruanjian.com/guides/)
- [Bluetooth HID guide](https://codescanner.xinyanruanjian.com/guides/bluetooth-hid.html)
- [Wi-Fi connection guide](https://codescanner.xinyanruanjian.com/guides/wifi-connect.html)
- [Scanning and export guide](https://codescanner.xinyanruanjian.com/guides/scan-and-export.html)
- [Support](https://codescanner.xinyanruanjian.com/support.html)
- [Privacy policy](https://codescanner.xinyanruanjian.com/privacy.html)

The desktop application bundles open-source notices, third-party licenses,
the Qt source offer, SBOM, and rebuilding instructions in the `legal`
directory.
