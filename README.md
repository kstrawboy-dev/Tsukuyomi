<div align="center">

<img src="https://github.com/kstrawboy-dev/Tsukuyomi/raw/master/server/assets/webpublic/logo.png" height="72" alt="Tsukuyomi Logo"><br>

# TSUKUYOMI

![Theme](https://img.shields.io/badge/UI-Dark%20Tsukuyomi%20%230b0d12-991b1b?style=for-the-badge&labelColor=0b0d12)
![Platform](https://img.shields.io/badge/Termux-aarch64-dc2626?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=12161f)
![Runtime](https://img.shields.io/badge/Node.js-Express%20%2B%20Socket.IO-e11d48?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=12161f)

**Remote Android Administration & Control Suite built for Termux (`aarch64`) & Node.js.**

</div>

---

## Termux Setup & Installation

1. **Install Dependencies**
     ```
    pkg update -y && pkg upgrade -y
    pkg install -y git nodejs-lts openjdk-17
    ```

2. **Clone Repository**
    ```
    cd ~
    git clone https://github.com/kstrawboy-dev/Tsukuyomi.git
    cd ~/Tsukuyomi/server
    ```

3. **Install Node Modules & Prepare Output Directory**
    ```
    npm install
    mkdir -p ~/tsukuyomi
    ```

4. **Start Control Server**
    ```
    node index.js
    ```

5. **Open Control Panel**
    Navigate to `http://127.0.0.1:22533` in your browser.

---

## Disclaimer & Credits

- Built strictly for **educational research and authorized testing*on devices you own or have explicit permission to manage.
- Based on the open-source architecture by Lokesh Pandey (`Hax4Us`).

---

## Contact Me

<!-- Telegram Redirect Link: -->
<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-One__Step__Ahead__Of__YOU-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&labelColor=0b0d12)](https://t.me/One_Step_Ahead_Of_YOU)

</div>
