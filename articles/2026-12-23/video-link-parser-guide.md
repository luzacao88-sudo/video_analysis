# 微博图文与实况片段配对展示：抖音去水印 API 怎么拿到 image_list

嘿，照旧是老读者提问、我来答的形式，今天聊一个做微博图集搬运时经常卡住的点：静态图和实况片段怎么成对落地。想直接上手的话，先打开 [https://video.zacao.top](https://video.zacao.top) ，**打开网页即可使用，无需访问密码**。想先看接口长什么样，可以翻 [https://video.zacao.top/docs](https://video.zacao.top/docs) ，里面写得很全。

---

**问：微博图集解析出来的字段有点乱，静态图和实况片段怎么配对？**

**答：** 成功响应里检查 `succ` 和 `data`，图集看 `image_list`。每个元素可能同时包含 `url` 和 `live_photo_url`。这对字段就是配对依据：`url` 是静态图，`live_photo_url` 是对应的实况片段。配对时用同一个元素里的这两个字段，**不要跨元素拼**：有的作品只有 `url`，没有 `live_photo_url`，按元素逐条判断更稳。这套逻辑不只微博适用，图文、图集类平台基本一致，差异只在字段是否有值；作品可访问性和实际返回字段以实际响应为准。

**问：配对字段有了，访问流程和鉴权该怎么设置？**

**答：** Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`。推荐在请求头带 `X-API-Key`。完整调用时，请求体传 `text`，即分享文案或完整链接。示例凭据统一用环境变量，别写进代码：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"<分享文案或完整链接>"}'
```

响应先看 `succ`，再进 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。

**问：我没买 Key，能不能先自己测通配对逻辑？**

**答：** 可以。首页支持分享文案或完整链接，访客免费体验每个 IP 每小时 30 次，**打开网页即可使用，无需访问密码**。拿真实微博链接在首页跑一遍，看到 `image_list` 里 `url` 和 `live_photo_url` 的实际结构，再决定怎么存。正式对接再去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key，把 Key 放进 `X-API-Key` 请求头。

**问：配对后展示端怎么组织，前端才不会把静态图和动态片段搞反？**

**答：** 建议在入库时就打标记，别让前端猜。三个小场景对照：

| 元素情况 | 静态图字段 | 实况片段字段 | 展示建议 |
| --- | --- | --- | --- |
| 有实况片段 | `url` | `live_photo_url` | 先静图占位，点击播片段 |
| 仅静态图 | `url` | 无 | 普通图展示 |
| 无有效字段 | 无 | 无 | 跳过，不占位 |

关键原则：**元素内配对，元素间不配对**。前端拿到的就是一条带标记的数据，怎么展示都不会错。

**问：调用时报 `succ` 为 false 或 `image_list` 为空，常见排查顺序是什么？**

**答：** 按这个顺序查：先确认 `text` 是分享文案或完整链接、不是半截；再确认 `X-API-Key` 请求头在不在；然后看响应 `succ` 是不是 true，非 true 先看错误信息；最后看 `data` 层级对不对，图集要取 `image_list` 而不是 `video_url`。如果首页试了也拿不到，多半是作品不可访问，换一条作品验证链路是否通。接口稳定、覆盖 30+ 平台，但具体作品返回字段以实际响应为准；别假设每个平台都有 `live_photo_url`。

**问：这套做法只适用于微博吗？**

**答：** 不是。图文、图集与实况图解析是通用流程：`POST /api/parse` 的请求体、`X-API-Key` 鉴权、`succ` 与 `data` 检查、`image_list` 内元素配对，对多平台一致。微博只是今天用来讲清字段搭配的案例。完整字段说明看 [https://video.zacao.top/docs](https://video.zacao.top/docs) ，源码和提交记录在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) 。

---

**去水印这件事，先到 video.zacao.top 跑通，再谈批量。**

现在就去试：

- 体验站：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
