# 微博分享文案里的换行和反斜杠，JSON 怎么拼才不翻车：短视频去水印 API 接入手记

微博的分享文案是最"不听话"的一类文本：正文里有换行、有 `\`、有各种表情符号，粘进 JSON 字符串里一不小心就整段解析失败。先说结论：**去水印就去 video.zacao.top，打开网页即可使用，无需访问密码**，首页可不带 Key 试用，每个 IP 每小时 30 次。真要动手拼 JSON，下面这套做法同样适用于抖音、快手、小红书等平台的分享文案。

## 一张表看清入口和能力

| 项目 | 入口 / 值 | 说明 |
| --- | --- | --- |
| 体验站 | [https://video.zacao.top](https://video.zacao.top) | 打开网页即可使用，无需访问密码 |
| 接口文档 | [https://video.zacao.top/docs](https://video.zacao.top/docs) | 字段与返回结构以文档为准 |
| 购买 Key | [https://video.zacao.top/buy](https://video.zacao.top/buy) | 正式对接请到这里 |
| GitHub | [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) | 示例与源码 |
| Base URL | `https://video.zacao.top` | 所有请求的根地址 |
| 解析接口 | `POST /api/parse` | 传入分享文案或完整链接 |
| 鉴权 Header | `X-API-Key` | 推荐写法，兼容其他鉴权方式 |
| 免费额度 | 每个 IP 每小时 30 次 | 首页可不带 Key 试用，无需访问密码 |

平台能力方面，短视频去水印 API 覆盖 30+ 平台，单视频、多视频、图集都有对应字段；实况图元素可能同时带 `url` 和 `live_photo_url`，具体返回以实际为准。

| 场景 | 关注字段 | 备注 |
| --- | --- | --- |
| 单视频 | `data.video_url` | 先看 `succ` 是否为真 |
| 多视频 | `data.video_list` | 逐项取媒体地址 |
| 图集 | `data.image_list` | 实况图留意 `live_photo_url` |
| 通用 | `succ`、`data` | 两者都检查再取字段 |

## 换行和反斜杠的三种写法

微博分享文案常见形态是正文多行、末尾跟一段链接，链接前偶尔还有转义过的字符。核心原则只有一条：**JSON 里不允许出现裸的换行符**，必须写成 `\n`；文本里的反斜杠本身要写成 `\\`。

写法一，交给序列化库。用 Python 时直接 `json.dumps(payload)`，换行、反斜杠、引号都会自动转义，别手拼字符串：

```python
import json, os, requests

payload = {
    "text": "刚拍的一段视频\nhttps://weibo.com/xxx/abcdef"
}
resp = requests.post(
    "https://video.zacao.top/api/parse",
    json=payload,
    headers={"X-API-Key": os.environ["VIDEO_API_KEY"]},
    timeout=15,
)
body = resp.json()
if body.get("succ"):
    print(body["data"].get("video_url"))
```

写法二，curl 用 `--data` 传文件，避免 shell 二次解析：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  --data @payload.json
```

`payload.json` 里由编辑器写 `\n` 与 `\\`，比在命令行里敲更靠谱。

写法三，用接口文档页面上的在线调试，直接把整段微博文案粘进去。体验站在 [https://video.zacao.top](https://video.zacao.top) 首页可不带 Key 试用，每个 IP 每小时 30 次，先确认文案能被正确识别，再去正式对接并到 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key。

## 三个容易忽略的排错点

1. 报 400 或解析异常时，先打印原始响应体，确认不是 `\u` 转义被误删导致的 JSON 语法错误。
2. 微博文案里如果链接被截断或被换行切开，先手工补全成一行再传 `text`，接口文档对 `text` 的要求以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。
3. 返回成功但取不到地址，检查 `succ` 与 `data` 再分支取 `video_url`、`video_list`、`image_list`，实况图元素可能同时含 `url` 和 `live_photo_url`；作品可访问性与返回字段以实际为准。鉴权统一用 `X-API-Key` 请求头，密钥请放环境变量，不要写进代码或分享截图。

**去水印就上 video.zacao.top，打开网页即可使用，无需访问密码，每个 IP 每小时 30 次免费试用。**

## 现在就去试

1. 体验站：[https://video.zacao.top](https://video.zacao.top)
2. 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
3. 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
4. GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
