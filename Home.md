# Xrayctl 百科

Xrayctl 用于在运行 systemd 的 Debian 13 主机上部署和管理 Xray。数字菜单适合交互配置，命令行适合重复操作。将 `xrayctl.sh` 放到主机上，在脚本所在目录运行 `sudo bash xrayctl.sh` 即可打开菜单。

## 使用指南

- [安装与部署](https://github.com/howelltsang/xray/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2) · 从 Debian 13 安装内核，部署单台或双台 VPS，或在已有主机上新增节点
- [协议与连接](https://github.com/howelltsang/xray/wiki/%E5%8D%8F%E8%AE%AE%E4%B8%8E%E8%BF%9E%E6%8E%A5) · 选择入站协议、传输和证书，导出客户端连接链接或二维码
- [日常管理](https://github.com/howelltsang/xray/wiki/%E6%97%A5%E5%B8%B8%E7%AE%A1%E7%90%86) · 管理节点、用户、出站和落地机，备份、恢复和更新配置
- [故障排查](https://github.com/howelltsang/xray/wiki/%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) · 排查服务、客户端连接、双 VPS 转发和中断事务

## 菜单速查

| 场景 | 路径 |
| --- | --- |
| 部署独立节点 | `9 → 1` |
| 部署线路机 | `9 → 2` |
| 部署落地机 | `9 → 3` 或 `3 → 4` |
| 在已部署主机创建节点 | `9 → 4` |
| 导出客户端链接或二维码 | `2 → 8` 或 `2 → 9` |
| 管理出站和落地机 | `3`「出站与落地机」 |
| 查看服务状态和日志 | `6 → 1` 或 `6 → 5` |

## 入站、出站和落地机

入站负责接收连接，出站负责把流量发出去。单台 VPS 的客户端连接节点入站，未匹配路由的流量沿默认出站发送。

双 VPS 的流量路径是 `客户端 → 线路机 → 落地机 → 互联网`。在线路机上，客户端连接入站，路由将流量交给名为 `upstream` 的出站。落地机通过自己的入站接收来自线路机的连接，再将流量发往互联网。

[项目 README](https://github.com/howelltsang/xray/blob/main/README.md)
