# 📡 NetMon-Pro

A **real-time network monitoring and connection logging tool** designed for security enthusiasts and developers.  
NetMon-Pro provides deep insights into network activity, logs new connections with timestamps, and delivers a clean, automated workflow for network diagnostics.

---

## 🚀 Features
- 🔍 **Real-Time Monitoring:** Tracks active network connections using `netstat` with continuous updates.
- 🛡 **Security-Oriented Logging:** Logs IP addresses, ports, and connection details in an easily auditable format.
- 🌐 **Time-Zone Aware:** Automatically adjusts timestamps to your local timezone.
- 📊 **Connection History:** Saves detailed logs (`access.log`) for post-analysis.
- 💻 **Cross-Platform Ready:** Tested on Linux & Windows (Git Bash/Powershell with Python 3).

---

## 🛠 Tech Stack
- **Language:** Python 3.x  
- **OS Compatibility:** Linux, macOS, Windows (via Git Bash or WSL)  
- **Dependencies:**  
  ```bash
  pip install -r requirements.txt
System Tool: netstat (ensure it’s installed: sudo apt install net-tools)
``
## 📂 Installation & Usage
  ```bash
# Clone the repo
git clone https://github.com/Shristirajpoot/NetMon-Pro.git
cd NetMon-Pro

# Install dependencies
pip install -r requirements.txt

# Run the tool
python NetWatch.py -timezone "Asia/Kolkata"

  ```
Replace "Asia/Kolkata" with your desired timezone.
### 📸 Screenshots

![Screenshot 1](screenshots/screenshot_1.png)
![Screenshot 2](screenshots/screenshot_2.png)
![Screenshot 2](screenshots/screenshot_3.png)

## Disclaimer

This tool is intended for educational and research purposes only. Use it at your own risk. The author is not responsible for any damage caused by the use or misuse of this tool.

## License

This tool is released under the GNU General Public License v3.0. Everyone is permitted to copy and distribute verbatim copies of this license document, but changing it is not allowed.

## Author

This tool was developed by [Shristirajpoot](https://github.com/Shristirajpoot). Feel free to fork, modify, and distribute it. If you have any questions or suggestions, 
