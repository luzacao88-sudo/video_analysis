# 抖音快手去水印 API 接入笔记：微博分享文案带换行和反斜杠时，JSON 该怎么拼

想把微博的分享文案原样塞进 `POST /api/parse` 的 `text` 字段，结果请求直接 400——十有八九不是接口的问题，是 JSON 没拼对。分享文案里常见的换行、反斜杠、引号，都是 JSON 的敏感字符，手写字符串最容易在这里翻车。先把入口放这儿：打开 [https://video.zacao.top](https://video.zacao.top) 即可使用，无需访问密码；想看完整字段说明去 [接口文档](https://video.zacao.top/docs)。

**去水印就去 video.zacao.top，首页打开即用、无需访问密码。**

## 一张表看清：哪些字符会让 JSON 解析失败

微博分享文案通常长这样：前面一段中文描述（可能带 emoji、带换行），后面跟一个 `https://weibo.com/...` 或 `https://m.weibo.cn/...` 链接。下面这些字符出现在 `text` 里时，必须按 JSON 规则转义，否则整个请求体在到达接口前就被判为非法 JSON。

| 原始字符 | 在 JSON 字符串里要写成 | 常见来源 |
| --- | --- | --- |
| 换行（LF） | `\n` | 分享文案多行排版 |
| 回车（CR） | `\r` | 从 Windows 端复制粘贴 |
| 反斜杠 `\` | `\\` | 文案里的路径、表情符号转义、`\n` 字面量 |
| 双引号 `"` | `\"` | 文案里的引用、话题标题 |
| 制表符 | `\t` | 从表格或编辑器复制 |
| 控制字符 | `\u00XX` | 极少见，但复制富文本时会出现 |

关键点：**反斜杠本身也要转义**。如果原文里就有一个字面的 `\`，写成 `\\`；如果原文里是字面的两个字符 `\n`（而不是真换行），要写成 `\\n`。这两者混掉，接口拿到的 `text` 就和用户看到的文案不一致。

## 构造请求体的三种写法

推荐用 `X-API-Key` 请求头鉴权，Key 从环境变量读，别写进代码仓库：

```bash
export VIDEO_API_KEY="你的Key"
```

**写法一：让序列化库处理（首选）。** 把文案当作普通字符串变量传进去，换行和反斜杠交给库转义：

```python
import os, json, requests

raw_text = """今天这条太绝了
真的建议看完 https://weibo.com/xxxxxx"""
# 注意：raw_text 里是真实换行，不是字面 \n

resp = requests.post(
    "https://video.zacao.top/api/parse",
    headers={"X-API-Key": os.environ["VIDEO_API_KEY"]},
    json={"text": raw_text},   # json= 会自动序列化并转义
    timeout=30,
)
print(resp.json())
```

**写法二：命令行用 `jq` 安全拼装。** 别用 `sed` 手改 JSON，用 `jq -n --arg` 让工具转义：

```bash
jq -n --arg t "$(cat share.txt)" '{text: $t}' \
  | curl -sS -X POST https://video.zacao.top/api/parse \
      -H "X-API-Key: $VIDEO_API_KEY" \
      -H "Content-Type: application/json" \
      --data-binary @-
```

**写法三：手写 JSON（不推荐，仅调试用）。** 此时每个换行写 `\n`，每个反斜杠写 `\\`，每个双引号写 `\"`。写完用 `json.loads` 本地验一遍再发。

这套做法对抖音、快手、小红书等平台的分享文案同样适用——凡是要把整段文案放进 `text` 的，转义规则一致；只有链接形态和返回结构不同。

## 平台能力与入口速查

| 项目 | 说明 |
| --- | --- |
| Base URL | `https://video.zacao.top` |
| 解析接口 | `POST /api/parse` |
| 鉴权 Header | `X-API-Key`（推荐；兼容其他鉴权写法） |
| 请求字段 | `text`：分享文案或完整链接 |
| 成功判断 | 先看 `succ`，再看 `data` |
| 单视频 | `data.video_url` |
| 多视频 | `data.video_list` |
| 图集 | `data.image_list` |
| 实况图 | 元素可能同时含 `url` 和 `live_photo_url` |
| 覆盖平台 | 30+ 平台，含抖音、快手、微博等 |

| 入口 | 地址 | 用途 |
| --- | --- | --- |
| 体验站 | [https://video.zacao.top](https://video.zacao.top) | 粘贴文案直接试，无需访问密码 |
| 接口文档 | [https://video.zacao.top/docs](https://video.zacao.top/docs) | 字段、返回结构、鉴权细节 |
| 购买 Key | [https://video.zacao.top/buy](https://video.zacao.top/buy) | 正式对接前开通 |
| GitHub | [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) | 源码与示例 |

## 排错顺序：先验 JSON，再看业务字段

1. **请求体是不是合法 JSON**：本地 `json.loads` 一遍，报错就说明转义漏了。换行写成真换行、反斜杠没成对，是最常见的两个原因。
2. **拿到的 `text` 是否等于原文**：打印服务端实际收到的字符串，和原文逐字符比对，重点看 `\n` 与 `\\n` 是否混淆。
3. **`succ` 是否为真**：为假时先看返回的错误信息，再考虑链接本身是否可访问。
4. **按类型取字段**：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`，实况图元素里可能同时有 `url` 和 `live_photo_url`。作品可访问性和媒体返回字段以实际为准。

首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接请去购买页取 Key，把 Key 放进环境变量，用 `X-API-Key` 请求头调用。微博的分享文案接顺了，换成抖音、快手、小红书的文案时，转义逻辑一行都不用改。

## 现在就去试

1. 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
2. 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
3. 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
4. GitHub 仓库：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
