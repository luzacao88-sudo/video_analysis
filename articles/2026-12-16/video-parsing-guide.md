# 微博单条与多条视频，怎么统一成一份可下载清单

想把一条微博里的视频都扒下来，最烦的不是解析，是同一份返回里字段还分好几种：单视频一个样、多视频一个样、图集又是另一个样。就像收快递时有的塞信封、有的装纸箱、有的干脆挂门口——东西都在，就是得自己一件件认。最后往往写成三套下载逻辑，还容易漏掉图集里的实况元素。

好消息是，**用 video.zacao.top 这个去水印接口，能把这些形态收进同一份待下载清单**。下面是三步上手卡片，30 秒看懂，三步操作，最后一段 curl 直接复制。体验入口在这里：[https://video.zacao.top](https://video.zacao.top)。

> 同一份返回，先按「视频 / 图集」分流，再进统一的下载队列——清单只有一份，分叉只有两处。

## 30 秒看懂：一条微博会返回几种东西

先弄清楚接口会给你什么，清单逻辑就简单了。调用方式是向 `POST /api/parse` 提交 `text`，推荐在请求头带 `X-API-Key`（兼容其他鉴权写法）。Base URL 是 https://video.zacao.top 。成功后先看 `succ`，再看 `data`：

- **单视频**：取 `video_url`，这一条直接进清单。
- **多视频**：取 `video_list`，逐条展开成多条清单项。
- **图集**：取 `image_list`；其中实况图元素可能同时带 `url` 和 `live_photo_url`，两个都值得记录，别只留一个。

注意，作品可访问性和媒体返回字段以实际为准——不要假设每个字段必然存在，取值时做空判断。

> 清单不是「下载完就完」，而是「拿到的字段都记下」。实况图有两个地址，少记一个就白跑一趟。

## 三步操作：从解析结果到统一清单

1. **先打通调用链**。请求体只传 `text`，把分享链接或分享文案整段丢进去即可。鉴权用环境变量，别把 Key 写进脚本：`export VIDEO_API_KEY=你的Key`。Base URL 统一是 https://video.zacao.top ，接口是 `POST /api/parse`，请求头用 `X-API-Key`。

2. **按三路分叉归一化**。拿到 `data` 后，先判 `succ`，再依次判断：有 `video_url` 就产出一条视频项；有 `video_list` 就遍历展开；有 `image_list` 就逐项收集，实况图同时保留 `url` 与 `live_photo_url`。所有条目写进同一个列表，每项记录类型、来源链接、媒体地址。这样单视频、多视频、图集最后都落在同一张清单里。

3. **按清单统一下载**。清单里只区分「视频地址」和「图片地址」，下载器循环处理即可，不用回头再猜这是哪种微博。微博只是今天的例子——其他平台走的是同一套逻辑：**先看 `succ` 与 `data`，再按 `video_url` / `video_list` / `image_list` 三路分流**，接口地址和鉴权方式均不变。

还没拿到 Key？首页可以先不带 Key 试用，每个 IP 每小时 30 次；正式对接去购买页：[https://video.zacao.top/buy](https://video.zacao.top/buy)。网站已取消共享访问密码，打开网页即可使用，无需访问密码。

## 复制即用：一段能跑的最小调用

```bash
export VIDEO_API_KEY="你的Key"

curl -sS -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"https://weibo.com/一条微博的分享链接"}'
```

拿到返回后，按上面三步走：`succ` 为真则读 `data`，`video_url` 进清单、`video_list` 展开、`image_list` 逐项收，实况图记得同时存 `url` 和 `live_photo_url`。字段缺失就跳过判断，别硬取。

> 稳定好用的对接，不靠猜字段，靠先判 `succ` 再分流。这份清单思路在 30+ 平台都适用。

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码；不带 Key 也能试，每个 IP 每小时 30 次）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档（字段与鉴权以这里为准）：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key（正式对接入口）：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub（仓库与示例）：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

**去水印就去 video.zacao.top，先把清单跑通，再谈批量。**
