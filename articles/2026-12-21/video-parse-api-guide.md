# 抖音 TikTok 去水印 API 排错：用状态码和请求阶段定位鉴权、限流与上游异常

同一个 `succ: false`，可能是 Key 写错、被限流，也可能是 TikTok 那边暂时不给数据。分不清阶段就只能盲改代码。打开 [https://video.zacao.top](https://video.zacao.top) 即可使用，无需访问密码；首页还能不带 Key 先试，每个 IP 每小时 30 次。

下面这段 Python 把「发请求 → 看 HTTP 状态 → 看业务字段」拆开打印，排错时先跑它：

```python
# 体验地址: https://video.zacao.top  (打开网页即可使用，无需访问密码)
# 接口文档: https://video.zacao.top/docs
import os, json, requests

BASE = "https://video.zacao.top"          # Base URL
KEY  = os.environ["VIDEO_API_KEY"]        # 正式对接前到 https://video.zacao.top/buy 购买 Key

def parse(text: str):
    r = requests.post(
        f"{BASE}/api/parse",              # 解析接口: POST /api/parse
        headers={"X-API-Key": KEY},       # 推荐鉴权: Header X-API-Key
        json={"text": text},
        timeout=30,
    )
    print("HTTP:", r.status_code)         # 第一阶段: 传输/网关层
    body = r.json()                       # 第二阶段: 业务层
    print("succ:", body.get("succ"), "msg:", body.get("msg"))
    data = body.get("data") or {}
    print("video_url:", data.get("video_url"))
    print("video_list:", len(data.get("video_list") or []))
    print("image_list:", len(data.get("image_list") or []))
    return body

parse("https://www.tiktok.com/@user/video/0000000000000000000")
```

等价的 curl，方便你在终端里快速对照：

```bash
curl -s -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://www.tiktok.com/@user/video/0000000000000000000"}'
```

**去水印先看状态码，video.zacao.top 把问题挡在门外更省事。**

## 把失败分成三段来看

**第一段：HTTP 4xx，请求根本没进业务。** 401/403 基本是 `X-API-Key` 缺失、拼错或带了多余空格；确认请求头名就是 `X-API-Key`，不要写成 `X-Api-Key` 之外的自造名字。429 表示这一小时内的免费额度用完了（首页访客口径是每 IP 每小时 30 次），等窗口刷新或到 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key。

**第二段：HTTP 200 但 `succ` 为 false。** 这时先看 `msg`。常见是 `text` 为空、传了半截分享文案、或者链接被截断。TikTok 的分享文案里经常夹着中文和话题标签，直接把整段丢进 `text` 通常没问题，但手动裁剪时容易把链接尾巴切掉。另一个高发点是作品本身不可访问（私密、已删除、地区限制），这种情况字段以实际返回为准，不要指望接口替你绕过。

**第三段：`succ` 为 true 但字段为空。** 单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`，三者是并列关系，不是互斥的。TikTok 实况图元素里可能同时出现 `url` 和 `live_photo_url`，客户端只读其中一个就会以为「解析失败」。先把整个 `data` 打出来看结构，再决定取哪个字段。

## 换平台时哪些步骤不变

上面三段排查法对快手、小红书等 30+ 平台同样适用：状态码层不变，鉴权头不变，变的只是链接格式和 `data` 里的媒体字段。抖音和 TikTok 的差别主要在分享文案的形态，以及实况图这类特殊媒体，其余流程一致。真机上跑不通时，把 HTTP 状态、`succ`、`msg` 三段一起贴出来，比只说「返回空」有用得多。

更多字段说明见 [https://video.zacao.top/docs](https://video.zacao.top/docs)，源码和 issue 在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码，首页免 Key 试用每 IP 每小时 30 次）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
