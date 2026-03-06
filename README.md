# OpenClaw-on-Android
install OpenClaw on Android devices wittout root

# Termux + proot-distro + Ubuntu 部署 OpenClaw 指南

> 在 Android 手机上通过 Termux + proot-distro 部署 OpenClaw，配置 qwen3-omni-flash 模型，并通过 Telegram Bot 实现 AI 对话交互。

---

## 一、环境准备

### 1.1 安装 Termux

从 [F-Droid](https://f-droid.org/packages/com.termux/) 下载安装 Termux（不要用 Google Play 版本，已过时）。

### 1.2 安装 proot-distro 并配置 Ubuntu

```bash
# 更新 Termux 包
pkg update && pkg upgrade

# 安装 proot-distro
pkg install proot-distro

# 安装 Ubuntu
proot-distro install ubuntu

# 登录 Ubuntu
proot-distro login ubuntu
```

### 1.3 Ubuntu 基础环境配置

```bash
apt update && apt upgrade -y
apt install -y curl wget git nano
```

---

## 二、安装 Node.js（通过 nvm）

### ⚠️ 卡点一：GitHub 访问受限

在国内网络环境下，直接从 GitHub 安装 nvm 大概率会遇到 TLS 握手失败：

```
curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
```

或者 `git clone` 阶段报错：

```
fatal: unable to access 'https://github.com/nvm-sh/nvm.git/': GnuTLS handshake failed
```

**解决方案：通过 GitHub 代理下载压缩包，完全绕过 git clone**

```bash
# 创建 nvm 目录
mkdir -p ~/.nvm

# 通过代理下载 nvm 压缩包（如果一个代理不通，换下一个）
curl -L https://ghfast.top/https://github.com/nvm-sh/nvm/archive/refs/tags/v0.39.7.tar.gz -o /tmp/nvm.tar.gz

# 备选代理
# curl -L https://mirror.ghproxy.com/https://github.com/nvm-sh/nvm/archive/refs/tags/v0.39.7.tar.gz -o /tmp/nvm.tar.gz
# curl -L https://gh-proxy.com/https://github.com/nvm-sh/nvm/archive/refs/tags/v0.39.7.tar.gz -o /tmp/nvm.tar.gz

# 解压到 ~/.nvm
tar -xzf /tmp/nvm.tar.gz --strip-components=1 -C ~/.nvm

# 配置环境变量
cat >> ~/.bashrc << 'EOF'
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
EOF

# 生效
source ~/.bashrc

# 验证
nvm --version
```

### 安装 Node.js

```bash
# 设置 Node 镜像源（加速下载）
export NVM_NODEJS_ORG_MIRROR=https://npmmirror.com/mirrors/node

# 安装 Node.js（推荐 v20 或 v22 LTS）
nvm install 22

# 验证
node --version
npm --version
```

---

## 三、安装 OpenClaw

```bash
npm install -g openclaw@latest
```

---

## 四、创建 proot 兼容补丁

### ⚠️ 卡点二：Gateway 无法启动 —— `uv_interface_addresses` 错误

这是整个部署过程中最关键的卡点。proot 是用户态模拟的 root 环境，无法执行真正的系统调用。Node.js 的 `os.networkInterfaces()` 在 proot 下会直接崩溃：

```
SystemError [ERR_SYSTEM_ERROR]: A system error occurred: 
uv_interface_addresses returned Unknown system error 13 (Unknown system error 13)
```

**此错误会影响 `openclaw onboard` 和 `openclaw gateway` 两个阶段。**

**解决方案：创建 ESM 格式的 monkey-patch 脚本，拦截 `os.networkInterfaces()` 调用**

```bash
cat > /root/openclaw-patch.mjs << 'EOF'
import os from 'node:os';
const original = os.networkInterfaces;
os.networkInterfaces = function() {
  try {
    return original.call(os);
  } catch (e) {
    return {
      lo: [{
        address: '127.0.0.1',
        netmask: '255.0.0.0',
        family: 'IPv4',
        mac: '00:00:00:00:00:00',
        internal: true,
        cidr: '127.0.0.1/8'
      }]
    };
  }
};
EOF
```

**为什么必须用 `.mjs` 和 `--import`？**

OpenClaw 使用 ESM 模块系统（`import/export`），不是 CommonJS（`require`）。如果用 `--require` 加载 `.js` 文件，patch 不会对 ESM 模块生效。必须用 `--import` 加载 `.mjs` 文件。

**设置环境变量（每次登录 proot 都需要）：**

```bash
export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"
```

建议写入 `~/.bashrc` 自动加载：

```bash
echo 'export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"' >> ~/.bashrc
source ~/.bashrc
```

---

## 五、配置 Telegram Bot

在运行 onboard 之前，先去 Telegram 创建 Bot：

1. 在 Telegram 中搜索 `@BotFather`，发送 `/newbot`
2. 按提示设置 Bot 名称和用户名
3. 获取 Bot Token（格式如 `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`）
4. 记下你自己的 Telegram 数字 ID（可以给 `@userinfobot` 发消息获取）

---

## 六、运行 Onboard 引导配置

```bash
# 确保 patch 环境变量已设置
export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"

# 启动引导向导
openclaw onboard
```

向导会依次引导你配置：

1. **Model/Auth** — 选择模型提供商和 API Key
2. **Workspace** — 工作空间目录（默认 `~/.openclaw/workspace`）
3. **Gateway** — 端口、绑定地址等
4. **Channels** — 选择 Telegram，输入 Bot Token 和你的 Telegram ID
5. **Hooks** — 可以选 Skip
6. **Systemd** — proot 下不可用，会自动跳过，这是正常的

---

## 七、配置 qwen3-omni-flash 模型

### ⚠️ 卡点三：模型上下文窗口限制

onboard 配置完模型后，聊天时可能报错：

```
Agent failed before reply: Model context window too small (4096 tokens). Minimum is 16000.
```

**原因：** OpenClaw 没有 qwen3-omni-flash 的内置元数据，默认将上下文窗口识别为 4096 tokens，但 OpenClaw 要求最低 16000 tokens。

**解决方案：手动修改配置文件，指定上下文窗口大小**

```bash
nano /root/.openclaw/openclaw.json
```

找到模型配置部分，添加或修改 `contextWindow`（具体字段名以实际配置结构为准）：

```json
{
  "model": {
    "name": "qwen3-omni-flash",
    "contextWindow": 32768
  }
}
```

> qwen3-omni-flash 实际支持 32K+ 上下文，设置为 32768 即可。如果你使用的是阿里云 DashScope API，确保 API Key 和 Base URL 配置正确。

---

## 八、启动 Gateway

```bash
# 确保 patch 已加载
export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"

# 前台启动（调试用）
openclaw gateway

# 后台启动（日常使用）
nohup openclaw gateway > /root/openclaw.log 2>&1 &

# 查看日志
tail -f /root/openclaw.log
```

启动成功后会输出类似：

```
[gateway] listening on ws://0.0.0.0:18789
```

---

## 九、验证与使用

### 9.1 Dashboard 访问

onboard 完成后会给出一个 Dashboard 链接：

```
http://127.0.0.1:18789/#token=xxxxx
```

在手机浏览器中打开即可访问管理界面。

> 如果无法访问，尝试启动时绑定 `0.0.0.0`：`openclaw gateway --bind 0.0.0.0`

### 9.2 Telegram 交互

直接在 Telegram 中给你的 Bot 发消息，如果 Gateway 正常运行且 Telegram 配置正确，Bot 会通过 AI 模型回复你。

---

## 十、常见问题汇总

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `curl: (35) TLS connect error` | 国内网络无法访问 GitHub | 使用 GitHub 代理或镜像下载 |
| `GnuTLS handshake failed` | git clone GitHub 仓库失败 | 不用 git，直接下载 tar.gz 压缩包 |
| `uv_interface_addresses Unknown system error 13` | proot 不支持网络接口系统调用 | 创建 ESM patch 脚本，用 `--import` 加载 |
| `--require` 加载 patch 无效 | OpenClaw 使用 ESM 模块，`--require` 只对 CJS 生效 | 改用 `.mjs` 文件 + `--import` |
| `Systemd user services unavailable` | proot 不支持 systemd | 正常现象，手动启动 gateway 即可 |
| `context window too small (4096)` | OpenClaw 不识别 qwen3-omni-flash 的上下文大小 | 在配置文件中手动指定 `contextWindow: 32768` |
| Dashboard 无法访问 | gateway 绑定了 127.0.0.1 | 启动时加 `--bind 0.0.0.0` |

---

## 十一、每次启动的完整流程

```bash
# 1. 打开 Termux
# 2. 登录 proot Ubuntu
proot-distro login ubuntu

# 3. 启动 OpenClaw Gateway（环境变量已写入 .bashrc 则自动加载）
openclaw gateway

# 4. 去 Telegram 跟 Bot 聊天即可
```

如果没有把 `NODE_OPTIONS` 写入 `.bashrc`，每次需要手动设置：

```bash
export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"
openclaw gateway
```
持久化写入.bashrc
```bash
echo 'export NODE_OPTIONS="--import file:///root/openclaw-patch.mjs"' >> ~/.bashrc
source ~/.bashrc
```
