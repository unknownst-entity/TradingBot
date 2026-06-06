# Hyperliquid AI Quant Trader (Crimson Gothic Workspace)

An automated, multi-threaded technical quantitative trading framework engineered for Hyperliquid Perpetual contracts. The system features automated asset feature engineering (SMA, EMA, RSI, Volatility), dynamic position-sizing rails, a trailing stop-loss/take-profit protection matrix, and a customized crimson gothic management console.

---

## 🛠️ Installation and Workspace Deployment

The system uses an assembly script (`deploy_system.py`) that cleanly bypasses traditional Windows App Store Python configuration bugs by creating a custom virtual environment wrapper directly.

### Prerequisites
* **Operating System:** Windows 10 or 11
* **Python Launcher:** Python 3.11, 3.12, or 3.13 (Installed via Windows Store or standard installer)

### Step-by-Step Deployment
1. **Clean Workspace:** Delete any previously failed or corrupted installation scripts from your folders.
2. **Setup Script:** Create a clean text file on your Desktop, name it `deploy_system.py`, and paste the master installer code inside. Ensure you delete the hidden `.txt` extension from the filename.
3. **Compile Ecosystem:** Open your Command Prompt (`cmd`), navigate to your Desktop, and run the deployment compiler:
```bash
   cd %USERPROFILE%\Desktop
   python deploy_system.py
