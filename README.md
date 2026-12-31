# tailscale-abing

通过 GitHub Actions 临时启动一台 Windows 机器，并用 Tailscale 组网后通过远程桌面（RDP）连接。

> 工作流文件：[.github/workflows/windows-rdp.yml](.github/workflows/windows-rdp.yml)

## 工作原理

工作流会在一台 `windows-latest` 的 GitHub 托管 Runner 上依次执行：

1. 开启远程桌面并放行防火墙；
2. 创建管理员账号；
3. 安装 Tailscale 并使用 Auth Key 登录，让这台机器加入你的 Tailscale 网络；
4. 保持任务运行以维持会话（最长 6 小时，受 GitHub Actions 单任务时长限制）。

Runner 是临时的，任务结束或超时后机器会被回收，里面的数据不会保留。

## 使用前准备

1. 在 [Tailscale 管理后台](https://login.tailscale.com/admin/settings/keys) 生成一个 Auth Key（建议使用一次性、预授权的 key）。
2. 在本仓库的 **Settings → Secrets and variables → Actions** 中新增 Secret：
   - 名称：`TAILSCALE_AUTHKEY`
   - 值：上一步生成的 Auth Key
3. 修改 [.github/workflows/windows-rdp.yml](.github/workflows/windows-rdp.yml) 中第 2 步里写死的登录密码，换成你自己的强密码（不要把密码直接提交到公开仓库，更推荐的做法是同样放进 Secrets 再读取）。
4. 在用于连接的电脑上安装 [Tailscale 客户端](https://tailscale.com/download) 并登录同一账号。

## 启动 RDP 服务器

1. 打开仓库的 **Actions** 页面，选择 **Windows Cloud RDP**。
2. 点击 **Run workflow**，然后等待任务运行到第 3 步。
3. 在任务的日志里找到输出的 Tailscale IP（形如 `100.x.x.x`）以及登录用户名和密码。

## 连接远程桌面

在 Windows 上打开「远程桌面连接」（`mstsc`），输入日志里的 Tailscale IP，用户名填 `NvdAdmin`，密码填脚本中设置的密码。

macOS / Linux 可使用任意支持 RDP 的客户端（例如 Microsoft Remote Desktop、Remmina），连接到同一个 IP。

## 注意事项

- 任务默认运行到 GitHub Actions 的 6 小时上限后自动结束，需要时重新运行工作流即可。
- 不要公开分享运行日志，日志里会显示登录凭据和 Tailscale IP。
- 连接前请确认本地电脑的 Tailscale 处于已连接状态。
