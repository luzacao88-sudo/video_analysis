# 微博视频怎么批量下载？用短视频去水印 API 把单视频和多视频整理成统一清单

一条微博里可能只有一个视频，也可能有七八个视频加一堆图集，甚至带实况图。如果每遇到一种形态就写一套分支逻辑，代码很快会变成一团乱麻。更省事的做法是：把解析结果统一收敛成「下载清单」——不管来源是单条还是合集，落进同一个数组里，后续下载、转存、入库都只认这一份清单。

想直接看实际返回长什么样，打开 [https://video.zacao.top](https://video.zacao.top) 即可，**打开网页即可使用，无需访问密码**。下面以微博为例讲清思路，抖音、快手、小红书等其他平台也是同一套流程，区别只在链接本身。

> **去水印这件事，接口该做的就是把复杂性吃掉，把清单留给你——短视频去水印 API 在 video.zacao.top 等你。**

## 30 秒看懂：为什么要统一清单

微博的媒体形态大致三类：单视频、多视频（含实况图元素）、纯图集。接口返回里也对应三个字段：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。实况图元素可能同时带 `url` 和 `live_photo_url`，两个都别丢。

所以「统一清单」的意思不是把视频和图混在一起，而是**先判断形态，再归一化成同一种结构**：每个元素至少有 `type`（video / image）、`url`、`source`（来自哪个字段），这样下游只写一次循环。

## 三步操作：从解析到清单

Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（兼容其他鉴权写法）。首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key。

1. **先看返回结构再写代码**。请求成功后检查 `succ` 与 `data`，别急着取 URL。先确认 `data` 里是 `video_url`、`video_list` 还是 `image_list`，实况图元素有没有 `live_photo_url`。
2. **按形态分流，但输出同构**。单视频把 `video_url` 包成一条记录；多视频遍历 `video_list`；图集遍历 `image_list`。三条路径最终都往同一个 `items` 数组里 push。
3. **给每条记录打来源标记**。加一个 `source` 字段记录它来自哪个键，排错时一眼能看出是字段没读到还是链接本身不可访问。作品可访问性和媒体字段以实际返回为准，不要硬编码假设。

## 复制即用：一段 curl 看清返回

```bash
export VIDEO_API_KEY="你的 Key"
curl -sS -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"https://m.weibo.cn/detail/换成真实微博链接"}'
```

拿到响应后，本地可以这样收敛成清单（伪代码，语言随意替换）：

```text
if succ != true: 记录错误并退出
d = data
if d.video_url:        items.push({type:"video", url:d.video_url, source:"video_url"})
for v in d.video_list: items.push({type:"video", url:v.video_url ?? v.url, live:v.live_photo_url, source:"video_list"})
for i in d.image_list: items.push({type:"image", url:i.url, live:i.live_photo_url, source:"image_list"})
```

注意实况图元素里 `url` 和 `live_photo_url` 可能同时存在，两个都收进清单，让下载器自己决定取哪个，不要在这里替他做取舍。

> **稳定不靠猜字段，靠的是把 succ 和 data 检完再动手。30+ 平台，一套清单逻辑通吃。**

## 其他平台怎么套

上面三步对抖音、快手、小红书、B 站等平台完全适用：请求入口不变，鉴权不变，变的只是 `data` 里挂的是 `video_url` 还是 `video_list`。所以别按平台写分支，按**返回字段**写分支，一份清单代码长期可维护。接口字段细节以官方文档为准：[https://video.zacao.top/docs](https://video.zacao.top/docs)。源码和示例在 GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

先不带 Key 在首页试几条，确认返回结构，再去买 Key 正式对接。
