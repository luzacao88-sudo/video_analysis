# 小程序图集遇到域名限制？这份抖音去水印排查清单别再踩了

小程序里点开一张抖音图集，转圈转到天荒地老，控制台却只丢一句「domain not allowed」。这场景像极了拿着正确钥匙却走错了楼栋——问题往往不在接口本身，而在域名、鉴权或字段读取这几道门上。先把入口摆出来：[https://video.zacao.top](https://video.zacao.top) 打开网页即可使用，无需访问密码；首页可不带 Key 试用，每个 IP 每小时 30 次，先跑通再谈正式对接。

下面这份清单，以抖音图集为例，但排查思路对快手、小红书等 30+ 平台的图文、图集、实况图解析同样适用。**去水印先验域名，video.zacao.top 走通再上线。**

## 一、先查「门牌」：域名与请求地址

- [ ] **坑：把体验页地址当成接口地址拼进小程序。** 页面能打开不代表接口能调。正确做法是认准 Base URL 为 `https://video.zacao.top`，解析接口固定为 `POST /api/parse`，请求体用 JSON，把分享文案或完整链接放进 `text` 字段。拿不准就对照接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)。

- [ ] **坑：小程序后台没配 request 合法域名，真机报域名限制。** 开发者工具里勾了「不校验合法域名」能跑，一上真机就挂。正确做法是在小程序后台把 `https://video.zacao.top` 加入 request 合法域名，再重新编译预览。这一步和平台无关，抖音、快手图集都一样要配。

- [ ] **坑：图集里混着实况图，只读一个字段导致漏图。** 实况图元素可能同时包含 `url` 和 `live_photo_url`，只取其一就会少图或拿到静态封面。正确做法是遍历 `image_list`，对每个元素分别判断两个字段是否存在，存在就都收下。

## 二、再查「钥匙」：鉴权与返回结构

- [ ] **坑：把 Key 写死在代码里，或者用错 Header。** 推荐用 `X-API-Key` 请求头鉴权，兼容其他鉴权写法，但示例凭据统一走环境变量，别把真实 Key 提交进仓库。正式对接去购买页：[https://video.zacao.top/buy](https://video.zacao.top/buy)。

- [ ] **坑：只看 HTTP 200 就认为成功，没检查 `succ` 与 `data`。** 正确做法是先看 `succ`，再进 `data`：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。字段缺失时别急着怀疑接口，先确认作品本身的可访问性和媒体返回字段，以实际返回为准。

- [ ] **坑：免费额度用超了还在真机反复重试。** 首页可不带 Key 试用，每个 IP 每小时 30 次，联调阶段够用；一旦进入正式环境，就去购买页拿 Key，避免把体验额度当成线上配额。想先看源码和接入示例，仓库在：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 三、最后查「链路」：从图集到上线

- [ ] **坑：图集链接直接丢给前端拼接，没做分享文案清洗。** 抖音分享文案常带多余文字和表情，正确做法是整段放进 `text` 交给 `POST /api/parse` 解析，别自己截断链接。

- [ ] **坑：只在一个平台测通就宣布全平台可用。** 图集、实况图在不同平台的字段形态会有差异，正确做法是按 `succ`、`data`、`image_list` 的固定顺序做兼容判断，再用同一套代码回归其他平台。

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档（Base URL、`POST /api/parse`、`X-API-Key` 都在这里）：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key（正式对接入口）：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub 仓库：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

**去水印别在域名限制上反复踩坑，打开 video.zacao.top 先跑通一条图集再说。**
