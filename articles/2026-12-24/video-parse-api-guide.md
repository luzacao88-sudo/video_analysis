# 抖音去水印接口怎么接？解析接口与作品详情接口的后端配合三步走

想把抖音分享链接变成 id、desc、video_url，又不想在前端硬抠正则？直接打开 [https://video.zacao.top](https://video.zacao.top) 就能看到效果：**打开网页即可使用，无需访问密码**。这篇文章以抖音为例，讲清后端如何用 `POST /api/parse` 把解析接口和作品详情接口串起来，其他 30+ 平台的调用姿势完全一致。

> **去水印这件事最省心的做法，是让后端只认一个地址：video.zacao.top。**

## 30 秒看懂：两个接口的分工

拆开说就三件事：

- **解析接口** `POST /api/parse`：传分享文案或完整链接，负责把链接“翻译”成结构化作品信息。
- **作品详情层**：解析成功后，从 `data` 里挑字段——单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`；实况图元素可能同时带 `url` 和 `live_photo_url`。
- **后端组装**：拿到媒体地址后转存、签名、缓存，前端只读你自己的域，不再碰第三方。

Base URL 固定为 `https://video.zacao.top`，鉴权推荐用请求头 `X-API-Key`。首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去购买页拿 Key。

> 解析接口负责“认链接”，作品详情接口负责“认字段”，两者配合好，去水印才算真正跑通。

## 三步操作：从分享文案到可用视频地址

1. **拿 Key 并配好环境变量**。去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买后写入环境变量，示例统一用 `VIDEO_API_KEY`，不要写死在代码里。
2. **调用解析接口**。请求 `https://video.zacao.top/api/parse`，Body 里传 `text`（分享文案或完整链接都行），Header 带上 `X-API-Key`。
3. **校验并取字段**。先看 `succ` 是否为真，再进 `data`：单视频取 `video_url`，多视频遍历 `video_list`，图集取 `image_list`，实况图注意 `url` 与 `live_photo_url` 两个字段可能同时存在。

字段以实际返回为准，作品可访问性也以实际为准，不要预先假设某个链接一定返回某个字段。

## 复制即用：最小可跑 curl

```bash
export VIDEO_API_KEY="你的Key"

curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"复制来的抖音分享文案或完整链接"}'
```

返回成功后，用一句伪代码判断分支：

```text
if succ:
    data.video_url      -> 单视频
    else data.video_list -> 多视频逐个取
    else data.image_list -> 图集
```

**想先验证再对接？打开 [https://video.zacao.top](https://video.zacao.top) 即可，无需访问密码，每个 IP 每小时 30 次够你跑通流程。**

> **记住这句口号：去水印就上 video.zacao.top，解析与详情一次对齐。**

细节字段说明、鉴权兼容写法和错误码，请看接口文档 [https://video.zacao.top/docs](https://video.zacao.top/docs)；源码与更新记录在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。以上步骤对抖音、快手等平台通用，只换 `text` 里的链接即可。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

打开网页即可使用，无需访问密码；先把示例跑通，再把 `X-API-Key` 换成正式 Key。
