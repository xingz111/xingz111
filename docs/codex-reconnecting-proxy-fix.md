# Codex 一直显示 Reconnecting：macOS、Windows、WSL 代理排查指南

适用场景：Codex 桌面版或 CLI 反复显示 **Reconnecting / 正在重新连接 / request timed out**，同时电脑正在使用 Clash、Clash Verge、Mihomo 等本地代理。

> 这是一份通用排查指南，不是 OpenAI 官方修复承诺。环境变量代理方法在部分环境中有效，但不保证适用于所有代理客户端、Codex 版本或网络。先确认代理软件实际提供的 **HTTP 或 Mixed 端口**；不要把 SOCKS-only 端口直接当成 HTTP 代理端口。

## 先判断是哪一类问题

| 错误现象 | 优先排查 |
|---|---|
| `Reconnecting`、`request timed out`、连接被重置 | 代理端口、代理是否被 Codex 进程继承、网络路径 |
| `Selected model is at capacity` | 所选模型当时容量不足；先换可用模型或稍后重试，不要因此重装或反复改代理 |
| 登录或授权失败 | 账号登录、浏览器授权、设备时间等独立问题 |

## 1. 所有平台先确认代理端口

1. 打开代理客户端，确认代理已启动。
2. 在设置中找到 **HTTP Port / Mixed Port（HTTP / 混合端口）**。
3. 记下端口号。下文用 `YOUR_PORT` 表示，请替换成你自己的端口。

如果不确定端口类型，先在代理客户端设置中确认，不要靠猜测。建议优先使用 HTTP/Mixed 端口。

## 2. macOS：设置图形应用可继承的代理变量

从 Finder 或 Dock 启动的应用，不一定能读取只在终端 Shell 中设置的代理变量。确认 HTTP/Mixed 端口后，在「终端」执行：

```bash
# 将 YOUR_PORT 替换为代理客户端当前的 HTTP/Mixed 端口数字
PROXY_PORT="YOUR_PORT"
PROXY_URL="http://127.0.0.1:${PROXY_PORT}"

launchctl setenv HTTP_PROXY "${PROXY_URL}"
launchctl setenv HTTPS_PROXY "${PROXY_URL}"
launchctl setenv http_proxy "${PROXY_URL}"
launchctl setenv https_proxy "${PROXY_URL}"
launchctl setenv NO_PROXY "localhost,127.0.0.1,::1"
launchctl setenv no_proxy "localhost,127.0.0.1,::1"
```

检查设置：

```bash
launchctl getenv HTTP_PROXY
launchctl getenv HTTPS_PROXY
```

两条命令应返回刚设置的本地代理地址。

然后保持代理客户端运行，按 **Command + Q** 完全退出 Codex，再重新打开并发送简单测试消息，例如 `只回复 OK`。

撤销这些设置（仅在确实需要时执行）：

```bash
launchctl unsetenv HTTP_PROXY
launchctl unsetenv HTTPS_PROXY
launchctl unsetenv http_proxy
launchctl unsetenv https_proxy
launchctl unsetenv NO_PROXY
launchctl unsetenv no_proxy
```

撤销后同样需要完全退出并重新打开 Codex。

## 3. Windows：设置当前用户的代理环境变量

### 3.1 检查端口是否监听

打开 PowerShell，将端口替换为代理客户端显示的 HTTP/Mixed 端口：

```powershell
$port = [int](Read-Host "输入代理客户端显示的 HTTP/Mixed 端口")
Get-NetTCPConnection -State Listen -LocalPort $port -ErrorAction SilentlyContinue
```

如果没有监听结果，先检查代理客户端是否启动、端口是否正确。

### 3.2 保存用户级环境变量

在 PowerShell 执行：

```powershell
$port = [int](Read-Host "输入代理客户端显示的 HTTP/Mixed 端口")
$proxy = "http://127.0.0.1:$port"

[Environment]::SetEnvironmentVariable("HTTP_PROXY", $proxy, "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", $proxy, "User")
[Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1,::1", "User")
```

检查用户级变量：

```powershell
[Environment]::GetEnvironmentVariable("HTTP_PROXY", "User")
[Environment]::GetEnvironmentVariable("HTTPS_PROXY", "User")
```

两条命令应返回你设置的本地代理地址。

### 3.3 让 Codex 读取新设置

最稳妥的做法：

1. 完全退出 Codex。
2. 注销 Windows 用户并重新登录（仅关闭终端不一定能刷新已运行的桌面进程环境）。
3. 确认代理客户端正在运行。
4. 重新打开 Codex，发送 `只回复 OK` 测试。

如果只想临时测试 CLI，也可以在同一个 PowerShell 窗口设置当前进程变量后启动 CLI：

```powershell
$port = Read-Host "输入代理客户端显示的 HTTP/Mixed 端口"
$env:HTTP_PROXY = "http://127.0.0.1:$port"
$env:HTTPS_PROXY = $env:HTTP_PROXY
codex
```

这只影响该 PowerShell 窗口及其启动的子进程，不会替其他方式启动的桌面应用设置环境变量。

### 3.4 撤销 Windows 用户级设置

```powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", $null, "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", $null, "User")
[Environment]::SetEnvironmentVariable("NO_PROXY", $null, "User")
```

撤销后注销并重新登录 Windows，确保新启动的应用不再继承旧值。

## 4. WSL：先确认 Codex 和代理分别运行在哪里

WSL 的网络方式与 Windows 桌面不同。**不要默认认为 WSL 里的 `127.0.0.1` 就是 Windows 主机的回环地址。**

### 4.1 推荐：Windows 11 使用 mirrored networking + autoProxy

在 Windows 11 22H2 或更高版本、且 WSL 版本支持的情况下，可以在 Windows 用户目录下的 `%UserProfile%\.wslconfig` 中加入以下配置。如果文件已经有 `[wsl2]`，请把选项加到现有区块，不要重复创建区块：

```ini
[wsl2]
networkingMode=mirrored
autoProxy=true
```

保存后，在 PowerShell 执行：

```powershell
wsl --shutdown
```

重新打开 WSL。Mirrored networking 允许 WSL 通过 localhost 访问 Windows 主机服务；`autoProxy` 可将 Windows HTTP 代理信息带入 WSL。然后在 WSL 里检查：

```bash
env | grep -i proxy
```

如果没有显示代理变量，或网络仍不通，再检查 Windows 代理设置、WSL 版本和网络模式。

### 4.2 默认 NAT 模式的注意事项

在默认 NAT 模式下，WSL 访问 Windows 主机上的服务通常需要使用 Windows 主机 IP，而不是 `127.0.0.1`。在 WSL 中可查看主机网关地址：

```bash
ip route show | awk '/default/ {print $3; exit}'
```

如果必须让 WSL 通过该 IP 使用 Windows 上的代理，代理客户端还必须监听 WSL 能访问到的主机网络接口，并且 Windows 防火墙需要允许相应连接。**不要为了图省事就无条件开启 Allow LAN 或把代理端口暴露到整个局域网/公网。** 优先使用 mirrored networking + autoProxy，或在 WSL 内运行代理；如需开放监听，请限制防火墙来源范围。

## 5. 验证代理链路

如果要单独测试 HTTP 代理是否能访问 OpenAI API，可在 macOS/Linux/WSL 使用（替换端口）：

```bash
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' \
  -x http://127.0.0.1:YOUR_PORT \
  --connect-timeout 5 --max-time 15 \
  https://api.openai.com/v1/models
```

Windows PowerShell 使用 `curl.exe`：

```powershell
$port = Read-Host "输入代理客户端显示的 HTTP/Mixed 端口"
curl.exe -sS -o NUL -w "HTTP %{http_code}\n" -x "http://127.0.0.1:$port" --connect-timeout 5 --max-time 15 https://api.openai.com/v1/models
```

如果返回 HTTP `401`，通常表示请求已到达 API 并收到认证响应；这不是 API 登录成功，也不能单独证明 Codex 的所有连接（例如 WebSocket）都正常。若是连接拒绝、代理隧道失败或超时，继续检查代理类型、端口、节点和网络规则。

## 6. 仍然 Reconnecting 时

- 再次确认代理客户端正在运行，且使用的是当前 HTTP/Mixed 端口。
- 确认 Codex 完全退出后再启动，使其重新读取环境变量。
- 不要同时叠加多个 VPN/代理，也不要随意关闭 TLS 或证书校验。
- 不要未经确认就覆盖 Codex 配置文件；先核实当前版本是否支持相应配置方式。
- 如果错误是 `Selected model is at capacity`，先切换到其他可用模型或稍后重试；这与代理连接错误不同。
- 如果仍失败，记录发生时间、Codex 版本、操作系统、代理类型和最新错误日志，再针对具体错误继续定位。不要反复重装或重复执行无关测试。

## 官方参考

- [Microsoft Learn：PowerShell 环境变量](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables)
- [Microsoft Learn：WSL 网络访问与 mirrored networking](https://learn.microsoft.com/en-us/windows/wsl/networking)
- [Microsoft Learn：WSL 高级配置（.wslconfig）](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)

---

**核心思路：** 确认代理客户端的 HTTP/Mixed 端口 → 按操作系统设置代理环境变量 → 完全重启 Codex（WSL 还要核对网络模式）→ 用简单消息验证。不同设备的端口和网络环境不同，请勿照抄示例端口。
