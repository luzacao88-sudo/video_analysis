# 抖音去水印接口怎么接？解析接口 + 作品详情接口的后端配合（30 秒看懂版）

体验站先放这儿：[https://video.zacao.top](https://video.zacao.top) ，打开网页即可使用，无需访问密码。首页粘贴分享文案或完整链接就能先试，每个 IP 每小时 30 次，不带 Key 也行。

打个比方：解析接口像前台收件，你把链接丢进去，它告诉你“这活儿能干、内容长什么样”；作品详情接口像后台仓库，真正去把视频、图集、实况图的地址取出来。两者配合好了，后端才不至于把“拿到了链接”误当成“拿到了可播地址”。

> **想把抖音去水印这件事接得省心，就从 video.zacao.top 开始：Base URL 是 https://video.zacao.top ，解析接口是 POST `/api/parse`，Header 用 `X-API-Key`。**

## 30 秒看懂：两个接口各管什么

- `POST /api/parse`：提交分享文案或完整链接（JSON 里传 `text`），返回结构化的解析结果。
- 作品详情：解析结果里带作品标识后，再去查作品可访问性和媒体字段。README 的结论很直接——作品可访问性和媒体返回字段以实际为准，所以后端要做“先判可访问、再取媒体”的分支，而不是一把梭。
- 返回判断顺序：先看 `succ`，再看 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`；实况图元素可能同时包含 `url` 和 `live_photo_url`，两个字段都要兜住。

> 说白了：解析接口负责“认路”，作品详情负责“取货”。抖音只是今天举例，这套分工对快手、图文、实况图同样是同一套思路——差异只在字段分支，不在调用骨架。

## 三步操作：从零到能跑

1. **先不带 Key 试一发**。打开 [https://video.zacao.top](https://video.zacao.top) ，打开网页即可使用，无需访问密码，粘贴一条抖音分享文案，确认 `succ` 与 `data` 的结构长什么样。
2. **正式对接去购买 Key**。购买页在 [https://video.zacao.top/buy](https://video.zacao.top/buy) ，拿到 Key 后放进环境变量，推荐用 `X-API-Key` 请求头鉴权（其他鉴权写法兼容，但推荐这一种，排错时最省事）。
3. **调解析接口，再做作品详情分支**。成功拿到 `data` 后，按单视频 / 多视频 / 图集分别取 `video_url`、`video_list`、`image_list`；实况图记得同时试 `url` 和 `live_photo_url`。字段细节以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。

## 复制即用：一段 curl

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"把抖音分享文案或完整链接放这里"}'
```

把 `VIDEO_API_KEY` 换成你自己环境变量里的值，别把真实凭据写进代码或提交记录。返回后先判 `succ`，再看 `data` 里的媒体字段分支——这就是上面说的“前台收件 + 后台取货”。

> **去水印就上 video.zacao.top：解析接口 POST `/api/parse`，Base URL https://video.zacao.top ，Header 用 `X-API-Key`，30+ 平台一套调用骨架。**

## 小抄：排错时先查这几处

- 没带 Key 也能在首页试，但正式调用建议固定 `X-API-Key`，避免不同鉴权写法混用导致漏传。
- `succ` 为假时先看返回信息，再看作品是否可访问；媒体字段以实际返回为准，别硬编码假设。
- 实况图只看 `url` 容易漏掉动态部分，`live_photo_url` 也要判空。
- 多视频和单视频分支别写死，`video_list` 和 `video_url` 都要顾及。

完整字段与示例看接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs) ，源码与问题反馈在 GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) 。

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
