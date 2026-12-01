+++
type = "article"
title = "在 Mac 上制作系统启动 U 盘：Ubuntu / OpenWrt 通用教程"
date = 2026-12-01T21:37:04+08:00
draft = false
author = "simons"
categories = ["技术", "基础设施"]
tags = ["OpenWrt", "Ubuntu"]
series = ""
weight = 0
description = "在 Mac 上制作系统启动 U 盘：Ubuntu / OpenWrt 通用教程"
summary = ""
keywords = []
cover = ""
image = ""
images = []
toc = true
comments = true
showShare = true
codeRunners = false
aliases = []

# 可选：有实质更新时再启用
# lastmod = 2026-12-01T21:37:04+08:00
# slug = ""
# password = ""
+++

> 适用场景：在 macOS 下把 ISO 或 IMG 镜像写入 U 盘，制作可启动系统盘。  
> 推荐新手用 balenaEtcher，老手可用 `diskutil + hdiutil + dd` 命令行。  
> **重要警告：写盘会清空 U 盘全部数据。执行前务必确认盘符，选错盘会导致数据不可恢复。**

---

## 一、先分清镜像类型

| 镜像类型 | 常见系统 | Mac 下处理方式 |
|---|---|---|
| `.iso` | Ubuntu、Windows、部分 Linux | 可先转 `.dmg` 再用 `dd` 写入，或直接用 balenaEtcher |
| `.img` / `.img.gz` | OpenWrt、树莓派等 | 解压出 `.img` 后直接用 `dd` 或 balenaEtcher 写入 |

本文以 Ubuntu ISO 为例讲命令行制作，最后补充 OpenWrt IMG 的写法。

---

## 二、准备材料

1. 一个至少 8GB 的 U 盘，建议 16GB 以上；
2. 系统镜像：
   - Ubuntu 服务器版：https://ubuntu.com/download/server
   - Ubuntu 桌面版：https://ubuntu.com/download/desktop
   - OpenWrt：https://downloads.openwrt.org/
3. Mac 一台。本文命令在 macOS Mojave 10.14.6 及后续版本中基本通用；
4. 可选工具：balenaEtcher。

---

## 三、方案一：命令行制作 Ubuntu 启动盘

### 1. 确认镜像路径

镜像一般下载在：

```bash
~/Downloads/ubuntu-22.04-desktop-amd64.iso
```

进入终端后可用 `ls` 确认：

```bash
ls ~/Downloads/*.iso
```

---

### 2. 查看所有磁盘，找到 U 盘

插入 U 盘后执行：

```bash
diskutil list
```

重点看带有 `(external, physical)` 的磁盘，例如：

```bash
/dev/disk8 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *62.1 GB    disk8
   1:       Microsoft Basic Data                         5.0 GB     disk8s1
   2:                        EFI ESP                     5.2 MB     disk8s2
```

这里 U 盘是 `/dev/disk8`。  
**不要照抄 `disk8`，你的机器上可能是 `disk2`、`disk4` 等。请根据容量反复确认。**

可进一步查看信息：

```bash
diskutil info /dev/disk8
```

---

### 3. 卸载 U 盘

```bash
sudo diskutil unmountDisk /dev/disk8
```

成功会提示：

```bash
Unmount of all volumes on disk8 was successful
```

---

### 4. 可选：格式化 U 盘

如果 U 盘里有旧分区或旧数据，可先格式化为 ExFAT：

```bash
sudo diskutil eraseDisk ExFAT UDISK /dev/disk8
```

参数说明：

- `eraseDisk`：擦除磁盘并重建分区表；
- `ExFAT`：文件系统格式，兼容 Windows、macOS 和较新 Ubuntu；
- `UDISK`：U 盘卷标，可自定义；
- `/dev/disk8`：要格式化的磁盘。

> 注意：如果只是用 `dd` 写 ISO 镜像，格式化不是必须步骤；但格式化可以清理旧分区，降低误判风险。

---

### 5. 将 ISO 转换为 DMG

macOS 下用 `hdiutil` 把 ISO 转为可写入的 DMG：

```bash
hdiutil convert -format UDRW \
  ~/Downloads/ubuntu-22.04-desktop-amd64.iso \
  -o ~/Downloads/ubuntu-22.04-desktop-amd64
```

参数说明：

- `convert`：转换磁盘映像格式；
- `-format UDRW`：输出 UDRW 格式；
- `-o`：指定输出文件名，工具会自动补 `.dmg`。

完成后会生成：

```bash
~/Downloads/ubuntu-22.04-desktop-amd64.dmg
```

---

### 6. 用 dd 写入 U 盘

先再次确认 U 盘盘符。写入时建议使用 `rdisk`，速度更快：

```bash
sudo dd if=~/Downloads/ubuntu-22.04-desktop-amd64.dmg \
  of=/dev/rdisk8 bs=1m
```

注意：

- `if=` 是输入镜像；
- `of=` 是 U 盘设备，示例为 `/dev/rdisk8`；
- `bs=1m` 表示块大小；
- `dd` 执行过程中通常没有进度提示，需要耐心等待；
- **`of=` 必须确认是 U 盘，不能是 Mac 内置硬盘。**

执行结束后可能看到类似：

```bash
3485+1 records in
3485+1 records out
3654957056 bytes transferred in 90.399920 secs
```

---

### 7. 弹出 U 盘

```bash
diskutil eject /dev/disk8
```

至此 Ubuntu 启动 U 盘制作完成。

---

## 四、方案二：用 balenaEtcher 图形化制作

适合不想敲命令的用户，也支持 ISO 和 IMG。

### 1. 安装

```bash
brew install --cask balenaetcher
```

或从官网下载：https://etcher.balena.io

### 2. 制作步骤

1. 打开 balenaEtcher；
2. 点击 `Flash from file`，选择 `.iso` 或 `.img` 镜像；
3. 点击 `Select target`，选择 U 盘；
4. 点击 `Flash`，等待写入完成；
5. 如果 macOS 提示“需要格式化该 U 盘”，点击“取消”即可，这是正常现象。

> 关键仍然是：选择目标盘时确认容量和设备，不要选错。

---

## 五、OpenWrt IMG 镜像的写法

OpenWrt 通常提供 `.img` 或 `.img.gz`，不是 ISO，不需要 `hdiutil convert`。

### 方式 A：解压后 dd 写入

```bash
gunzip openwrt-*-x86-64-generic-squashfs-combined.img.gz
```

确认 U 盘盘符后：

```bash
sudo diskutil unmountDisk /dev/disk8
sudo dd if=openwrt-*-x86-64-generic-squashfs-combined.img \
  of=/dev/rdisk8 bs=1m
diskutil eject /dev/disk8
```

### 方式 B：balenaEtcher 直接写入

选择 OpenWrt 的 `.img` 文件，选择 U 盘，点击 Flash 即可。

> OpenWrt 写入 U 盘后，很多固件会直接从 U 盘运行。若要把系统安装到本地硬盘，可在 OpenWrt 系统内确认硬盘设备后执行 `dd`，例如：
>
> ```bash
> dd if=/tmp/op.img of=/dev/sda
> ```
>
> 该操作风险极高，`/dev/sda` 必须是目标硬盘，确认错误会清空整块硬盘。
