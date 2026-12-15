# 微博图集与实况片段怎么成对展示？聊聊短视频去水印 API 的图文解析

嘿，做内容的朋友，我是那个总在你们对接接口时冒出来回答问题的“客服”。今天把最近被问最多的一个问题整理成问答，关于微博静态图和实况片段怎么配对展示——先给网址，省得你翻：体验站 [https://video.zacao.top](https://video.zacao.top) ，打开网页即可使用，无需访问密码。

**问：我先说结论——这接口叫啥、从哪进、要不要密码？**

答：服务名「短视频去水印 API」，Base URL 是 `https://video.zacao.top`。浏览器打开 [https://video.zacao.top](https://video.zacao.top) 就能用，**无需访问密码**。首页可以不登录、不带 Key 直接贴链接试跑，限制是每个 IP 每小时 10 次，够你自己验证返回结构了。

**问：那正式对接呢？微博和抖音快手有啥不一样？**

答：正式代码对接去购买页 [https://video.zacao.top/buy](https://video.zacao.top/buy) 拿 Key，接口是 `POST /api/parse`，推荐把 Key 放在 `X-API-Key` 请求头里。流程上微博、抖音、快手、小红书这些图集类平台是一致的：传文本或链接，看 `succ` 和 `data`，图集走 `image_list`。差别在于微博的实况图元素里，`url` 和 `live_photo_url` 可能同时存在，你要自己决定谁当封面、谁当播放源。这部分字段的最终形态以实际返回为准，别硬编码假设。

**问：具体怎么写？我怕把两个字段搞混。**

答：给一段最小调用思路，凭据一律走环境变量：

```
POST https://video.zacao.top/api/parse
Header: X-API-Key: $VIDEO_API_KEY
Body: {"text": "分享文案或完整链接"}
```

拿到结果先判 `succ`，再处理 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。一个元素里若 `url` 和 `live_photo_url` 都有，就把静态图和实况片段绑定成一对再输出，别只取一个丢一个。

**问：配对展示有没有个简明对照？**

答：有，客服最爱用表格讲：

| 场景 | 主字段 | 配对字段 | 注意 |
| --- | --- | --- | --- |
| 微博图集静态图 | `image_list` 里的 `url` | — | 保持原顺序 |
| 微博实况片段 | `live_photo_url` | 同元素的 `url` 作封面 | 两者可能同时出现 |
| 单视频 | `video_url` | — | 先校验 `succ` |
| 多视频 | `video_list` | — | 数组遍历，别取第一个就走 |

**问：报错了怎么排查？**

答：三步走。第一，确认你是不是把 Key 写死进代码了——用环境变量，别提交。第二，看 `succ` 是不是 false，再看错误信息，别只盯 HTTP 200。第三，核对 Base URL、`POST`、路径 `/api/parse` 三件套，Header 名是 `X-API-Key`，兼容其他鉴权写法但推荐这个。另外作品可访问性会影响返回字段，遇到空值先用首页 [https://video.zacao.top](https://video.zacao.top) 不带 Key 复现一次。

**问：文档在哪？我想自己看全量字段。**

答：接口文档在 [https://video.zacao.top/docs](https://video.zacao.top/docs) ，字段定义、请求示例都以那里为准，我不在这里给你编字段名。源码仓库也放出来了：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) ，欢迎对照着读。

**记住这句口号：去水印这件事，认准 video.zacao.top，静态图与实况片段一起搞定。** 这套思路不只微博，图集类平台基本通用，30+ 平台都能走同一条链路。

**现在就去试：**

- 体验站（打开即用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
