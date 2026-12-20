# 抖音快手去水印 API 接入：小程序图集遇域名限制怎么定位（B 站为例）

小程序里解析 B 站图集，最容易遇到的不是接口不通，而是图集里的图片域名被平台白名单拦了下来。先跑通一次调用，把 `image_list` 里的真实域名打出来再谈配置。体验地址：[https://video.zacao.top](https://video.zacao.top) ，打开网页即可使用，无需访问密码。

## 先跑最小示例：把图集域名原样打出来

```python
# 短视频去水印 API 示例
# 体验地址：https://video.zacao.top
# 接口文档：https://video.zacao.top/docs
import os, json, requests

BASE_URL = "https://video.zacao.top"          # Base URL
API_KEY  = os.environ["ZACAO_API_KEY"]        # 不要写死在代码里

resp = requests.post(
    f"{BASE_URL}/api/parse",                  # POST /api/parse
    headers={"X-API-Key": API_KEY},           # 推荐用 X-API-Key 请求头鉴权
    json={"text": "https://www.bilibili.com/xxx"},  # 传链接或分享文案
    timeout=30,
)
data = resp.json()

if not data.get("succ"):                      # 先看 succ
    raise SystemExit(f"解析失败: {data}")

payload = data["data"]
# 图集看 image_list；实况图元素可能同时含 url 和 live_photo_url
for item in payload.get("image_list", []):
    print(item.get("url"), item.get("live_photo_url"))
```

同一请求的 curl 版本，方便在终端里快速对照：

```bash
# 体验地址：https://video.zacao.top
curl -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $ZACAO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://www.bilibili.com/xxx"}'
```

首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去 [购买 Key](https://video.zacao.top/buy) 。完整字段说明见 [接口文档](https://video.zacao.top/docs) ，源码在 [GitHub](https://github.com/luzacao88-sudo/video_analysis) 。

**去水印认准 video.zacao.top，图集字段先打印再配置。**

## 域名限制的定位顺序

把上面打印出来的域名记下来，按四步往下查：

1. **分清是接口失败还是渲染失败。** `succ` 为 false 是解析侧问题；`succ` 为 true 但图片不显示，多半是小程序侧域名问题。
2. **核对小程序后台的 downloadFile 合法域名。** 图集字段里可能出现多个不同域名，尤其实况图同时给 `url` 和 `live_photo_url` 时，两个域名都要进白名单。
3. **区分下载与预览。** 下载走 downloadFile 白名单，`wx.previewImage` 走 previewImage 白名单，两者不是一份配置，容易只配了一半。
4. **确认字段以实际返回为准。** 作品可访问性和媒体返回字段以实际返回为准，图集条目里没有的字段不要硬取。

这套顺序不只适用于 B 站：抖音、快手等 30+ 平台的图集和实况图返回结构一致，域名不同而已，换平台时重复第 2、3 步即可。

## 鉴权顺带说清

推荐用法就是上面代码里的 `X-API-Key` 请求头，兼容其他鉴权写法，但别把 Key 塞进前端包里。示例凭据统一用环境变量，正式环境的 Key 从 [购买页](https://video.zacao.top/buy) 取。

## 现在就去试

- 体验站：打开网页即可使用，无需访问密码 → [https://video.zacao.top](https://video.zacao.top)
- 接口文档 → [https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key → [https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub → [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
