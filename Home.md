# Welcome to the AutoByte Wiki!

AutoByte is a powerful PowerShell automation tool. This wiki provides guides, best practices, and detailed usage instructions.

## 📌 Getting Started
- [Installation Guide](https://github.com/deep1ne8/misc/wiki#installation-guide)
- [Usage](https://github.com/deep1ne8/misc/wiki#how-to-use-autobyte)

🚀 **[Return to the GitHub Page](https://deep1ne8.github.io/misc/)**

---

# Installation Guide
## Install Chocolatey
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```


## 🔹 Install AutoByte
```powershell
choco install autobyte -y
```

## 🔹 Uninstall AutoByte
```powershell
choco uninstall autobyte -y
```

---

# How to Use AutoByte

## Run AutoByte directly from PowerShell
```powershell
autobyte
```

![AutoByte](https://github.com/user-attachments/assets/0861df7f-2bcd-49cf-a812-12daf6a09aeb)