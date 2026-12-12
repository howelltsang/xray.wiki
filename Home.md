# Xrayctl Wiki

Xrayctl 在 Linux 上部署和管理 Xray，适用于独立节点和经落地机出网。使用方式包括数字菜单和命令行。首次使用可看[安装与部署](https://github.com/howelltsang/xray/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2)。

## 文档索引

- [安装与部署](https://github.com/howelltsang/xray/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2)涵盖系统要求、独立节点、线路机和落地机，以及 Trojan + TLS、SOCKS5 + TLS 和两种 WireGuard 方式。
- [数字菜单](https://github.com/howelltsang/xray/wiki/%E6%95%B0%E5%AD%97%E8%8F%9C%E5%8D%95)包含完整的菜单树和客户端入站编号。
- [命令行用法](https://github.com/howelltsang/xray/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E7%94%A8%E6%B3%95)包含内核安装、首次部署和常用命令示例。
- [协议与连接](https://github.com/howelltsang/xray/wiki/%E5%8D%8F%E8%AE%AE%E4%B8%8E%E8%BF%9E%E6%8E%A5)说明协议、传输、证书准备和连接信息导出。
- [日常管理](https://github.com/howelltsang/xray/wiki/%E6%97%A5%E5%B8%B8%E7%AE%A1%E7%90%86)说明如何管理节点、用户、落地机、路由和备份。
- [故障排查](https://github.com/howelltsang/xray/wiki/%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5)涵盖启动故障、连接故障、变更回滚和配置恢复。

## 入站、出站和落地机

入站接收连接，出站负责将流量发送到下一段。单台主机的客户端连接节点入站，未匹配路由的流量沿默认出站发送。

使用线路机和落地机时，流量路径为 `客户端 → 线路机 → 落地机 → 互联网`。客户端连接线路机的入站，线路机把流量交给 `upstream` 出站，落地机接收并将流量发往互联网。

## 技术栈

| 技术 | 在 Xrayctl 中的用途 |
|---|---|
| Bash、Linux、GNU 基础工具 | 运行安装部署脚本、命令行和数字菜单 |
| Xray-core、systemd | 处理代理流量，管理 Xray 服务和日志 |
| Linux WireGuard、wireguard-tools（可选） | 为 SOCKS5 上游建立系统 VPN |
| JSON、jq、flock | 生成和修改配置，对并发写入加锁 |
| curl、unzip、SHA-256 | 下载、解压和校验内核发布包 |
| OpenSSL | 检查证书、匹配私钥并生成随机凭据 |
| Certbot、Let’s Encrypt（可选） | 用 ACME HTTP-01 签发和续期 TLS 证书 |
| nftables、qrencode（可选） | 分别用于管理端口访问规则、在本机生成连接二维码 |

## 致谢

感谢 XTLS、Certbot 和 Let’s Encrypt 的维护者与贡献者，提供代理内核、配置文档和证书签发工具与服务。[Xray-core](https://github.com/XTLS/Xray-core) · [Xray 配置文档](https://xtls.github.io/en/config/) · [Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html) · [Let’s Encrypt](https://letsencrypt.org/)

[返回项目](https://github.com/howelltsang/xray)
