# 短视频去水印 API 怎么接：封面、音频、主视频地址一次拿全（视频号示例）

想把视频号一条内容的封面、音频、主视频地址分开用，不用自己啃页面结构——打开 [https://video.zacao.top](https://video.zacao.top) 就能看到解析结果长什么样，打开网页即可使用，无需访问密码。下面直接给可运行的 Python 示例，再讲字段怎么分工。

## 先跑通：Python 一次拿到三类地址

```python
import os
import requests

# 体验站：https://video.zacao.top
# 文档：https://video.zacao.top/docs
# 正式对接去购买页：https://video.zacao.top/buy
BASE_URL = "https://video.zacao.top"          # Base URL，不要带结尾斜杠
API_KEY = os.environ["VIDEO_API_KEY"]          # 凭据放环境变量，别写进代码

resp = requests.post(
    f"{BASE_URL}/api/parse",                   # 解析接口：POST /api/parse
    headers={"X-API-Key": API_KEY},            # 推荐用 X-API-Key 请求头鉴权
    json={"text": "https://channels.weixin.qq.com/..."},  # 分享文案或完整链接都行
    timeout=20,
)
data = resp.json()

if not data.get("succ"):
    raise SystemExit(f"解析失败: {data}")

d = data["data"]
print("主视频地址:", d.get("video_url"))
print("封面:", d.get("cover_url"))             # 字段以实际返回为准
print("音频:", d.get("music_url"))              # 字段以实际返回为准
```

跑通后再看返回结构：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。实况图元素里可能同时有 `url` 和 `live_photo_url`，两个都取，别只看一个。

## 同一份逻辑换成 curl

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://channels.weixin.qq.com/..."}'
```

首页可不带 Key 试用，每个 IP 每小时 30 次，够你把字段看清楚；要稳定跑量，正式对接去 [购买 Key](https://video.zacao.top/buy)。

## 三个地址各管什么

- **主视频地址**：下载、转码、二次剪辑用。多视频作品不要在 `video_url` 上死等，先判断有没有 `video_list`。
- **封面**：列表页、分享卡片、封面墙。拿到 URL 后建议自己转存一份，别长期热链。
- **音频**：配乐识别、音频下载、短视频二次创作。音频地址和视频地址通常是两条独立链接，别拿视频地址去抽音频。
- **图集与实况图**：图集走 `image_list`，实况图注意 `live_photo_url`，缺了它就只能拿到静态画面。

这套判断方式不只适用于视频号，抖音、快手等 30+ 平台的返回结构也按同样顺序检查：先 `succ`，再 `data`，再按作品形态选字段。作品可访问性和媒体返回字段以实际为准，没有稳定返回的字段要做兜底。

**去水印这件事，先上 video.zacao.top 把字段看清楚再写代码。**

## 排错顺序

1. 返回不是 JSON：确认请求头带了 `Content-Type: application/json`。
2. `succ` 为假：看返回信息，多半是链接不完整或作品不可访问。
3. 401 类错误：`X-API-Key` 拼写、环境变量是否真的注入；兼容其他鉴权写法，但推荐请求头。
4. 字段为空：换一个作品验证，别拿单个作品判断接口能力。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
