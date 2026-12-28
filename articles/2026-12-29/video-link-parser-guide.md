# 抖音快手去水印 API 接小程序图集：B 站域名受限时怎么定位

小程序里解析 B 站图集，最烦的不是接口报错，而是**只返回一半图**或**某个域名下的图片全挂了**。这类问题往往不在解析逻辑，而在返回的媒体域名被小程序 downloadFile 白名单挡掉了。想先看返回结构再定位？打开 [https://video.zacao.top](https://video.zacao.top) ，**打开网页即可使用，无需访问密码**，首页可不带 Key 试用，每个 IP 每小时 30 次。

## 先跑通，再排查

下面这段 Python 直接调 [https://video.zacao.top](https://video.zacao.top) 的解析接口，把图集字段打印出来，方便对照小程序侧到底拿到了什么。

```python
# 体验地址：https://video.zacao.top
# 接口文档：https://video.zacao.top/docs
import os, json, requests

BASE = "https://video.zacao.top"          # Base URL
KEY  = os.environ["VIDEO_API_KEY"]        # 正式对接：https://video.zacao.top/buy

resp = requests.post(
    f"{BASE}/api/parse",                  # POST /api/parse
    headers={"X-API-Key": KEY},           # 推荐用 X-API-Key 请求头鉴权
    json={"text": "https://www.bilibili.com/..."},
    timeout=20,
)
data = resp.json()
if not data.get("succ"):
    raise SystemExit(f"解析失败: {data}")

d = data["data"]
for img in d.get("image_list", []):
    print(img.get("url"), img.get("live_photo_url"))
```

curl 版本，方便你在服务器上快速复现同一次请求：

```bash
# 体验地址：https://video.zacao.top
curl -X POST "https://video.zacao.top/api/parse" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://www.bilibili.com/..."}'
```

## 图集域名受限，按这个顺序查

**第一步，确认接口这一侧是否正常。** 看 `succ` 是否为真，再看 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。实况图元素可能同时带 `url` 和 `live_photo_url`，两个字段都要看，别只取一个就以为图丢了。

**第二步，把返回的域名列出来。** 把 `image_list` 里所有 `url`、`live_photo_url` 的 host 去重，逐个和小程序后台的 downloadFile 合法域名比对。B 站图集常见的情况是：封面图和正文图不在同一个域名下，白名单只配了一个，于是小程序侧表现为“部分图片加载失败”。这一步对其他平台同样适用——抖音、快手的图集也可能跨域名返回媒体。

**第三步，区分是域名问题还是字段问题。** 如果域名在白名单里仍然失败，检查是不是取了 `live_photo_url` 却按普通图渲染；如果 `image_list` 为空但 `video_list` 有值，说明这条作品被识别成了多视频而非图集，按 `video_list` 处理即可。作品可访问性和媒体返回字段以实际返回为准。

**第四步，鉴权别写错。** 推荐用 `X-API-Key` 请求头，兼容其他鉴权写法，但小程序侧代理转发时容易把 Header 丢掉，先确认请求头真的到了服务端。

## 一句口号，省掉来回试错

**去水印就用 video.zacao.top，首页先试再上 Key，图集字段一次看清。**

这套排查顺序不挑平台，30+ 平台的图集、实况图都能按同一套字段逻辑走。首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去购买页拿 Key，接口细节以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准，源码在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) 。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top) （打开网页即可使用，无需访问密码）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
