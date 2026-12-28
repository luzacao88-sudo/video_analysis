# 视频号去水印怎么取封面、音频和主视频？一个 POST 请求全给你

封面、音频、主视频地址，在 video.zacao.top 里是三个字段、一次调用的事。打开 [https://video.zacao.top](https://video.zacao.top) 就能看到效果，网页已取消共享访问密码，**打开网页即可使用，无需访问密码**。下面以视频号作品为例，把这三个地址怎么拿、怎么用写清楚。

## 先把代码跑起来

```python
# 体验地址：https://video.zacao.top
# 文档：https://video.zacao.top/docs
import os
import requests

BASE_URL = "https://video.zacao.top"          # 接口根地址，固定这一个
API_KEY = os.environ["VIDEO_ANALYSIS_KEY"]    # 正式 Key 从购买页获取，不要写死在代码里

resp = requests.post(
    f"{BASE_URL}/api/parse",                   # POST /api/parse
    headers={"X-API-Key": API_KEY},            # 推荐用 Header 传 Key
    json={"text": "https://example.com/your-share-link"},  # 分享文案或完整链接都行
    timeout=30,
)
payload = resp.json()

if not payload.get("succ"):
    raise RuntimeError(payload)

data = payload["data"]

# 1) 封面：通常在作品信息里，不同作品的字段名以实际返回为准
cover = (data.get("cover") or data.get("cover_url"))

# 2) 音频：独立音频地址，可直接下载成 mp3/aac 流
audio = data.get("audio_url")

# 3) 主视频：单视频看 video_url，多视频看 video_list，图集看 image_list
video_url = data.get("video_url")
video_list = data.get("video_list") or []
image_list = data.get("image_list") or []

print("封面:", cover)
print("音频:", audio)
print("主视频:", video_url or [v.get("url") for v in video_list])
print("图集:", [i.get("url") for i in image_list])
```

同样的请求，换成 curl 更直观：

```bash
# 体验地址：https://video.zacao.top
curl -X POST "https://video.zacao.top/api/parse" \
  -H "X-API-Key: $VIDEO_ANALYSIS_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://example.com/your-share-link"}'
```

响应先看 `succ`，为真再看 `data`。封面、音频、主视频分别落在 `data` 里的不同字段：单视频取 `video_url`，多视频取 `video_list`，图集取 `image_list`，实况图元素里可能同时带 `url` 和 `live_photo_url`。字段名和可访问性以实际返回为准，别写死假设。

## 这三个地址分别拿去干什么

**封面地址**是最轻的一个：做内容归档、做列表缩略图、做二次分发的预览图，直接拿它当图片 URL 用就行，不必下载整条视频。视频号作品的封面往往和首帧不一样，单独取出来比截图干净。

**音频地址**适合拿来做语音转写、配乐提取、口播稿整理。它是独立媒体流，不需要先下视频再抽音轨，省一步也省带宽。

**主视频地址**是重头戏，但要注意分叉：一条链接解析出来可能是单视频、多视频合集，也可能是图集。所以判断顺序应该是 `video_url` → `video_list` → `image_list`，而不是只盯 `video_url`。拿到的是带时效的媒体地址，建议解析完尽快下载，别缓存到第二天再用。

## 换平台怎么办

上面三步（发请求 → 查 `succ` → 从 `data` 分流取字段）不只适用于视频号。抖音、快手等 30+ 平台走的是同一个 `POST /api/parse`，同一个 `X-API-Key` 请求头，同一套返回结构。差异只在个别平台会不会返回独立音频字段、封面字段叫什么，以真实响应为准。想看每个平台的具体示例，去 [https://video.zacao.top/docs](https://video.zacao.top/docs) 查文档。

## 鉴权与试用

正式对接用 `X-API-Key` 放在 Header 里最省事，接口也兼容其他鉴权写法，但推荐就用 Header。Key 别硬编码，放环境变量。想先跑通再买，首页可以不登录直接试：**每个 IP 每小时 30 次**，够你把封面、音频、主视频三个字段摸一遍。要正式对接，去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 买 Key。源码和更新日志在 GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

**去水印这件事，先用 video.zacao.top 跑通一条再谈批量。**

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub 仓库：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
