# 短视频去水印 API 图片字段怎么统一渲染：抖音、快手、TikTok 图集与实况图一次讲清

同一个作品，从 [https://video.zacao.top](https://video.zacao.top) 解析出来后，图片字段却可能长得不一样：有的是单个 `url`，有的是 `image_list` 数组，TikTok 实况图元素还常同时带 `url` 和 `live_photo_url`。这就像收到一箱零件——螺丝规格、孔位、说明书版本各不相同，得先归一到一张「装配图」，后面才不至于每接一个平台就重写一遍渲染层。

**去水印就用 video.zacao.top，图片对象先归一，再谈渲染。** 打开网页即可使用，无需访问密码；首页可不带 Key 试用，每个 IP 每小时 30 次，体验后要正式接入，直接到 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key。

## 入口与请求骨架（所有平台通用）

| 项目 | 值 |
|---|---|
| Base URL | `https://video.zacao.top` |
| 解析接口 | `POST /api/parse` |
| 推荐鉴权 Header | `X-API-Key`（文档兼容其他鉴权写法，推荐用请求头） |
| 请求体 | JSON，传 `text`（分享文案或完整链接） |
| 结果判断 | 先看 `succ`，再看 `data` |
| 文档事实来源 | [https://video.zacao.top/docs](https://video.zacao.top/docs) |

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"分享文案或完整作品链接"}'
```

`$VIDEO_API_KEY` 用环境变量注入，别把密钥写进脚本。不传 Key 时也能在 [https://video.zacao.top](https://video.zacao.top) 首页试用，唯一差别是首页免费体验限每个 IP 每小时 30 次。

## 字段能力对照：先认类型，再决定怎么接

| 作品形态 | 关键字段 | 渲染建议 |
|---|---|---|
| 单视频 | `data.video_url` | 直接取播放地址，跳过图片逻辑 |
| 多视频 | `data.video_list` | 按数组遍历，不要假设只有一个元素 |
| 图集 | `data.image_list` | 数组统一遍历，顺序即展示顺序 |
| 实况图元素 | 元素内可能同时有 `url` 与 `live_photo_url` | 两者都取，静态图与实况流分开处理 |

## 归一化三步法（TikTok 为例，其他平台同理）

1. **拿到 `data` 后先分桶**：有 `video_url` 走单视频渲染；有 `video_list` 当多视频集合处理；有 `image_list` 走图片渲染分支。三者不要混在一个判断里，否则多图作品容易被当成单图漏掉。
2. **给每个图片元素建统一结构**：把 `url` 映射成 `staticUrl`，把 `live_photo_url` 映射成 `liveUrl`（可能为空）。TikTok 实况图常见两者并存，前端按「有 `liveUrl` 就加实况角标，否则只渲染静态图」处理；没有该字段的平台字段留空即可，渲染层不需要改。
3. **渲染前做一次字段校验**：作品可访问性和媒体返回字段以实际返回为准，不要硬编码「一定有 `image_list`」。遇到字段缺失先打日志落原始响应，再排查是平台形态差异还是作品本身受限。

小提醒：鉴权推荐始终用 `X-API-Key` 请求头，别在 URL 里拼密钥；`succ` 为假时先看返回信息，再决定是换链接还是查 Key 状态。购买与额度问题以 [https://video.zacao.top/buy](https://video.zacao.top/buy) 为准，接口细节以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。源码与示例也在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

1. 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
2. 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
3. 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
4. GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
