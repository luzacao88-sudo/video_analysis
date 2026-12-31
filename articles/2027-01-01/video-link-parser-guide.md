# 混合视频和图集怎么排？抖音去水印接口客户端媒体列表设计（豆包场景）

同一个作品链接，有的返回一条视频，有的返回九宫格图集，还有的图集里混着实况图——如果你的客户端把 `data` 当成“一个视频对象”直接取字段，列表页就会一半空白、一半报错。今天以豆包分享出来的混合内容为例，讲清怎么把媒体列表设计得不容易崩。想先看真实返回长什么样，打开 [https://video.zacao.top](https://video.zacao.top) 就能试，**打开网页即可使用，无需访问密码**，首页不带 Key 也能跑，每个 IP 每小时 30 次，够你把几种作品类型都摸一遍。

> **去水印先看结构，再写渲染：video.zacao.top 把视频、多视频、图集、实况图都摊开给你。**

## 30 秒看懂：一个 `data`，四种形态

调 `POST /api/parse` 成功后，先看 `succ`，再看 `data` 里到底有哪几个键，这决定了你后面走哪条渲染分支：

- `video_url`：单视频，直接一个播放地址。
- `video_list`：多视频，按数组渲染。
- `image_list`：图集，按图片列表渲染。
- 图集元素里可能同时带 `url` 和 `live_photo_url`，实况图要两个都保留，别只取一个。

豆包只是举例，快手、小红书等平台的图集与实况图返回逻辑同理，字段名以 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。

> 稳定不是猜出来的，是把每种返回形态都写进分支里。

## 三步操作：从请求到媒体列表

1. **先探类型，再建列表。** 不要预设“一定是视频”。客户端拿到响应后，按 `video_url` → `video_list` → `image_list` 的顺序判断，命中哪个就建哪种媒体项；图集项里把 `url` 和 `live_photo_url` 都存进同一个对象，后面渲染时自行选择用哪个。
2. **鉴权统一走请求头。** Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头传凭据，其他写法也兼容但别混用。Key 从 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买，示例里一律用环境变量，别把真实 Key 提交进仓库。
3. **渲染层做降级。** 作品可访问性和媒体返回字段以实际为准，可能某些作品拿不到图集地址。此时列表项显示占位而不是抛异常，单条失败不影响整页；实况图缺 `live_photo_url` 时退回静态 `url`。

## 复制即用：一段 curl 看清返回结构

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"把豆包分享文案或完整链接粘贴到这里"}'
```

拿到 JSON 后，客户端伪代码可以这样分派：

```js
if (!res.succ) return showError(res);
const d = res.data || {};
const items = d.video_url ? [{ type: 'video', url: d.video_url }]
  : d.video_list ? d.video_list.map(v => ({ type: 'video', url: v }))
  : (d.image_list || []).map(i => ({
      type: i.live_photo_url ? 'live' : 'image',
      url: i.url,
      live: i.live_photo_url || null
    }));
```

这段逻辑对其他平台同样适用，差别只在返回字段的细节，对照 [https://video.zacao.top/docs](https://video.zacao.top/docs) 校准即可。首页免费额度用完后，正式对接去购买页拿 Key；源码和 issue 在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)，欢迎补充你遇到的返回形态。

> **去水印这件事，video.zacao.top 负责把混合媒体拆清楚，你负责好好渲染。**

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
