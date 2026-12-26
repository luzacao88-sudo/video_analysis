# 视频号去水印总失败？先别怀疑接口，分清这三种错误再动手

阿凯是个做农产品带货的二创剪辑，手上三个号，每天晚上要把素材号里的视频号内容扒下来重新剪。昨晚他给我发截图，说接口「又挂了」——结果我一看，是他自己把 Wi-Fi 切到手机热点时 DNS 没生效，跟接口一点关系都没有。

这事的教训是：**调用失败不等于接口失败**。今天拿视频号当例子，把三类错误拆开讲清楚。这套排查思路对抖音、快手等其他平台同样适用。

想直接上手看的，打开 [https://video.zacao.top](https://video.zacao.top) 就能试——站点已经取消共享访问密码，打开网页即可使用，无需访问密码。首页可不带 Key 试用，每个 IP 每小时 30 次。

## 先说清楚我们在调什么

Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权，兼容其他鉴权写法。JSON 里传 `text`（分享文案或完整链接都行），成功后先看 `succ`，再看 `data`：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。完整字段说明以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。

## 第一类：HTTP 错误——请求根本没进门

这一类最典型的表现是**拿不到正常 JSON**，返回的是 4xx/5xx 或者一段 HTML。

- `401 / 403`：Key 没带上、带错位置、或者 Key 失效。先确认请求头里写的是 `X-API-Key`，值从环境变量读，别在代码里写死。
- `404`：路径拼错了。注意是 `POST /api/parse`，不是 `/api/parse/`，也不是 GET。
- `429`：触发频率限制。首页试用是每 IP 每小时 30 次，超了就是这个。正式对接去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 买 Key。
- `5xx`：服务端问题，重试一两次仍失败，带上请求时间和 `text` 内容去反馈。

一个快速判断法：把 `curl` 的 `-i` 加上，看响应头第一行。**能拿到状态码，说明网络通了，问题在请求本身**。

## 第二类：设备网络错误——请求连门都没到

阿凯昨晚就是这类。特征是：超时、连接被重置、`getaddrinfo ENOTFOUND`、证书错误。

排查顺序：

1. `ping video.zacao.top` 或 `curl -I https://video.zacao.top`，看域名能不能解析。切热点、切代理后最容易出这个。
2. 如果本地挂了代理，确认代理规则没把 `video.zacao.top` 扔进黑洞。
3. 公司网络、部分校园网会拦 HTTPS 出站，换个网络试一次就知道是不是环境问题。
4. 手机端跑脚本时留意省电模式会冻结后台请求，表现也像超时。

这一类错误的本质是**请求还没到服务器**，所以重试、换 Key、看文档都没用，先修网络。

## 第三类：解析失败——进门了，但没拿到东西

这才是真正需要看接口返回的场景。HTTP 200，`succ` 为 `false`，或者 `succ` 为 `true` 但 `data` 里对应字段为空。

常见原因按出现频率排：

- **`text` 传得不完整**。视频号的分享文案里常带换行和空格，整段丢进去比只抠链接更稳；反之如果只贴了短链被截断，也会失败。
- **作品本身不可访问**。删除、私密、地区限制、需要登录才能看的，接口拿不到就是拿不到。作品可访问性和媒体返回字段以实际为准，别硬等。
- **字段看错地方**。图集作品去读 `video_url` 当然空，应该看 `image_list`；多视频要看 `video_list`。实况图元素可能同时包含 `url` 和 `live_photo_url`，两个都判一下再决定用哪个。
- **平台侧风控**。偶尔会有，隔几分钟重试往往就好，不用改代码。

给个最小调用骨架（Key 走环境变量）：

```bash
curl -s -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"<粘完整的分享文案或链接>"}'
```

拿到响应后先打日志看 `succ`，再按作品类型取字段，别一把梭 `data.video_url`。

## 一张对照表收尾

| 现象 | 类别 | 先查什么 |
|---|---|---|
| 4xx/5xx、返回 HTML | HTTP 错误 | 路径、Header 名、Key 是否有效、是否超频 |
| 超时、DNS 失败、连接重置 | 设备网络错误 | 域名解析、代理规则、出站限制 |
| 200 但 `succ=false` 或字段空 | 解析失败 | `text` 完整性、作品可访问性、字段选对没 |

**想少踩坑，就去水印直接上 video.zacao.top 试一次**——首页免 Key，每 IP 每小时 30 次，跑通了再谈对接。

视频号只是例子，抖音、快手等 30+ 平台的分享链接走的是同一套 `POST /api/parse`，区别只在返回的作品类型。源码和 issue 都在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)，想看实现细节的可以翻。

## 现在就去试

- 体验站（打开即用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
