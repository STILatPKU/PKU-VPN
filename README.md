# pkuvpn

使用open connect连接北大VPN，实现VPN和clashX代理同时启动。灵感来自于[这里](https://github.com/zhuozhiyongde/PKU-VPN)和[这里](https://github.com/PKUfudawei/pkuvpn/)。

在使用前，请确保你已经**细心且完全**地阅读了此文档，**包括 Q&A 部分**。

## 安装和配置

1. clone 本项目到本地

2. 在项目目录执行安装脚本：

   ```shell
   ./install.sh
   ```

   这会在 `~/.local/bin` 中创建 `pkuvpn` 命令的符号链接。

3. 检查 `~/.local/bin` 是否在 PATH 中。如果不在，在 `~/.zshrc` 中添加：

   ```zsh
   export PATH="$HOME/.local/bin:$PATH"
   ```

   然后执行：

   ```shell
   source ~/.zshrc
   ```

4. 现在你就可以在任何地方使用 `pkuvpn` 命令了！接下来执行设置命令，把 IAAA 账号密码安全保存到 macOS 钥匙串：

   ```shell
   pkuvpn setup
   ```

5. 在终端安装 OpenConnect（需要 v9.20 或更高版本）：

   ```shell
   brew install openconnect
   # 如果已经安装过旧版本：
   brew upgrade openconnect
   openconnect --version
   ```

   旧版 OpenConnect（例如 v9.12）处理 Pulse 分片时可能异常断开。

6. 如果你希望后续 `pkuvpn start` 连管理员密码也不再输入，可执行（一次性配置 sudo 白名单）：

   ```shell
   pkuvpn set-sudo-nopasswd
   ```

## 使用方式

* 连接 VPN：在终端前台输入 `pkuvpn start`。IAAA 账号密码从 macOS 钥匙串读取，不再每次输入。若已执行 `pkuvpn set-sudo-nopasswd`，管理员密码也无需每次输入。
* 如果提示要求输入 Token Code，输入手机号的第 4 至 7 位；如果随后提示补充额外凭据，按屏幕提示输入。
* 连接期间需要保持运行 `pkuvpn start` 的终端窗口开启。关闭窗口或按 `Ctrl+C` 都会断开 VPN；当前不支持关闭终端后继续在后台运行。
* 断开 VPN：使用 `Ctrl+C` 终止 VPN 连接进程。你也可以在另一个终端窗口中使用 `pkuvpn stop` 命令。

## 卸载方式

如果你想完全卸载 pkuvpn 并清理所有相关的修改和记录，执行卸载脚本：

```shell
./uninstall.sh
```

此脚本会清理以下内容：

* 符号链接：`~/.local/bin/pkuvpn`
* macOS 钥匙串中保存的 IAAA 用户名和密码
* sudo 免密配置：`/etc/sudoers.d/pkuvpn`
* VPN 日志文件：`~/.pkuvpn.log`
* 运行中的 VPN 进程

卸载后你的计算机将还原到使用 pkuvpn 前的状态。

## Q&A

### 出现 `Unknown Pulse packet`、`Short packet received` 或 `Unrecoverable I/O error` 后断开？

这是旧版 OpenConnect 处理 Pulse 分片的问题。请按安装步骤将 OpenConnect 升级到 v9.20 或更高版本，再重新连接。

### 出现 `** Error: The parameters were not valid.` 或 `is not a recognized network service.`？

这是 macOS 下 `vpnc-script` 配置 DNS 时产生的无害提示：脚本尝试通过默认路由的 `utun` 接口查找系统网络服务，但 `networksetup` 中并没有对应的服务。前面可能还会出现 `route` 或 `fe80::` 提示。只要日志随后显示 `Configured as` 且网络访问正常，可以忽略这些输出。

### 提示 `Please enter your passcode:`，但输入没有反应？

请确认从真实的 Terminal 窗口前台运行 `pkuvpn start`，不要在无 TTY 的自动化工具中运行。使用项目最新版本并保持窗口开启。

### 连接一段时间后断开？

旧版 OpenConnect 的 Pulse 分片问题可能导致传输过程中异常断开。请先升级到 v9.20 或更高版本。如果升级后仍然断开，查看 `~/.pkuvpn.log` 末尾的报错信息。
