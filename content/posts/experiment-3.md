---
title: "实验三：Linux Shell 编程及 Makefile 实践"
date: 2026-10-22
draft: false
categories: ["Linux课程"]
tags: ["Shell","Bash","Makefile"]
---

##实验目的与内容

本次实验练习使用 Vim 编写 Bash Shell 脚本，掌握变量、read 输入、条件判断、case 分支、for 循环、日期日志记录及脚本调试，并结合 Makefile 进行实践。

## 实验步骤摘要

1. 使用 `#!/bin/bash` 声明解释器，编写脚本并通过 `chmod +x` 赋予执行权限。
2. 使用 `read -p` 读取输入，利用 `if/elif/else` 和 `case` 进行条件判断。
3. 使用 `date +"%Y-%m-%d-%H-%M-%S"` 生成时间戳，结合 `tee -a` 将运行信息同时输出到屏幕和日志文件。
4. 使用 for 循环遍历命令行参数，判断文件或目录并执行备份复制。
5. 使用 `bash -x 脚本名` 调试脚本，排查变量与条件判断问题。
6. 编写 Makefile 规则，结合 Shell 脚本完成自动化构建与交付练习。

##实验总结

通过本次实验掌握了 Bash 脚本基本语法、条件与循环控制、日志记录和调试方法，理解了 Shell 脚本与 Makefile 在自动化任务中的作用。
