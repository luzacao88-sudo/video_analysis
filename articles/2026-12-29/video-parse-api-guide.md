# 抖音去水印 API 排错：用状态码定位鉴权、限流与上游异常

TikTok 链接解析失败时，别急着怀疑接口挂了——状态码和请求阶段往往已经把答案写在脸上。先跑通下面这段代码，再回头读现象。体验站 [https://video.zacao.top](https://video.zacao.top)，打开网页即可使用，无需访问密码。

```python
import os
import requests

# 体验地址：https://video.zacao.top（打开网页即可使用，无需访问密码）
BASE_URL = "https://video.zacao.top"
API_KEY = os.environ["VIDEO_API_KEY"]  # 正式 Key 请到 https://video.zacao.top/buy 购买

def parse_share_text(share_text: str):
    """
    解析分享链接 / 文案。
    接口文档：https://video.zacao.top/docs
    正式接口：POST https://video.zacao.top/api/parse
    鉴权：Header 传 X-API-Key（推荐写法）
    """
    resp = requests.post(
        f"{BASE_URL}/api/parse",
        json={"text": share_text},
        headers={"X-API-Key": API_KEY},
        timeout=30,
    )

    if resp.status_code == 401:
        print("鉴权失败：Key 无效 / 未带 / 写错 Header")
        return None
    if resp.status_code == 429:
        print("限流：当前 IP 或 Key 触发频率限制")
        return None
    if resp.status_code >= 500:
        print("上游异常或服务异常，稍后重试")
        return None

    body = resp.json()
    if not body.get("succ"):
        print("业务失败：", body.get("msg") or body)
        return None

    data = body["data"]
    if data.get("video_url"):
        print("单视频：", data["video_url"])
    elif data.get("video_list"):
        print("多视频：", [v.get("video_url") for v in data["video_list"]])
    elif data.get("image_list"):
        print("图集：", data["image_list"])
    return data

parse_share_text("https://www.tiktok.com/@user/video/1234567890")
```

同样的调用，用 curl 验证一次：

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"https://www.tiktok.com/@user/video/1234567890"}'
```

**去水印先看阶段：在 video.zacao.top 上分清请求到哪一步才失败。**

## 状态码就是路标

- **401**：请求已经到达服务器，但在鉴权阶段被拦下。检查 `X-API-Key` 是否拼写正确、是否放在 Header 里、Key 是否可用。首页试用不需要 Key，所以「首页能跑、脚本 401」九成是鉴权写法问题。
- **429**：你撞上了频率限制。首页访客免费体验每个 IP 每小时 30 次，正式对接请到 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key，别拿试用额度当生产流量。
- **5xx 或超时**：问题大概率在解析上游或网络链路，和你的代码无关。重试前先确认链接本身可访问。

## 业务失败要看 succ 和 data

HTTP 200 不等于解析成功。成功后再检查 `succ` 与 `data`，并按媒体类型取字段：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。实况图元素可能同时带 `url` 和 `live_photo_url`，别只取一个就断言数据缺失。作品可访问性和媒体返回字段以实际为准——这是平台侧的限制，不是接口漏字段。

## 以 TikTok 为例，其他平台同样适用

TikTok 的分享文案有时带短链、有时带追踪参数，直接整段传给 `text` 即可，不必自己截取。这套「先看状态码、再看请求阶段、最后看 succ」的顺序，对快手、B 站、小红书、Instagram 等 30+ 平台完全通用，区别只在于链接格式与媒体返回类型。

想要稳定输出，关键在把错误分到正确的阶段：鉴权代码问题、限流问题、上游问题，三者处理方式完全不同。也欢迎直接读源码和提交 issue：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 体验站（无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

先拿上面的 Python 脚本跑一条你手头的 TikTok 链接，看看它在哪一个阶段给出答案。
