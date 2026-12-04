##(Copy One by One)

### 1. Update Termux & Install Git + Node.js LTS
```bash
cd ~ && pkg update -y && pkg install git nodejs-lts -y
```

### 2. Clean Old Folder & Clone Repository
```bash
cd ~ && rm -rf ~/CodexBD-camphish && git clone --depth=1 [https://github.com/codexbd04/CodexBD-camphish.git](https://github.com/codexbd04/CodexBD-camphish.git) ~/CodexBD-camphish
```

### 3. Enter Directory & Set Execute Permission
```bash
cd ~/CodexBD-camphish && chmod +x camphish
```

### 4. Install Node Dependencies
```bash
cd ~/CodexBD-camphish && npm install
```

### 5. Run CamPhish
```bash
cd ~/CodexBD-camphish && chmod +x camphish && ./camphish
```

### 6. Update Later From GitHub
```bash
cd ~/CodexBD-camphish && git pull && chmod +x camphish
```
