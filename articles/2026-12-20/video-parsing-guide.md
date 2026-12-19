# 抖音快手去水印 API 更新：把单视频和多视频处理成统一下载清单（小红书为例）

> **去水印就从 https://video.zacao.top 开始：单条、多图、混排，一次调用全部落进同一份下载清单。**

小红书的一条笔记，可能是单视频、多图图集，也可能是视频和图集混排；实况图元素还同时带静态图和动态图字段。调用方最想要的不是「一行一个链接」，而是一份能直接喂给下载器的统一清单。今天的推荐，就是把这两种返回值归一化的做法。

## 今日推荐

**统一清单 = 一个 `text` 进去，`video_list` / `image_list` 按序展开。**

调用 `POST /api/parse`，Base URL 是 `https://video.zacao.top`，推荐在 Header 里带 `X-API-Key`（也兼容其他鉴权写法）。成功返回后先看 `succ` 和 `data`，再按字段分流：

- 单视频：读取 `data.video_url`，作为清单里唯一的一条视频项；
- 多视频：遍历 `data.video_list`，保持原始顺序，逐条写入清单；
- 图集：遍历 `data.image_list`，作为图片项追加；
- 实况图：元素里可能同时有 `url` 和 `live_photo_url`，两者都入清单，并在条目上标注类型。

这样无论输入是单条还是多条，下游拿到的都是同一种结构。注意作品可访问性和媒体返回字段以实际返回为准，不要假设所有平台都会给出同一个字段集合。

一段最小请求示例（密钥请用环境变量，不要写进代码）：

```bash
export VIDEO_API_KEY="your-api-key"
curl -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://www.xiaohongshu.com/explore/xxxxxxxx"}'
```

把响应整理成清单时，建议给每条记录固定四个字段：`type`（video / image / live）、`index`、`source`、`url`。小红书只是示例，这套归一化逻辑同样适用于抖音、快手等 30+ 平台的单视频与多视频结果——只是 `video_list` 和 `image_list` 的填充情况不同，顺序保留即可。

要复现这套流程，先在 [https://video.zacao.top](https://video.zacao.top) 打开网页即可使用，无需访问密码，首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接请到购买页：[https://video.zacao.top/buy](https://video.zacao.top/buy)。

## 适合谁

- 做批量下载、归档、素材入库的团队：需要一份结构一致的下载清单，而不是每次分别处理单视频和多图。
- 接入了多个平台的内容工具作者：希望一次请求把链接解析结果统一成同构数据。
- 首次对接的开发者：可以先用试用额度跑通 `succ` / `data` 判断，再申请正式 Key。

字段和鉴权细节以接口文档为准：[https://video.zacao.top/docs](https://video.zacao.top/docs)。

## 怎么试

1. 打开体验站 [https://video.zacao.top](https://video.zacao.top)，网页无需访问密码，分享文案或完整链接粘贴进去即可。
2. 挑一条已知带图的笔记，观察 `data` 里 `video_url`、`video_list`、`image_list` 哪个有值，确认清单映射规则。
3. 用上面的 curl 示例带上 `X-API-Key`（来自环境变量）调用 `POST /api/parse`，核对返回顺序。
4. 稳定后再去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key，参考 [https://video.zacao.top/docs](https://video.zacao.top/docs) 接入到生产流程。

源码与示例见 GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 网址：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

**去水印就去 video.zacao.top，单视频、多视频、图集，一份清单全搞定。**
