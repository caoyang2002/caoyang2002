+++
title = "实现 Telegram 机器人自动推送通知"
date = 2026-12-07T09:03:35+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "工具"]
tags = ["Telegram", "Python", "自动化", "通知"]
series = ""
weight = 0

description = "用 Telegram Bot API 实现自动推送通知：从 BotFather 获取 Token、定位 Chat ID，到用 curl 与 Python 发送消息，再接入 GitHub Actions 与 crontab 定时触发，并处理消息格式、限流与 Token 安全等常见问题。"
summary = ""
keywords = ["Telegram", "Bot API", "自动推送", "通知"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

## 为什么用 Telegram 机器人做通知

服务器报警、定时任务结果、构建完成提醒，这些场景都需要一个稳定、跨平台的推送通道。Telegram 的 Bot API 免费、无需自建服务，消息能直接送到手机和桌面客户端，配置成本也很低。

本文从零走一遍完整流程：先拿到 Bot Token 和 Chat ID，用 `curl` 与 Python 发出第一条消息，再把它接入 GitHub Actions 和 `crontab` 实现自动推送，最后说明消息格式、限流和 Token 安全等容易踩的坑。读完可以直接搭一个属于自己的通知机器人。

官方链接：https://core.telegram.org/bots/api

## 准备工作：Bot Token 与 Chat ID

### 创建机器人并获取 Token

在 Telegram 里搜索 `@BotFather`，发送 `/newbot`，按提示设置机器人名称和用户名（用户名必须以 `bot` 结尾）。完成后 BotFather 会返回一串 Token，形如：

```text
123456789:AAExampleTokenExampleTokenExampleToken
```

这串 Token 就是调用 API 的凭证，等价于密码，不要发到公开仓库或聊天记录里。频道/群组里的其他用户不需要这个 Token，只有你的推送脚本需要。

### 获取 Chat ID

机器人只能给「和它发生过关系」的会话发消息。先给机器人发一条任意消息，然后调用 `getUpdates` 查看会话：

```bash
curl -sS "https://api.telegram.org/bot<你的Token>/getUpdates"
```

返回的 JSON 中，`message.chat.id` 就是 Chat ID。几种常见情况：

- 私聊：是你自己的用户 ID，通常为较小的正数。
- 群组/超级群：是负数，例如 `-1001234567890`。
- 频道：先把机器人设为管理员，再发一条消息，同样从 `getUpdates` 里取 `channel_post.chat.id`。

{{< alert "info" "取不到更新？" >}}
如果是发给群组或频道，先确认机器人已经被拉进该群或设为管理员。否则机器人看不到这个会话，`getUpdates` 里不会有对应的 `chat.id`。
{{< /alert >}}

## 发送第一条消息

### 用 curl 直接测试

`sendMessage` 是最常用的接口，`chat_id` 和 `text` 是必填参数：

```bash
curl -sS -X POST "https://api.telegram.org/bot<你的Token>/sendMessage" \
  -d chat_id="<你的ChatID>" \
  --data-urlencode "text=通知测试：构建已通过"
```

成功时返回 `"ok": true`，手机端会立刻收到消息。如果返回 `"ok": false`，`description` 字段会说明原因，比如 `chat not found`（Chat ID 不对或机器人不在会话里）或 `Unauthorized`（Token 错误）。

### 用 Python 封装成函数

实际使用中更推荐用脚本封装，方便复用和加日志。依赖只有 `requests`：

```bash
pip install requests
```

```python
import os
import sys
import requests

BOT_TOKEN = os.environ["TG_BOT_TOKEN"]
CHAT_ID = os.environ["TG_CHAT_ID"]


def send(text: str, parse_mode: str = "HTML") -> dict:
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    resp = requests.post(
        url,
        json={
            "chat_id": CHAT_ID,
            "text": text,
            "parse_mode": parse_mode,
            "link_preview_options": {"is_disabled": True},
        },
        timeout=10,
    )
    resp.raise_for_status()
    data = resp.json()
    if not data.get("ok"):
        raise RuntimeError(f"发送失败: {data.get('description')}")
    return data


if __name__ == "__main__":
    text = sys.argv[1] if len(sys.argv) > 1 else "默认通知：任务执行完成"
    send(text)
    print("已发送")
```

把 Token 和 Chat ID 放进环境变量再运行，避免硬编码：

```bash
export TG_BOT_TOKEN="123456789:AAExample..."
export TG_CHAT_ID="-1001234567890"
python3 notify.py "服务器磁盘使用率超过 90%"
```

## Telegram Bot API 使用方法

前面只用到 `sendMessage` 一个接口。Bot API 本身是一套基于 HTTPS 的 HTTP 接口，覆盖发消息、发文件、管理群组、处理回调等能力。下面按「请求格式、常用方法、发送消息、消息格式、文件与媒体、接收更新、编辑与删除」的顺序，梳理推送场景最常用到的部分。

### 请求格式与鉴权

所有请求共用统一的 URL 结构，Token 直接放在路径里：

```text
https://api.telegram.org/bot<token>/METHOD_NAME
```

例如验证 Token 是否有效：

```bash
curl -sS "https://api.telegram.org/bot<你的Token>/getMe"
```

- 支持 `GET` 和 `POST`，方法名不区分大小写。
- 参数有四种传法：URL 查询串、`application/x-www-form-urlencoded`、`application/json`（上传文件时除外）、`multipart/form-data`（上传文件用）。
- 请求体必须是 UTF-8。

响应是 JSON，关键字段固定：

| 字段 | 说明 |
| :--- | :--- |
| `ok` | 布尔值，`true` 表示成功 |
| `result` | 成功时的返回结果，结构随方法而变 |
| `description` | 失败时的可读错误信息 |
| `error_code` | 数字错误码，可能随版本变化 |
| `parameters` | 可选，含 `retry_after`、`migrate_to_chat_id` 等辅助信息 |

推送脚本判断是否成功，应该看 `ok`，而不是只看 HTTP 状态码。

### 常用方法

推送场景高频使用的方法如下：

| 方法 | 用途 |
| :--- | :--- |
| `getMe` | 验证 Token，返回机器人信息 |
| `sendMessage` | 发送文本消息，最核心 |
| `sendPhoto` / `sendDocument` / `sendMediaGroup` | 发送图片、文件、相册 |
| `editMessageText` | 编辑已发送的文本消息 |
| `deleteMessage` | 删除消息（48 小时内） |
| `getUpdates` / `setWebhook` | 接收用户消息与事件 |
| `getFile` | 获取文件下载信息 |
| `setMyCommands` | 设置机器人命令菜单 |

### 发送消息（sendMessage）参数要点

`chat_id` 和 `text` 是必填，其余按需：

```bash
curl -sS -X POST "https://api.telegram.org/bot<token>/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{
    "chat_id": "-1001234567890",
    "text": "<b>部署完成</b>：v1.2.3",
    "parse_mode": "HTML",
    "disable_notification": false,
    "link_preview_options": {"is_disabled": true}
  }'
```

常用可选参数：

- `parse_mode`：`HTML` 或 `MarkdownV2`，也可以用 `entities` 精确控制格式。
- `message_thread_id`：发到论坛群的具体话题。
- `disable_notification`：`true` 时静默发送，不响铃。
- `protect_content`：禁止转发和保存。
- `link_preview_options`：控制链接预览，`is_disabled` 可关闭预览。
- `reply_parameters` / `reply_markup`：引用回复、附加按钮或键盘。
- `allow_paid_broadcast`：付费突破广播频率限制（每条约 0.1 Star）。

### 消息格式

`parse_mode` 有两种推荐值：

- `HTML`：支持 `<b>`、`<i>`、`<u>`、`<s>`、`<code>`、`<pre>`、`<a href>`、`<blockquote>` 等；`<`、`>`、`&` 必须转义。
- `MarkdownV2`：支持粗体、斜体、下划线、删除线、剧透、代码块和链接，但 `_`、`*`、`[`、`]`、`(`、`)`、`~`、反引号、`>`、`#`、`+`、`-`、`=`、`|`、`{`、`}`、`.`、`!` 等字符都要转义，写起来更啰嗦。

需要复杂排版时，可以用 `entities` 数组直接指定实体，规避转义问题：

```json
{
  "chat_id": "-1001234567890",
  "text": "构建成功 v1.2.3",
  "entities": [
    {"type": "bold", "offset": 0, "length": 4}
  ]
}
```

`offset` 和 `length` 都以 UTF-16 编码单元计算，中文和 emoji 会与字符数不同，跨语言拼接时要留意。

### 发送文件与媒体

发送文件有三种方式：

1. `file_id`：文件已在 Telegram 服务器上时直接传 `file_id`，没有大小限制，但同一个 `file_id` 只对同一个机器人有效。
2. HTTP URL：传一个可公开访问的链接，由 Telegram 自行下载；图片上限 5 MB，其他文件 20 MB。
3. `multipart/form-data` 上传：图片上限 10 MB，其他文件 50 MB。

```bash
# 发送本地文件
curl -sS -X POST "https://api.telegram.org/bot<token>/sendDocument" \
  -F chat_id="-1001234567890" \
  -F document="@/path/to/report.pdf" \
  -F caption="每日报告"
```

发相册用 `sendMediaGroup`，一次 2 到 10 个媒体。下载用户发来的文件时，先调 `getFile` 拿到 `file_path`，再访问 `https://api.telegram.org/file/bot<token>/<file_path>`，单文件下载上限 20 MB。

### 接收更新：轮询与 Webhook

`getUpdates`（长轮询）和 `setWebhook` 是互斥的两种模式：

- `getUpdates`：适合本地开发和简单脚本。用 `offset` 确认已处理更新（下次传「最大 update_id + 1」），`timeout` 开启长轮询，`limit` 取 1 到 100。
- `setWebhook`：适合有公网 HTTPS 服务的生产环境。Telegram 会向你的 URL POST `Update`，支持用 `secret_token` 写入请求头 `X-Telegram-Bot-Api-Secret-Token` 来校验来源，还可用 `allowed_updates` 限定事件类型、用 `drop_pending_updates` 丢弃积压更新。

Webhook 端口仅支持 **443、80、88、8443**。未确认的更新最多保留 24 小时。查看当前 webhook 状态用 `getWebhookInfo`，切回轮询前先调用 `deleteWebhook`。

### 编辑与删除消息

- 同一聊天里频繁变化的状态（如「构建中」到「成功」），用 `editMessageText` 修改原消息，避免刷屏。
- `deleteMessage` 只能删除 48 小时内的消息；机器人通常只能删除自己发的消息，除非在群里拥有管理员权限。
- 编辑只针对文本、媒体说明或回复标记；带按钮的消息要用 `editMessageReplyMarkup` 单独更新键盘。

更完整的接口、类型与参数以官方文档为准：<https://core.telegram.org/bots/api>。

## 接入自动化触发

有了 `notify.py`，剩下的就是「在合适的时机调用它」。下面给出三种最常见的方式。

### GitHub Actions 定时推送

适合不需要自己维护服务器的场景。在仓库里新建 `.github/workflows/notify.yml`，把 Token 和 Chat ID 存到仓库的 Secrets：

```yaml
name: Telegram Notify

on:
  schedule:
    - cron: "0 1 * * *"   # 每天 UTC 01:00，即北京时间 09:00
  workflow_dispatch:

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Send message
        env:
          TG_BOT_TOKEN: ${{ secrets.TG_BOT_TOKEN }}
          TG_CHAT_ID: ${{ secrets.TG_CHAT_ID }}
        run: |
          curl -sS -X POST "https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage" \
            -d chat_id="${TG_CHAT_ID}" \
            --data-urlencode "text=$(date -u '+%Y-%m-%d %H:%M UTC') 定时任务运行成功"
```

注意 GitHub Actions 的 `cron` 使用 UTC 时间，比北京时间慢 8 小时，`0 1 * * *` 才对应早上 9 点。`workflow_dispatch` 让你可以在页面上手动点一次来验证配置。

### 服务器 crontab

自建服务器上把脚本放到固定路径，再用 `crontab -e` 追加一行即可：

```bash
# 每天 09:00 推送一次日报提醒
0 9 * * * /usr/bin/python3 /opt/scripts/notify.py "早上好，记得查看今日待办" >> /var/log/notify.log 2>&1
```

`crontab` 使用的是服务器本地时区，和上面 Actions 的 UTC 不同，配置前先 `date` 确认一下时区，避免推送时间错位。

### 在业务代码里主动推送

除了定时任务，更常见的是「事件触发」：部署成功、异常捕获、订单成交时调用一次。这时直接在业务代码里调用封装好的 `send()` 即可，注意把发送逻辑放在 `try/except` 里，通知失败不应该影响主流程：

```python
try:
    send("订单 20261207 已支付")
except Exception as exc:
    print(f"通知发送失败（已忽略）: {exc}")
```

## 常见坑与处理建议

### 消息格式与转义

`parse_mode` 支持 `HTML` 和 `MarkdownV2`。`HTML` 相对好写，但 `<`、`>`、`&` 必须转义，否则接口会报 `can't parse entities`：

```python
from html import escape

send(f"<b>告警</b>：阈值 <code>{escape('> 90%')}</code>")
```

`MarkdownV2` 需要转义的字符更多（`_`、`*`、`[`、`]`、`(`、`)`、`~`、反引号、`>`、`#`、`+`、`-`、`=`、`|`、`{`、`}`、`.`、`!`），如果不是必须，优先用 `HTML`。

### 消息长度与限流

单条消息上限是 4096 个字符，超长内容要自行切分后分多条发送。Telegram 对机器人有发送频率限制：对同一个聊天大约每秒 1 条，群组内约每分钟 20 条。突发大量消息会收到 `429 Too Many Requests`，返回体里的 `retry_after` 表示需要等待的秒数。

{{< alert "warning" "不要用通知刷屏" >}}
日志类内容不要逐行推送。把一次任务的输出聚合成一条摘要再发送，既省额度也更可读；遇到 429 时应按 `retry_after` 退避重试，而不是立刻重发。
{{< /alert >}}

### Token 安全

- Token 写入环境变量或 GitHub Secrets，不要提交到仓库。
- 一旦怀疑泄露，在 `@BotFather` 里用 `/revoke` 重新生成，旧 Token 立即失效。
- 只给机器人必要的权限，发通知的机器人不需要读取群成员、删除消息等管理能力。
- 如果日志里会打印请求，注意别把包含 Token 的完整 URL 落盘。
