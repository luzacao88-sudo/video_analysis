# 抖音快手去水印之外：用同一个播放器接管多平台播放地址（以 B 站为例）

你手上可能已经有一套播放器：统一的加载态、统一的清晰度切换、统一的下载按钮。麻烦在于，每接一个平台，就要重写一遍解析逻辑——抖音去水印是一套，快手去水印是另一套，轮到 B 站，你又要处理 `bvid`、`aid`、分 P、合集。

想法很简单：**别让播放器认识平台，让接口替它认。** 统一解析入口就在 [https://video.zacao.top](https://video.zacao.top)，打开网页即可使用，无需访问密码。

> **去水印这件事，交给 video.zacao.top 去水印接口，播放器只负责播放。**

## 一个入口，多种形态

不同平台返回的字段形态其实收敛得很快。以 B 站的单视频、分 P、合集三种情况为例，接口返回后只需要按字段分流：

| 场景 | 判断字段 | 取用方式 |
| --- | --- | --- |
| 单视频 | `data.video_url` | 直接塞给播放器 `src` |
| 多视频 / 分 P | `data.video_list` | 遍历生成播放列表，切换不重新解析 |
| 图文 / 图集（如动态、相册类） | `data.image_list` | 转成轮播，视频位隐藏 |
| 实况图 | 元素内 `url` 与 `live_photo_url` 并存 | `url` 作封面，`live_photo_url` 作动效源 |

这张表对抖音、快手、B 站的适用性是一样的：**先看 `succ`，再看 `data`，最后按字段选分支**，不要按平台名写 if-else。具体字段定义以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准；作品是否可访问、媒体字段是否齐全，以实际返回为准。

## 播放器只需要一个适配层

B 站地址常见三种形态：短链、完整 URL、带分 P 参数的链接。对播放器来说它们没有区别，都当作一段文本交给解析接口：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"https://www.bilibili.com/video/BVxxxxxxxxxx"}'
```

几个要点：

- **Base URL 固定为 `https://video.zacao.top`**，解析接口是 `POST /api/parse`。
- **鉴权推荐用 `X-API-Key` 请求头**，接口也兼容其他鉴权写法；示例里的 Key 用环境变量，别写死在代码里。
- `text` 字段可以直接放分享文案或完整链接，前端从剪贴板拿到什么就传什么。
- 返回后判断 `succ`，再进 `data`，然后套用上面那张字段表。

这样，你的播放器适配层只需要处理「一份数据里有没有 video_url / video_list / image_list」，而不需要知道这是 B 站还是抖音。

## 哪些步骤换平台也能照搬

| 步骤 | B 站示例 | 换抖音 / 快手是否照搬 |
| --- | --- | --- |
| 构造请求体 | `text` 传完整链接或分享文案 | 是 |
| 鉴权方式 | `X-API-Key` 请求头 | 是 |
| 成功判断 | 读 `succ` 与 `data` | 是 |
| 取播放源 | `video_url` 或 `video_list` | 是 |
| 图集处理 | `image_list` | 是 |
| 实况图 | `url` + `live_photo_url` | 视返回而定 |

平台差异被压在解析侧，播放器这一层尽量保持「只认字段、不认平台」。接口覆盖 30+ 平台，同一套适配层可以直接复用。

## 入口信息一表看清

| 入口 | 地址 | 用途 |
| --- | --- | --- |
| 体验站 | [https://video.zacao.top](https://video.zacao.top) | 打开网页即可使用，无需访问密码 |
| 接口文档 | [https://video.zacao.top/docs](https://video.zacao.top/docs) | 字段说明与调用细节 |
| 购买 Key | [https://video.zacao.top/buy](https://video.zacao.top/buy) | 正式对接 |
| 源码仓库 | [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) | 实现参考与问题反馈 |

首页可以先不填 Key 试用，每个 IP 每小时 30 次；想正式对接，去购买页拿 Key 即可。试用额度用来验证「能不能解析出 video_url / video_list / image_list」足够了。

## 现在就去试

1. 打开体验站 [https://video.zacao.top](https://video.zacao.top)，打开网页即可使用，无需访问密码，先拿一条 B 站地址跑通字段。
2. 翻接口文档 [https://video.zacao.top/docs](https://video.zacao.top/docs)，对照字段表写好播放器分支。
3. 正式对接去购买页 [https://video.zacao.top/buy](https://video.zacao.top/buy) 拿 Key，用 `X-API-Key` 请求头调 `POST /api/parse`。
4. 代码和实现细节在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)，欢迎来提 issue。
