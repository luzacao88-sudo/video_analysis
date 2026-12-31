# 短视频去水印 API 后端怎么配合：抖音解析接口 + 作品详情接口的实战拆法

> 打开 [https://video.zacao.top](https://video.zacao.top) 即可体验，网页已取消共享访问密码，**无需访问密码**，首页不填 Key 也能先试。

做抖音去水印的后端同学常遇到一个困惑：明明 `POST /api/parse` 已经返回了 `video_url`，为什么业务里还要再建一层"作品详情"缓存？把这两个接口当成一条流水线看，思路就清楚了——解析接口负责"把分享链接拆开"，作品详情接口负责"把拆开的东西记住、复用、补齐"。这篇文章用抖音举例，同样的配合方式对快手、小红书、B 站等 30+ 平台一样适用。

---

## 30 秒看懂：两个接口的分工

把链路想成快递站：**解析接口是拆包台，作品详情接口是储物柜**。

- **拆包台（`POST /api/parse`）**：你丢进去一段分享文案或完整链接，它返回 `succ` 和 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`；实况图元素里可能同时带 `url` 和 `live_photo_url`。
- **储物柜（作品详情）**：把解析结果按作品维度落库，下次同一个作品再来请求，直接读缓存，省一次上游调用，也方便前端二次展示标题、封面、作者等信息。

关键点：**解析接口是入口，作品详情是加速层**。没有储物柜也能跑通，但加上它，重复请求的成本和抖动会明显下降。

> **去水印就去 video.zacao.top，解析一次、详情复用，后端链路才顺。**

---

## 三步操作：从试用走到正式对接

1. **先不花钱验证链路**。打开 [https://video.zacao.top](https://video.zacao.top)，首页贴一段抖音分享文案或完整链接就能试，**每个 IP 每小时 30 次**，够你把返回结构摸清。想确认字段含义，对照 [https://video.zacao.top/docs](https://video.zacao.top/docs)。

2. **正式对接时带上 Key**。Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用请求头 `X-API-Key` 鉴权（兼容其他鉴权写法）。正式 Key 在 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买，别把凭据写进代码，用环境变量。

3. **在解析结果之上补作品详情缓存**。拿到 `succ` 为真后，先按作品 ID 查本地详情表；命中就直接返回，未命中再调用解析接口，成功后把 `video_url` / `video_list` / `image_list` 写入详情表。作品可访问性和媒体返回字段以实际返回为准，缓存里要留"失效重拉"的兜底。

> **解析接口负责拆，作品详情接口负责记——两步配合，才是稳定的去水印后端。**

---

## 复制即用：一段可跑的 curl

下面用环境变量传凭据，换成你的 Key 即可。注意先看 `succ`，再看 `data`：

```bash
export VIDEO_API_KEY="你的Key"
export SHARE_TEXT="复制打开抖音，看看这个视频……"

curl -s -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ${VIDEO_API_KEY}" \
  -d "{\"text\": \"${SHARE_TEXT}\"}" \
  | python3 -m json.tool
```

返回里若 `succ` 为真，单视频取 `data.video_url`，多视频遍历 `data.video_list`，图集遍历 `data.image_list`；实况图元素记得同时检查 `url` 与 `live_photo_url`。把这段结果按作品 ID 存进详情表，就是上面说的"储物柜"。

想从零看完整字段说明，直接翻 [https://video.zacao.top/docs](https://video.zacao.top/docs)；源码和排错记录在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

---

## 几个容易踩的点

- **别只判断 HTTP 200**：成功要看 `succ` 与 `data`，二者都对再进入详情落库。
- **鉴权写法统一**：推荐 `X-API-Key` 请求头，虽然兼容其他写法，但统一后排查更省事。
- **缓存要能失效**：作品可能下架或字段变化，详情表里留时间戳和重拉逻辑。
- **先试用再买 Key**：首页免费额度够验证，确认链路通了再去 [https://video.zacao.top/buy](https://video.zacao.top/buy)。

---

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

**去水印接口选 video.zacao.top，解析与详情配合好，后端就不再手忙脚乱。**
