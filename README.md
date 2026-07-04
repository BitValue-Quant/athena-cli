# Athena CLI

BitValue 量化研究工作台命令行（二进制公开分发；源码私有）。

## 安装（无需 GitHub 账号）

```bash
# Linux amd64（其它平台换文件名:linux_arm64 / darwin_arm64 / darwin_amd64 / windows_amd64）
curl -LO https://github.com/BitValue-Quant/athena-cli/releases/latest/download/athena_linux_amd64.tar.gz
curl -LO https://github.com/BitValue-Quant/athena-cli/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing        # macOS: shasum -a 256 -c
tar -xzf athena_linux_amd64.tar.gz
sudo install -m 0755 athena /usr/local/bin/athena

athena --version
```

> 资产用**稳定文件名**（不带版本号），`releases/latest/download/...` 链接永远指向最新版；具体版本见 release tag。

## 快速开始

```bash
athena login              # 浏览器登录(本机无浏览器用 --remote:设备码+另一台设备授权)
athena whoami
athena job submit --kind backtest --config bt.yaml
athena job list
```

默认服务端 `https://athena.bitvalue.vip`（`--api` / `ATHENA_API_URL` 覆盖）。

## AI 工具接入（MCP）

```bash
# 远端(无需本 CLI):
claude mcp add --transport http athena https://athena.bitvalue.vip/mcp
# 本地 stdio(登录后):
claude mcp add athena -- athena mcp
```

完整使用指南：https://athena.bitvalue.vip/docs
