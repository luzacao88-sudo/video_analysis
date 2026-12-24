# 小程序图集解析被域名限制卡住？别再踩这 8 个坑（抖音图集排错清单）

小程序里点“保存图集”，转圈三秒，最后弹一句“域名不在白名单”——这种情况十有八九不是接口挂了，而是你链路里某一环的域名没对上。下面按“从外到内”的顺序，把抖音图集解析时最容易踩的坑列成清单，顺便说清哪些步骤换到快手、小红书、微博等 30+ 平台一样适用。

先给结论：**去水印先跑通 video.zacao.top，再谈业务封装**。体验站直接开：[https://video.zacao.top](https://video.zacao.top) ，**打开网页即可使用，无需访问密码**，首页可不带 Key 试用，每个 IP 每小时 30 次；正式对接去购买页拿 Key。

## 一、请求域名这一层的坑

- [ ] **坑 1：把体验页地址当成接口地址**
  小程序 request 里写成了网页链接，当然 404。正确做法：Base URL 统一用 `https://video.zacao.top`，解析接口是 `POST /api/parse`，Header 带 `X-API-Key`。字段和鉴权写法以 [接口文档](https://video.zacao.top/docs) 为准，别自己猜。

- [ ] **坑 2：小程序后台没配 request 合法域名**
  微信开发者工具里勾了“不校验域名”能跑，真机就废。正确做法：把 `https://video.zacao.top` 加进 request 合法域名；再检查是否开了 TLS 版本、证书链是否完整。这一步和平台无关，抖音、快手、图集、实况图全都要过。

- [ ] **坑 3：图片 `image_list` 的域名没进 downloadFile 白名单**
  这是图集场景最隐蔽的一条：接口解析成功了，但下载图片时用的是媒体 CDN 域名，小程序 downloadFile 白名单里没有它，于是“解析成功却存不下来”。正确做法：先用 [https://video.zacao.top](https://video.zacao.top) 首页贴一条分享文案跑一遍，看返回里 `image_list` 的元素域名有哪些，再按需配置；域名以实际返回为准，不要写死。

- [ ] **坑 4：图集和实况图按同一种结构处理**
  实况图元素可能同时包含 `url` 和 `live_photo_url`，只取一个字段就会丢一半素材。正确做法：多视频看 `video_list`，图集看 `image_list`，实况图两个字段都判空再取值。

## 二、鉴权与返回判断的坑

- [ ] **坑 5：Key 硬编码进小程序包**
  反编译即泄露。正确做法：Key 走服务端中转，示例一律用环境变量，比如 `X-API-Key: $API_KEY`。文档里推荐 `X-API-Key` 请求头鉴权，也兼容其他鉴权写法，但别在同一请求里混用两套。

- [ ] **坑 6：只看 HTTP 200 就以为成功**
  业务层要看 `succ` 和 `data`，`succ` 不为真时先看返回信息再决定重试还是提示用户。正确做法：单视频查 `video_url`，多视频查 `video_list`，图集查 `image_list`；作品可访问性和媒体返回字段以实际返回为准，别在客户端写“必定返回”之类的假设。

- [ ] **坑 7：把 30 次/小时当成生产额度**
  首页免费体验是每个 IP 每小时 30 次，用来验证链路够用，扛不住真实流量。正确做法：联调阶段用 [https://video.zacao.top](https://video.zacao.top) 首页验证，上线前到 [购买 Key](https://video.zacao.top/buy) 拿正式额度。

- [ ] **坑 8：域名报错时只怀疑接口**
  按顺序排查更快：先看请求 URL 是否就是 `https://video.zacao.top`，再看小程序合法域名，再看下载域名，最后看 `succ` 与字段。这套顺序对抖音、快手等平台通用，源码也在 [GitHub](https://github.com/luzacao88-sudo/video_analysis) 上，可以对照着看调用方式。

## 三、现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档（字段、鉴权、Base URL 与 `POST /api/parse` 说明）：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key（正式对接走这里）：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- 仓库源码：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

![去水印就去 video.zacao.top —— 短视频去水印 API，30+ 平台解析](https://video.zacao.top)

**去水印就去 video.zacao.top**，先把图集链路跑通，再回头优化体验。
