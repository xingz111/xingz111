# macOS Codex 一直显示 Reconnecting：代理配置修复指南

适用场景：macOS 上 Codex 桌面版反复显示 **Reconnecting / 正在重新连接**，同时电脑正在使用 Clash Verge、Mihomo 等本地代理。

> 本指南提供一种可尝试的排查方法，不保证适用于所有网络、代理客户端或 Codex 版本。请以自己电脑上代理软件显示的实际端口为准。

## 1. 确认代理端口

1. 打开代理客户端，确认代理已启动。
2. 在设置中找到 **HTTP Port / Mixed Port（HTTP / 混合端口）**。
3. 记下端口号。不要把 SOCKS-only 端口误当成 HTTP 代理端口。

在终端检查端口是否正在监听（将下面的 `YOUR_PORT` 替换为实际数字）：

```bash
lsof -nP -iTCP:YOUR_PORT -sTCP:LISTEN
```

如果没有监听结果，先检查代理客户端是否运行、端口是否填写正确。

## 2. 将代理变量设置到 macOS 图形会话

从 Finder 或 Dock 启动的应用，不一定能读取只在终端 Shell 中设置的代理变量。确认代理客户端的 HTTP/Mixed 端口后，在终端执行以下命令：

```bash
# 把 YOUR_PORT 替换为代理客户端当前的 HTTP/Mixed 端口数字
PROXY_PORT="YOUR_PORT"
PROXY_URL="http://127.0.0.1:${PROXY_PORT}"

launchctl setenv HTTP_PROXY "${PROXY_URL}"
launchctl setenv HTTPS_PROXY "${PROXY_URL}"
launchctl setenv http_proxy "${PROXY_URL}"
launchctl setenv https_proxy "${PROXY_URL}"
launchctl setenv NO_PROXY "localhost,127.0.0.1,::1"
launchctl setenv no_proxy "localhost,127.0.0.1,::1"
```

检查是否设置成功：

```bash
launchctl getenv HTTP_PROXY
launchctl getenv HTTPS_PROXY
```

两条命令都应返回你设置的本地代理地址。

## 3. 完全重启 Codex 并测试

1. 保持代理客户端运行。
2. 完全退出 Codex：按 **Command + Q**，不要只关闭窗口。
3. 重新打开 Codex。
4. 选择一个当前可用的模型，发送简单消息，例如：`只回复 OK`。
5. 如果收到回复，再新建会话复测，观察是否仍出现 Reconnecting。

设置环境变量后必须重新启动 Codex；已经运行的进程不会自动获得新环境变量。

## 4. 仍然无法连接时

- 重新确认代理客户端正在运行，端口是当前的 HTTP/Mixed 端口。
- 检查端口是否监听；不要把 SOCKS-only 端口当成 HTTP 代理端口。
- 确认设置变量后，确实完全退出并重新打开了 Codex。
- 不要同时叠加多个 VPN/代理，也不要随意关闭 TLS 或证书校验。
- 不要未经确认就覆盖 Codex 配置文件；先核实当前版本是否支持相应配置方式。
- 如果报错是 **Selected model is at capacity**，通常表示所选模型当时容量不足，不等同于代理断连。可暂时切换到其他可用模型，稍后再试。
- 如果仍然出现 Reconnecting，记录发生时间和最新错误日志，再继续定位；不要反复重装或重复执行无关测试。

## 5. 如何撤销设置

如果需要撤销本指南设置的环境变量，可执行：

```bash
launchctl unsetenv HTTP_PROXY
launchctl unsetenv HTTPS_PROXY
launchctl unsetenv http_proxy
launchctl unsetenv https_proxy
launchctl unsetenv NO_PROXY
launchctl unsetenv no_proxy
```

撤销前请确认这些变量没有被其他应用或工作流程使用。撤销后同样需要完全退出并重新打开 Codex。

---

**核心思路：** 确认本机代理的 HTTP/Mixed 端口 → 使用 `launchctl` 将代理变量设置到 macOS 图形会话 → 完全重启 Codex → 用简单请求验证。不同设备的端口和网络环境可能不同，请勿照抄他人的端口号。
