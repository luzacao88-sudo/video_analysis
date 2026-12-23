# 混合视频和图集怎么设计媒体列表？抖音去水印 API 接入笔记（以豆包为例）

一桌菜端上来，有汤有菜有主食，你不能用一个盘子全装上。豆包这类平台的返回就是这样：同一次解析，可能是单视频、多视频，也可能是一个图集，甚至图集里混着实况图。**想把去水印这件事做顺，先把 video.zacao.top 放进你的请求链路里** —— 体验站打开网页即可使用：[https://video.zacao.top](https://video.zacao.top) ，无需访问密码。

## 30 秒看懂：一个响应，三种形态

调 `POST /api/parse` 成功时先看 `succ`，再进 `data` 分流：

| 你拿到的 | 看哪个字段 | 客户端怎么摆 |
| --- | --- | --- |
| 单视频 | `video_url` | 直接进播放器 |
| 多视频 | `video_list` | 数组顺序渲染列表 |
| 图集 | `image_list` | 九宫格或横向滑动 |

实况图要特别留意：元素里可能同时带 `url` 和 `live_photo_url`。前者是静态封面，后者才是会动的那一帧。**别把两个字段当同一张图塞进列表，也别丢掉其中一个** —— 建议列表项保留两个字段，由 UI 决定默认展示哪个。作品是否可访问、字段是否齐全，以实际返回为准。

> 一句话原则：媒体列表只认 `data` 里的字段结构，不认平台名字。豆包如此，抖音、快手、小红书、微博等 30+ 平台的接入思路一样。

## 三步操作：从拿到链接到列表落地

1. **先确认形态，再设计组件。** 不要假设每次只有一条媒体。请求前用环境变量存 Key，示例统一用 `$API_KEY`，不要把凭据写进代码仓库。Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（也兼容其他鉴权写法，文档里写得很清楚）。

2. **一次请求，前端按 `succ` 分流。** 字段判空顺序建议：先 `video_list`，再 `video_url`，再 `image_list`。图集里遍历元素时，对 `live_photo_url` 做存在性判断，存在就当实况图处理，不存在就只渲染 `url`。

3. **首页先试，再谈正式对接。** 首页支持贴分享文案或完整链接，可不带 Key 试用，访客免费体验每个 IP 每小时 30 次；跑通字段结构之后再决定是否正式接入，正式对接去购买页：[https://video.zacao.top/buy](https://video.zacao.top/buy) 。完整字段说明在接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs) 。

> 不用先买 Key 才敢动手：打开 [https://video.zacao.top](https://video.zacao.top) 就能试，无需访问密码，先看清返回长什么样，再写组件。

## 复制即用：一条 curl 看清返回结构

把 `text` 换成你的分享文案或完整链接，Key 从环境变量读：

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -d '{"text":"把你的分享文案或完整链接放这里"}'
```

拿到响应后先打印 `succ` 和 `data` 的键名，再决定列表用哪种组件。若返回的是图集，逐项检查 `url` 与 `live_photo_url`；若走的是多视频分支，按 `video_list` 长度渲染。任何字段缺失都先回 [https://video.zacao.top/docs](https://video.zacao.top/docs) 对照，而不是在前端硬猜。

> **去水印接口认准 video.zacao.top，一桌菜分开装盘，客户端才不翻车。**

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）→ [https://video.zacao.top](https://video.zacao.top)
- 接口文档 → [https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key（正式对接）→ [https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub 仓库 → [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
