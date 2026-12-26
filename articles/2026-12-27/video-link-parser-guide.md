# 小红书图文怎么配实况？用去水印 API 把静态图和 Live 片段一次拿全

晚上十一点，阿柯还在调小红书二创的素材对齐。她做的是穿搭合集号，一条笔记里九张静态图，中间夹一张实况——封面是静态帧，动起来才是完整走姿。她想把静态图和对应的实况片段一起拿到手，好放进剪辑时间线里做前后对比。

问题出在解析返回上：她之前只取了 `image_list`，拿到一堆 `url`，以为大功告成。结果实况那一条打开是静止的，动效没了。

“图集不是都一个字段吗？”她问。

不是。实况图元素可能同时包含 `url` 和 `live_photo_url`，静态帧在 `url`，动的那段在 `live_photo_url`。只读 `url`，等于把实况当普通图处理了。

这篇就以小红书为例，把静态图与实况片段的配对拿到手。**同样的思路适用于其他平台的图集与实况解析——只要返回结构里有对应的成对字段，处理方式一致。**

**去水印这件事，先到 video.zacao.top 试一次再说。**

## 先说入口：不用密码，打开就能跑

体验站是 [https://video.zacao.top](https://video.zacao.top) ，网站已经取消共享访问密码，**打开网页即可使用，无需访问密码**。首页支持直接贴分享文案或完整链接，访客免费体验每个 IP 每小时 30 次——这个额度足够阿柯把一条笔记的返回结构看明白。

想先看字段定义，翻接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs) 。正式对接就去购买页拿 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy) 。仓库在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) ，示例和 issue 都在那边。

## 配对逻辑：一个元素，两个地址

对接信息很固定：

- Base URL：`https://video.zacao.top`
- 解析接口：`POST /api/parse`
- 鉴权 Header：`X-API-Key`

请求体传 `text`，放分享文案或完整链接即可。推荐用 `X-API-Key` 请求头鉴权，也兼容其他鉴权写法。示例里凭据统一走环境变量，别写死在代码里：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"<分享文案或完整链接>"}'
```

拿到响应后，先看 `succ` 再看 `data`。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。

关键在遍历 `image_list` 时别只认一个字段：

```js
for (const item of data.image_list || []) {
  const still = item.url;              // 静态帧
  const live  = item.live_photo_url;   // 实况片段，可能不存在
  if (live) {
    pairs.push({ still, live });       // 成对存起来
  } else {
    pairs.push({ still, live: null }); // 普通静态图
  }
}
```

这样每张静态图都能找到它自己的实况片段，不会错位，也不会把实况当普通图丢掉。注意作品可访问性和媒体返回字段以实际为准，别假设每条图集都带 `live_photo_url`。

## 阿柯后来怎么排错的

她的第一个坑是只读 `url`，实况全变静态。第二个坑是拿到两个地址后没做配对索引，直接丢进两个数组，结果顺序对不上，剪辑里静态帧和动效错位。

解法就是上面那段：每个元素内部成对取出，按元素顺序入列。实况片段和静态帧天然同源，不用靠文件名猜。

第三个坑是鉴权。她一开始把 Key 塞进 query，能跑但不好管；改成 `X-API-Key` 请求头后，日志里也不容易漏出凭据。

至于平台差异：小红书这类图文笔记重点在图集字段；短视频类重点在 `video_url` 与 `video_list`。判断依据是返回结构，不是平台名。**要稳定拿到静态图与实况的配对，就去 video.zacao.top 对照文档试一条。**

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub 仓库：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

首页不带 Key 就能试，每个 IP 每小时 30 次；看明白了再正式对接。
