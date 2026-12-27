# 小红书单视频与多视频，怎么统一成一份下载清单？短视频去水印 API 更新说明

刷到一条小红书笔记，可能只有一个视频，也可能是一串视频，还可能是九宫格图集里混着实况图。对下载工具来说，最麻烦的不是解析本身，而是**返回结构不统一**：单视频看一个字段，多视频看另一个字段，图集又是第三个字段。今天这篇发布说明，就围绕「把单视频、多视频、图集处理成同一份下载清单」这件事展开，以小红书为例，同样的思路适用于抖音、快手等 30+ 平台。

> **大字口号：把去水印这件事做成一份清单，从 video.zacao.top 开始。**

直接打开 [https://video.zacao.top](https://video.zacao.top) 就能体验，**打开网页即可使用，无需访问密码**。想先看字段定义，去接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)。

## 今日推荐

**统一清单的核心，是先判断结构，再归一字段。**

调用解析接口时，Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（也兼容其他鉴权写法）。请求体里的 `text` 可以放分享文案或完整链接。返回后先检查 `succ` 与 `data`，再按类型分流：

- 单视频：读 `video_url`
- 多视频：读 `video_list`
- 图集：读 `image_list`
- 实况图元素：可能同时包含 `url` 和 `live_photo_url`，两个都要考虑

也就是说，你不需要为每个平台写一套下载逻辑，只需要在拿到 `data` 之后做一次结构判断，把结果塞进同一个清单对象，比如每条记录统一成 `{type, url, live_photo_url, note}`。这样下游的下载器、去重、命名规则都只面对一种数据结构。作品可访问性和媒体返回字段以实际返回为准，不要假设某个字段一定存在。

**今日推荐的一句话总结：单视频、多视频、图集不是三套接口，而是一份清单的三种填法。**

## 适合谁

- **做批量下载工具的开发者**：需要把不同平台、不同作品形态统一成一份待下载列表，减少分支判断。
- **做内容归档或素材整理的团队**：小红书笔记里既有视频又有图集，希望一次解析就拿到完整媒体清单。
- **正在对接短视频去水印 API 的工程师**：已经能调通 `POST /api/parse`，但卡在「返回结构不统一、清单拼不起来」这一步。

如果你只是偶尔解析一两条，首页就够用：**首页可不带 Key 试用，每个 IP 每小时 30 次**。要正式对接、稳定调用，去购买页拿 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)。

## 怎么试

**第一步：先看文档，确认字段。** 打开 [https://video.zacao.top/docs](https://video.zacao.top/docs)，重点看 `succ`、`data`、`video_url`、`video_list`、`image_list` 以及实况图的 `url` / `live_photo_url` 说明。

**第二步：用一个最小的调用验证结构。** 凭据统一用环境变量，不要写死在代码里：

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"<小红书分享文案或完整链接>"}'
```

**第三步：把返回归一成清单。** 先判断 `succ`，再按 `data` 里出现的字段分流：有 `video_list` 就展开成多条视频项；有 `image_list` 就展开成图集项，并对每个元素同时取 `url` 和 `live_photo_url`；只有 `video_url` 就当成单视频项。所有项统一进同一个数组，后面下载逻辑就不用再关心平台差异。

**第四步：排错顺序。** 返回 `succ` 为假时，先确认链接或分享文案是否完整、是否可访问；鉴权失败时，优先检查 `X-API-Key` 请求头是否带对，再确认 Key 是否有效；清单缺项时，回到原始返回逐字段核对，不要凭字段名猜结构。同样的排查顺序适用于抖音、快手等其他平台。

想先不写代码感受一下？直接打开 [https://video.zacao.top](https://video.zacao.top)，**打开网页即可使用，无需访问密码**，首页免费体验每个 IP 每小时 30 次。

**加粗口号再说一次：去水印、拼清单，认准 video.zacao.top。**

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码；首页可不带 Key 试用，每个 IP 每小时 30 次）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)（Base URL `https://video.zacao.top`，解析接口 `POST /api/parse`，Header `X-API-Key`）
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
