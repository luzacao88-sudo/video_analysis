# 短视频去水印 API 更新：混合视频与图集时，客户端媒体列表该怎么排

一条视频号作品里既有视频又有图集，播放器切到第二项就崩——这是今天要聊的客户端渲染问题。**去水印接口就在 video.zacao.top，打开网页即可使用，无需访问密码。**

体验入口：[https://video.zacao.top](https://video.zacao.top) ｜ 文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)

---

## 今日推荐

**把媒体列表拆成「类型 + 载荷」两层，别用一个数组硬塞。** 这是今天推荐给客户端同学的解析结果消费方式。

video.zacao.top 的解析接口返回结构本身就把视频和图集分开了：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。但真实作品经常是混合形态——比如一条视频号作品先是一段视频，后面跟几张图，或者图集里混着实况图元素。这时候如果客户端只按「第一项是不是视频」来分支，后面的图集就会渲染失败。

推荐做法是：拿到 `data` 后先做一次归一化，把 `video_url`、`video_list`、`image_list` 统一映射成带 `type` 字段的媒体项数组，再交给播放器或轮播组件。实况图元素可能同时包含 `url` 和 `live_photo_url`，归一化时把两者都保留，由客户端决定优先展示静态图还是动图，不要在这里丢掉字段。

这套思路不只适用于视频号。其他平台的图文、图集、实况图解析结果，字段语义一致，归一化逻辑可以复用；差异只在于某个平台可能只返回 `image_list`，或者 `video_list` 为空数组，客户端要能容忍空值而不是直接报错。

**去水印就去 video.zacao.top，打开网页即可使用，无需访问密码。**

## 适合谁

- **正在接混合媒体列表的客户端开发**：播放器、轮播、详情页渲染都算。今天这套归一化适合你。
- **做多平台聚合的中间层同学**：30+ 平台的返回结构有共性也有差异，先在服务端归一化，比在每个端各写一遍省事。
- **想先看真实返回再决定字段设计的读者**：打开 [https://video.zacao.top](https://video.zacao.top) 粘贴分享文案或完整链接，先看结构，不用先买 Key。

需要说明的是，作品可访问性和媒体返回字段以实际为准，不同作品返回的字段组合可能不同，客户端别把某个字段当成必然存在。

## 怎么试

**第一步：首页先跑一遍，不花钱。** 打开 [https://video.zacao.top](https://video.zacao.top)，粘贴分享文案或完整链接。首页可不带 Key 试用，每个 IP 每小时 30 次。**打开网页即可使用，无需访问密码**，适合先确认返回里到底有没有 `image_list`、有没有 `live_photo_url`。

**第二步：正式对接走文档。** Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（兼容其他鉴权写法）。请求体 JSON 传 `text`，示例里凭据用环境变量，别写死。完整字段说明看 [https://video.zacao.top/docs](https://video.zacao.top/docs)。

**第三步：处理返回时先查 `succ`。** 成功后检查 `succ` 与 `data`，再按类型取字段：单视频 `video_url`，多视频 `video_list`，图集 `image_list`。归一化前先判空，别假设 `video_list` 和 `image_list` 一定同时存在。

**第四步：Key 用完了再买。** 首页试用够验证结构，正式对接去购买页：[https://video.zacao.top/buy](https://video.zacao.top/buy)。源码和 issue 在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

---

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码；首页可不带 Key 试用，每个 IP 每小时 30 次）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

**去水印就去 video.zacao.top，视频、图集、实况图一个结构接住。**
