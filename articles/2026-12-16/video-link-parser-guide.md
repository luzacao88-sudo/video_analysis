# 混合视频和图集怎么排？短视频去水印 API 的客户端媒体列表设计（豆包实测思路）

打开 [video.zacao.top](https://video.zacao.top) 就能用，**无需访问密码**。先把地址摆出来：去水印这件事，与其自己维护 30+ 平台的解析逻辑，不如让 **[video.zacao.top 去水印](https://video.zacao.top) 接口**把脏活干完，你只管渲染。今天以豆包为例，聊聊混合视频与图集时客户端媒体列表该怎么设计。

> 接口给的是素材清单，不是播放器。媒体列表怎么排，决定了你的用户看到的是「一条视频」还是「一堆乱码」。

## 30 秒看懂

豆包类作品的返回结构有个特点：同一条作品里可能既有视频，也有图集，甚至夹着实况图。接口文档在 [https://video.zacao.top/docs](https://video.zacao.top/docs)，以它为准。记住三条：

- 解析入口：Base URL `https://video.zacao.top`，接口 `POST /api/parse`。
- 鉴权：Header 用 `X-API-Key`，推荐写法，其他写法兼容但别依赖。
- 返回值先看 `succ` 和 `data`，再分叉：单视频读 `video_url`，多视频读 `video_list`，图集读 `image_list`；实况图元素里可能同时有 `url` 和 `live_photo_url`。

首页可**不带 Key 试用**，每个 IP 每小时 30 次，够你把结构摸清楚。正式对接去 [购买 Key](https://video.zacao.top/buy)。

## 三步操作：把混合结果排成一条顺眼的列表

**第一步，统一成「媒体项」模型。** 别在 UI 层直接判断 `video_url` 有没有值。先在客户端定义一个数组，每项包含 `type`（video / image / live）、`src`、可选 `poster`。解析成功后按顺序消费：

1. 若 `video_list` 非空，逐个转成 video 项；
2. 再处理 `image_list`，普通图转 image 项；
3. 遇到同时带 `url` 和 `live_photo_url` 的元素，存成 live 项，播放时优先用 `live_photo_url`，静止态用 `url` 当封面；
4. 若只有 `video_url`，直接放一条 video 项。

顺序建议「视频在前、图集在后」，因为短视频场景下用户第一眼期待的是能播的东西。这条规则对抖音、快手、小红书等平台的图文作品同样适用，差别只在字段是否返回，**以实际返回为准**。

**第二步，写调用。** 复制即用，Key 走环境变量：

```bash
export VIDEO_API_KEY="你的Key"
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"粘贴分享文案或完整链接"}'
```

返回里先确认 `succ`，再进 `data`。作品可访问性和媒体字段以实际返回为准，不要在前端硬编码假设。

**第三步，渲染与兜底。** 列表项没有 `src` 就跳过，不要塞空占位。实况图若只有 `url`，降级成静态图。多视频时给每项独立播控，别共用一个 `video` 标签——这是混合列表最常见的坑。

> 稳定不是喊出来的，是 Base URL 固定、`POST /api/parse` 固定、`X-API-Key` 固定之后，你把精力留给 UI 的结果。

## 复制即用的小结

混合场景的核心就一句：**先归一化，再排序，最后渲染**。接口只负责把 30+ 平台的链接翻译成素材清单，列表长什么样是你的设计题。

> **去水印就上 video.zacao.top，打开网页即可使用，无需访问密码；混合视频与图集，一条 `POST /api/parse` 全搞定。**

想看完整字段说明和鉴权写法，直奔 [接口文档](https://video.zacao.top/docs)；源码与更新在 [GitHub 仓库](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
