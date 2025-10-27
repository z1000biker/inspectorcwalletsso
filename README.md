# 🧰 cwalletssoReader

**Inspector for Oracle Wallet files (`cwallet.sso`, `ewallet.p12`) — safe, forensic, and educational.**  
Tool name: `inspectorcwalletsso.py`

This utility lets you **inspect, verify, and extract metadata** from your own Oracle wallet files.  
It uses Oracle’s official tools (`orapki`, `mkstore`) where available, and Python’s `cryptography` module for secure certificate inspection.
It has nothing to do with hacking. Use it with a proper state of mind.

---

## 🚀 Features

- ✅ Reads and analyzes Oracle **auto-login wallet** (`cwallet.sso`)  
- ✅ Detects and inspects password-protected **PKCS#12** wallets (`ewallet.p12`)  
- ✅ Prints **hex headers, ASCII strings, and file metadata**  
- ✅ Calls **Oracle PKI tools** (`orapki`, `mkstore`) to list and export contents  
- ✅ Can **export public certificates** safely (PEM format)  
- ✅ Optional PKCS#12 parsing using Python’s `cryptography` library  
- ✅ 100% **non-destructive** — does **not** modify or decrypt wallet contents  

---

## 🧬 Requirements

### 🐍 Python
- Python **3.8+**
- Standard library modules (already included):  
  `argparse`, `pathlib`, `subprocess`, `sys`, `re`, `shutil`

Optional dependency for `.p12` parsing:
```bash
pip install cryptography
```

---

## 🛠️ Installing Oracle Tools (Windows)

You need Oracle’s **orapki** and **mkstore** utilities for full wallet inspection. These are included in the **Oracle Instant Client**.

### Steps:
1. Visit the official [Oracle Instant Client Downloads](https://www.oracle.com/database/technologies/instant-client/downloads.html)
2. Download these ZIPs (same version, 64-bit):
   - `instantclient-basic-windows.x64-21.zip`
   - `instantclient-tools-windows.x64-21.zip`
3. Extract both into the same folder, e.g.:
   ```
   C:\oracle\instantclient_21_12
   ```
4. Add that folder to your **PATH** environment variable.
   - In PowerShell (temporary):
     ```powershell
     $env:Path += ";C:\oracle\instantclient_21_12"
     ```
   - Or permanently via System Environment Variables.
5. Verify:
   ```powershell
   orapki version
   mkstore -help
   ```

You should now be able to use the wallet inspector.

---

## 🔧 Usage

### Basic inspection
```bash
python inspectorcwalletsso.py --wallet C:\path\to\wallet_folder
```

### Show strings and hexdump
```bash
python inspectorcwalletsso.py --wallet C:\path\to\wallet_folder --show-strings
```

### Export public certificates
```bash
python inspectorcwalletsso.py --wallet C:\path\to\wallet_folder --export-pems
```

### If you know the wallet password
```bash
python inspectorcwalletsso.py --wallet C:\path\to\wallet_folder --pwd MySecret123 --export-dir C:\wallet_output
```

The tool will:
- Check for `cwallet.sso` and `ewallet.p12`
- Print header and metadata info
- Run Oracle's tools if available
- Optionally export public certificates and PKCS#12 contents (if you provide the password)

---

## 🔒 Security Notes
- The tool never attempts to **brute-force** or **decrypt** a wallet.
- It uses **official Oracle utilities** when present.
- Only use it on **wallets you own** or are **authorized** to inspect.
- Treat any exported files (PEM, P12) as sensitive credentials.

---

## 🛠️ Troubleshooting
| Issue | Likely Cause | Fix |
|--------|---------------|-----|
| `NotADirectoryError` | You passed a file instead of a folder | Use the parent folder path as `--wallet` |
| `Command not found: orapki` | Oracle tools not in PATH | Add Instant Client path to your environment variables |
| `cryptography` import error | Missing dependency | Run `pip install cryptography` |

---

## 📂 Project Structure
```
cwalletssoreader/
├── inspectorcwalletsso.py   # main program
├── README.md                # documentation
└── wallet_export/            # (created automatically for output)
```

---

## 🔗 Links
- Oracle Instant Client: [https://www.oracle.com/database/technologies/instant-client.html](https://www.oracle.com/database/technologies/instant-client.html)
- Python cryptography: [https://cryptography.io/en/latest/](https://cryptography.io/en/latest/)

---

## 💪 Contributing
Pull requests and improvements welcome!  
If you find bugs or want to add Oracle Linux/macOS setup instructions, submit an issue or PR.

---

## 🔒 License
MIT License — Free for personal, research, and educational use.

---

**Author:** [z1000biker](https://github.com/z1000biker)  
**Repository:** [github.com/z1000biker/cwalletssoreader](https://github.com/z1000biker/cwalletssoreader)
