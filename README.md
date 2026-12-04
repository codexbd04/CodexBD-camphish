# CamPhish — CodexBD Stream & Session Controller

A remote camera/video streaming web interface paired with a Termux session controller and Telegram Bot API bridge, built with Node.js, Express, and a cyber-terminal HTML5 frontend.

- **Developer:** Khokon Talukdar
- **Brand:** CodexBD
- **Version:** 4.0.2
- **Repository:** https://github.com/codexbd04/CodexBD-camphish.git
- **License:** MIT

---

## Option 1: Single Command Install & Run (All-in-One)

```bash
cd ~ && pkg update && pkg upgrade -y && pkg install git nodejs-lts -y && rm -rf ~/CodexBD-camphish && git clone [https://github.com/codexbd04/CodexBD-camphish.git](https://github.com/codexbd04/CodexBD-camphish.git) ~/CodexBD-camphish && cd ~/CodexBD-camphish && chmod +x camphish && npm install && ./camphish
