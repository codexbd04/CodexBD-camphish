# CamPhish — CodexBD Stream & Session Controller

A remote camera/video streaming web interface paired with a Termux session controller and Telegram Bot API bridge, built with Node.js, Express, and a cyber-terminal HTML5 frontend.

- **Developer:** Khokon Talukdar
- **Brand:** CodexBD
- **Version:** 4.0.2
- **Repository:** https://github.com/codexbd04/CodexBD-camphish.git
- **License:** MIT

---

## Install & Run (Single Command)

Copy and paste this single command in Termux to install everything and launch the tool:

```bash
cd ~ && pkg update -y && pkg install git nodejs-lts -y && rm -rf ~/CodexBD-camphish && git clone --depth=1 [https://github.com/codexbd04/CodexBD-camphish.git](https://github.com/codexbd04/CodexBD-camphish.git) ~/CodexBD-camphish && cd ~/CodexBD-camphish && chmod +x camphish && npm install && ./camphish
