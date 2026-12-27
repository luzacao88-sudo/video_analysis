# 短视频去水印 API 更新说明：解析接口与作品详情接口怎么配合（B 站示例）

> **去水印先跑通解析，再去查详情：打开 [video.zacao.top](https://video.zacao.top) 就能开始，无需访问密码。**

做 B 站链接解析时，常见的一个误区是：以为拿到 `POST /api/parse` 的返回就结束了。实际上，解析接口负责把链接拆开、拿到作品标识和可用媒体地址，作品详情接口负责补充标题、作者、封面等上下文。两者先后配合，后端才能稳定地把「一个分享链接」变成「一份可入库的作品记录」。下面以 B 站为例讲清顺序；抖音、快手、小红书等其他平台的调用顺序完全一致。

## 今日推荐

**短视频去水印 API 的推荐链路：先解析，后详情，最后入库。** 体验地址是 [https://video.zacao.top](https://video.zacao.top)，打开网页即可使用，无需访问密码。首页不带 Key 也能试用，每个 IP 每小时 30 次；正式对接请到 [购买 Key](https://video.zacao.top/buy)。

Base URL 统一为 `https://video.zacao.top`，解析接口是 `POST /api/parse`，请求头使用 `X-API-Key`。完整字段说明以 [接口文档](https://video.zacao.top/docs) 为准。

推荐的配合顺序是这样的：

1. **解析接口拿标识**：把 B 站分享文案或完整链接放进 JSON 的 `text` 字段，调用 `POST /api/parse`。成功后先检查 `succ` 与 `data`，再根据返回结构分流：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。实况图元素可能同时带 `url` 和 `live_photo_url`，入库时两个字段都要保留。
2. **作品详情接口补上下文**：解析返回的作品标识，交给详情接口补标题、作者、封面等字段。解析接口给的是「能下载什么」，详情接口给的是「这是什么」，两者不要互相替代。
3. **入库前做可访问性校验**：作品可访问性与媒体返回字段以实际返回为准，不要假设字段永远存在。解析失败时先看 `succ`，再看 `data` 里的错误信息，不要直接对 `video_url` 判空。

鉴权示例统一用环境变量，不要把 Key 写进代码：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"<B站分享文案或完整链接>"}'
```

推荐用 `X-API-Key` 请求头鉴权，接口也兼容其他鉴权写法，但新接入建议统一用请求头，方便网关层做配额与日志。

## 适合谁

- 做多平台链接解析的后端开发者：需要把解析结果和作品详情拼成一条完整记录，而不是只拿一个下载地址。
- 做素材归档、内容审核、数据看板的团队：B 站只是入口之一，抖音、快手等平台的配合方式相同。
- 想先验证效果再决定接不接的读者：首页可免 Key 试用，每个 IP 每小时 30 次，先看返回结构再谈对接。

## 怎么试

先到 [https://video.zacao.top](https://video.zacao.top) 粘贴一条 B 站分享文案，看 `succ` 与 `data` 的实际结构；再对照 [接口文档](https://video.zacao.top/docs) 确认 `video_url`、`video_list`、`image_list` 以及实况图字段的处理方式；需要正式接入就去 [购买 Key](https://video.zacao.top/buy)。源码与排错记录在 [GitHub](https://github.com/luzacao88-sudo/video_analysis)。

一句话记住今天的配合原则：解析接口定媒体，详情接口补上下文，`succ` 与 `data` 先检查再入库。其他平台照此顺序调用即可。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
