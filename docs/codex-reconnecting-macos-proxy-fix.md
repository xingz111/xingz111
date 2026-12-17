# macOS Codex 一直显示 Reconnecting：代理配置修复指南

适用场景：macOS 上 Codex 桌面版反复显示 **Reconnecting / 正在重新连接**，而本机正在使用 Clash Verge、Mihomo 等本地代理。

> 这套方法来自一次实际排障验证：Clash Verge 的 HTTP/mixed 代理端口为 `127.0.0.1:7897`，设置 macOS 图形会话代理环境变量并彻底重启 Codex 后，GPT-6.2 的简单请求恢复成功。不同电脑的端口可能不同，不能直接照抄示例端口；此方法也不保证适用于所有网络环境。

## 1. 确认代理端口

1. 打开 Clash Verge，确认代理已经启动。
2. 在设置中找到 **HTTP / Mixed Port（HTTP/混合端口）**。
3. 记下端口，例如 `7897`。不要误用 SOCKS-only 端口。

可以在终端检查端口是否正在监听（将 `7897` 替换成自己的端口）：

```bash
lsof -nP -iTCP:7897 -sTCP:LISTEN
```

如果没有监听结果，先检查代理软件是否启动、端口是否正确。

## 2. 设置 macOS 图形应用代理环境变量

Codex 如果从 Finder 或 Dock 启动，可能拿不到只在终端 Shell 中设置的代理变量。可在终端执行以下命令：

```bash
# 将 7897 替换为代理软件当前的 HTTP/Mixed 端口
launchctl setenv HTTP_PROXY "http://127.0.0.1:7897"
launchctl setenv HTTPS_PROXY "http://127.0.0.1:7897"
launchctl setenv http_proxy "http://127.0.0.1:7897"
launchctl setenv https_proxy "http://127.0.0.1:7897"
launchctl setenv NO_PROXY "localhost,127.0.0.1,::1"
launchctl setenv no_proxy "localhost,127.0.0.1,::1"
```

检查是否设置成功：

```bash
launchctl getenv HTTP_PROXY
launchctl getenv HTTPS_PROXY
```

两条命令都应返回你设置的代理地址，例如 `http://127.0.0.1:7897`。

## 3. 完全重启 Codex 并测试

1. 保持代理软件运行。
2. 完全退出 Codex：按 **Command + Q**，不要只关闭窗口。
3. 重新打开 Codex。
4. 先选择一个当前可用的模型，发送简单消息，例如：`只回复 OK`。
5. 如果正常收到回复，再开启新会话复测，确认连接是否稳定。

设置环境变量后必须重新启动 Codex，已经运行的进程不会自动获得新环境变量。

## 4. 仍然无法连接时

- 重新确认代理软件正在运行，且端口是当前的 HTTP/Mixed 端口。
- 检查端口是否监听；不要把 SOCKS-only 端口当成 HTTP 代理端口。
- 确认设置变量后确实完全退出并重新打开了 Codex。
- 不要同时叠加多个 VPN/代理，也不要随意关闭 TLS/证书校验。
- 不要未经确认就覆盖 `~/.codex/.env`；不同版本是否读取该文件需要先核实。
- 如果报错是 **Selected model is at capacity**，这通常是所选模型当时容量不足，不等同于代理断连。可暂时切换到其他可用模型，稍后再试。
- 如果仍然出现 Reconnecting，记录发生时间和最新错误日志，再继续定位；不要反复重装或重复执行无关测试。

## 5. 如何撤销设置

如果需要恢复原来的环境变量状态，可执行：

```bash
launchctl unsetenv HTTP_PROXY
launchctl unsetenv HTTPS_PROXY
launchctl unsetenv http_proxy
launchctl unsetenv https_proxy
launchctl unsetenv NO_PROXY
launchctl unsetenv no_proxy
```

撤销后同样需要完全退出并重新打开 Codex。

---

**核心思路：** 确认本机代理的 HTTP/Mixed 端口 → 用 `launchctl` 把代理变量设置到 macOS 图形会话 → 完全重启 Codex → 用简单请求验证。端口以本机代理软件的实际配置为准。
