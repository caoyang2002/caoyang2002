+++
type = "article"
title = '安装 JupyterLab'
date = 2025-12-28T21:00:56+08:00
draft = false
author = "simons"
categories = ["技术", "工具"]
tags = ["JupyterLab", "Docker", "Conda", "Python", "开发环境"]
description = "本文提供了两种在本地安装和启动JupyterLab开发环境的方法：使用Docker快速部署完整的数据科学栈，或通过Conda进行灵活的包管理安装。文中包含具体的命令行操作步骤，适合需要配置Python交互式编程环境的开发者参考。"
+++

# 使用 Docker
> 参考： [docker stack](https://jupyter-docker-stacks.readthedocs.io/)


# Conda 安装

> 参考: [jupyter lab](https://lab.jupyter.org.cn)

# 安装

```bash
conda install -c conda-forge JupyterLab
```

## 启动

```bash
jupyter lab
```
