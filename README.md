<div align="center">

```
  _____ _       _                       _____ _          _ _ 
 / ____(_)     | |               ____  / ____| |        | | |
| |     _ _ __ | |__   ___ _ __ / __ \| (___ | |__   ___| | |
| |    | | '_ \| '_ \ / _ \ '__/ / _` |\___ \| '_ \ / _ \ | |
| |____| | |_) | | | |  __/ | | | (_| |____) | | | |  __/ | |
 \_____|_| .__/|_| |_|\___|_|  \ \__,_|_____/|_| |_|\___|_|_|
         | |                    \____/                        
         |_|                                                  
```

### 💀 A sleek, browser-based PHP web shell for authorized penetration testing

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Shell](https://img.shields.io/badge/Web_Shell-FF4180?style=for-the-badge&logo=gnubash&logoColor=white)
![License](https://img.shields.io/badge/For_CTF_%26_Pentest_Only-FF0000?style=for-the-badge&logo=hackthebox&logoColor=white)

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rounit-makheja-1a9422323/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/cipher3ron/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rounit-makheja)

</div>

---

## ⚡ What is Cipher@Shell?

**Cipher@Shell** is a single-file PHP web shell that gives you a fully functional **browser-based terminal** on any compromised or test web server — no SSH, no RDP, just a URL.

Built for **CTF challenges**, **lab environments**, and **authorized red team ops**.

> ⚠️ **Disclaimer:** This tool is intended **strictly** for authorized penetration testing, CTF competitions, and educational purposes on systems you own or have explicit written permission to test. Unauthorized use is illegal.

---

## 🖥️ Preview

![Cipher@Shell Preview](./preview.png)

> *Cipher@Shell running on a Ubuntu test server — full terminal in the browser.*

---

## 🚀 How to Use

### Step 1 — Upload the Shell

Upload `ciphershell.php` to the target web server using any available method:

```
File upload vulnerability → upload ciphershell.php
FTP / SFTP access        → drop it in the web root
CVE / RCE exploit        → write it to /var/www/html/
```

### Step 2 — Access in Browser

Navigate to the file in your browser:

```
http://TARGET_IP/ciphershell.php
http://TARGET_IP:8080/uploads/ciphershell.php
```

### Step 3 — Get Shell 🔥

That's it. You now have a **full interactive terminal** inside your browser.

```bash
cipher@target:~# whoami
www-data

cipher@target:~# uname -a
Linux ubuntu-server 5.15.0 #1 SMP x86_64 GNU/Linux

cipher@target:~# cat /etc/passwd
```

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🖥️ **Browser Terminal** | Full interactive shell — right in your browser |
| 📁 **File Download** | Download any file from the server instantly |
| 📤 **File Upload** | Upload files directly through the shell UI |
| 🔁 **Tab Completion** | Auto-complete commands just like a real terminal |
| 📜 **Command History** | Arrow keys to cycle through previous commands |
| 🔌 **Multi-method Exec** | Tries `exec`, `shell_exec`, `system`, `passthru`, `popen` — uses whichever works |
| 🌑 **Dark UI** | Sleek dark terminal interface with pink accent |

---

## 📁 File Structure

```
cipher-shell/
│
├── ciphershell.php     ← The entire shell (single file)
└── README.md           ← You are here
```

---

## 🛡️ Legal Notice

```
This tool is provided for EDUCATIONAL and AUTHORIZED TESTING purposes only.
The author is NOT responsible for any misuse or damage caused by this tool.
Always get written permission before testing any system you don't own.
Unauthorized use may violate local, state, and federal laws.
```

---

<div align="center">

**Made with 🖤 by Cipher Ron**

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rounit-makheja-1a9422323/)
[![Instagram](https://img.shields.io/badge/Follow_Me-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/cipher3ron/)
[![GitHub](https://img.shields.io/badge/More_Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rounit-makheja)

*If you found this useful, drop a ⭐ on the repo!*

</div>
