---
title: "实验一：Linux 安装及基本命令练习"
date: 2026-09-09
draft: false
categories: ["Linux课程"]
tags: ["虚拟机","基本命令","SSH"]
---

##实验目的与内容

本次实验主要练习 VMware/VirtualBox 虚拟机安装 Ubuntu/CentOS，配置网络模式（NAT/桥接），通过克隆或导入导出部署虚拟机，并利用 SSH 实现远程连接，同时熟悉基本目录操作命令。

## 实验步骤摘要

1. 新建虚拟机，分配内存、核心数及磁盘空间，挂载 Linux ISO 完成安装。
2. 使用 `ip addr` 查看虚拟机 IP，使用 `ping -c 4 www.baidu.com` 测试外网连通性。
3. 确认 SSH 服务状态：`systemctl status ssh`，如未运行则启动并设为开机自启。
4. 基本命令练习：`pwd` 查看当前目录，`cd /etc` 切换目录，`ls -l` 查看详细内容，`cd ~` 返回主目录。
5. 克隆虚拟机时重新生成 MAC 地址，修改第二台主机名及 IP，使用 `ssh 用户名@第二台IP` 远程登录验证。

##实验总结

通过本次实验掌握了 Linux 虚拟机部署、网络配置和 SSH 远程登录流程，理解了桥接、NAT、仅主机三种网络模式的区别，并熟悉了常用的目录与文件操作命令。
