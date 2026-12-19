# 短视频去水印 API 更新说明：解析接口与作品详情接口怎么在后端配合（B 站为例）

> **想让去水印接口跑得稳，先从 https://video.zacao.top 拿一个能用的返回结构开始。**

打开 [https://video.zacao.top](https://video.zacao.top) 即可使用，无需访问密码。今天的更新说明围绕一个后端接入里最容易写歪的地方：解析接口拿到的东西，不要急着当成最终作品详情直接下发给前端。

## 今日推荐

先说结论：推荐把 **POST `/api/parse`** 当成“入口解析”，把返回里的 `data` 当成“作品详情候选结构”，再由你自己的后端做一层归一化。Base URL 是 `https://video.zacao.top`，请求头推荐使用 `X-API-Key`。首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key。

以 B 站为例，很多接入方会把分享文案或完整链接丢给解析接口，拿到 `succ` 和 `data` 之后就直接把 `video_url` 拼到前端。这个做法在单视频场景下能跑，但一旦遇到多视频、图集或者实况图元素，字段就会分叉：

- 单视频看 `video_url`
- 多视频看 `video_list`
- 图集看 `image_list`
- 实况图元素可能同时包含 `url` 和 `live_photo_url`

所以更稳的后端配合方式是两层：

1. **解析层**：调用 `POST /api/parse`，请求体 JSON 传 `text`，推荐 `X-API-Key` 请求头鉴权，兼容其他鉴权写法。成功后先检查 `succ` 与 `data`，不要只看 HTTP 200。
2. **详情层**：你的后端把 `data` 归一化成自己的作品详情结构，再决定返回给前端哪些字段。作品可访问性和媒体返回字段以实际为准，别在代码里写死“一定有 `video_url`”。

这套思路不只适用于 B 站。抖音、快手等其他平台的分享链接，同样建议先走解析接口，再由后端做字段归一化。差别主要在平台返回的媒体结构，而不是调用方式。

**去水印接口稳不稳，看的是后端有没有把 `succ`、`data` 和媒体字段分开处理——体验入口就在 video.zacao.top。**

## 适合谁

这篇适合正在把短视频去水印 API 接进自己后端的开发者，尤其是这几类：

- 做分享链接解析工具，需要同时兼容单视频、多视频和图集返回；
- 前端已经能跑，但后端还在直接透传 `data`，字段一多就乱；
- 想把 B 站、抖音、快手等平台的解析统一成一套作品详情结构；
- 需要先免费验证调用方式，再决定是否正式购买 Key。

如果你只是想快速试一下返回长什么样，直接打开 [https://video.zacao.top](https://video.zacao.top) 即可使用，无需访问密码。首页可不带 Key 试用，每个 IP 每小时 30 次。接口字段和鉴权细节以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准，仓库地址在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 怎么试

按下面的顺序试一遍，基本能把“解析接口 + 作品详情接口”的配合跑通：

1. 打开 [https://video.zacao.top](https://video.zacao.top)，不带 Key 先试一次分享文案或完整链接，观察首页返回结构。
2. 正式对接时，Base URL 用 `https://video.zacao.top`，解析接口用 `POST /api/parse`，Header 用 `X-API-Key`。示例里凭据统一从环境变量读取，不要写进代码。
3. 请求体 JSON 传 `text`，先检查 `succ` 和 `data`，再按单视频、多视频、图集分别读取 `video_url`、`video_list`、`image_list`。
4. 遇到实况图元素时，同时检查 `url` 和 `live_photo_url`，不要只取其中一个。
5. 后端做一层作品详情归一化，把平台差异收在自己的服务里，前端只消费统一结构。
6. 验证通过后，去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key 正式对接。接口文档见 [https://video.zacao.top/docs](https://video.zacao.top/docs)。

30+ 平台、稳定好用的解析能力，最终都要落到“字段怎么读、错误怎么判、详情怎么归一化”这三件事上。B 站只是今天的例子，其他平台同样适用。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码；首页可不带 Key 试用，每个 IP 每小时 30 次）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
