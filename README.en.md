# Windows Proxy Management Tool

[简体中文](README.md)

A simple yet powerful batch script for quickly managing Windows system proxy settings. Ideal for users who frequently need to switch between direct and proxied network environments.

![Screenshot of the tool](screenshot.png)

## ✨ Features

*   **Per-Protocol Proxy**: Independently set HTTP / HTTPS / SOCKS proxy addresses and ports to fit different scenarios.
*   **One-Click Disable Proxy**: Instantly turn off the system proxy switch to restore a direct connection.
*   **Flush DNS Cache**: Resolve network issues caused by a stale DNS cache (`ipconfig /flushdns`).
*   **View Current Settings**: Clearly display proxy status, address, PAC script URL, and proxy exceptions.
*   **Reset All**: Clear all proxy-related configuration (address, switch, PAC, exceptions) at once.
*   **Interactive Menu**: A user-friendly command-line interface for intuitive operation.
*   **Administrator Check**: Automatically detects if the script is run with administrator privileges and exits with a prompt if not.
*   **Auto Language Detection**: Automatically switches between Chinese and English based on the system LCID.
*   **Operation Logging**: Each valid action is written to a `%SCRIPT_NAME%.log` file for auditing.

## 🚀 How to Use

1.  Download the `Proxy_Setting.bat` file from this repository.
2.  Right-click on the `Proxy_Setting.bat` file.
3.  Select **"Run as administrator"**.
4.  Follow the on-screen menu prompts (options 1-6).

> ⚠️ You must run it as administrator, otherwise writing to the system proxy registry keys will fail.

### Menu Reference

| Option | Function |
| ------ | -------- |
| 1 | Enable and set system proxy (HTTP / HTTPS / SOCKS) |
| 2 | Disable system proxy |
| 3 | Flush DNS cache |
| 4 | Show current proxy settings |
| 5 | Reset proxy (clear all configuration) |
| 6 | Exit |

### Usage Example

```
Please select an option (1-6): 1

--- Enable and Set System Proxy ---
Enter proxy server details:
  HTTP Proxy (e.g., 127.0.0.1:7890): 127.0.0.1:7890
  HTTPS Proxy (e.g., 127.0.0.1:7890): 127.0.0.1:7890
  SOCKS Proxy (e.g., 127.0.0.1:7891):

Setting proxy...
Enabling proxy switch...
[SUCCESS] System proxy enabled!
```

## ⚠️ Troubleshooting

**Q: The script displays garbled characters (mojibake) or shows an error like `'xxx' is not recognized as an internal or external command...`?**

**A:** This script already switches to UTF-8 via `chcp 65001`, so manual re-encoding is normally unnecessary. If mojibake appears, it usually means the file was saved in a non-UTF-8 encoding.

**Solution:**
1.  Open the `.bat` file with Windows **Notepad**.
2.  Click **"File"** -> **"Save As..."**.
3.  At the bottom of the dialog box, set the **"Encoding"** dropdown to **`UTF-8`** (not ANSI).
4.  Save and overwrite the original file. Rerun the script, and the issue should be resolved.

**Q: It says "Please run this script as administrator!" after launching?**

**A:** Modifying the system proxy requires writing to the registry key `HKCU\...\Internet Settings`, which needs administrator privileges. Right-click the script and choose "Run as administrator".

**Q: The proxy is set but the browser does not pick it up?**

**A:** The script flushes the DNS cache automatically, but some browsers (e.g., Chrome) cache proxy settings. Restart the browser or open `chrome://net-internals/#proxy` and click *Re-apply settings*.

## 📜 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

*   **Script by:** SutChan
