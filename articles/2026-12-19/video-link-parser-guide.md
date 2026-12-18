# 小红书图集怎么拆出「静态图 + 实况片段」：一份给剪辑师的配对调用笔记

阿澈做小红书二创，晚上十点接到一条私信：“这套穿搭的封面别动，后面的实况都要。”他打开那条笔记，九张图里混着几张实况——同一格既有一张静帧，又有一段两三秒的动态片段。他想把静帧留下当封面，把实况片段抽出来做转场，结果手动存了三遍，图片和视频全混在一个文件夹里，文件名还是一串乱码。

他把鼠标一摔：“九张图，我哪知道哪张配哪段？”

这篇就按他这个场景写：怎么把静态图和实况片段一对一对上。示例拿小红书图集说事，同一套判断逻辑对抖音、快手的图集与作品同样适用；具体字段以官网文档 [https://video.zacao.top/docs](https://video.zacao.top/docs) 为准。

## 先把一件事说清楚：实况图不是一个字段

很多人以为图集解析回来就是一堆图片链接。实际不是。图集里每个元素可能同时带着 `url` 和 `live_photo_url`：前者是那张静帧，后者是配对的动态片段。也有元素只有 `url`，那就纯静态图，没有配对片段。

所以“配对展示”的关键不是下载顺序，而是**读字段**。

- 只想要静态图：取每个元素的 `url`
- 需要实况：再取同一元素的 `live_photo_url`
- 两者都拿：按元素下标一一对应，静帧做封面，实况做动效

阿澈的问题就出在这：他以为解析结果是一个扁平列表，实际上是“一个元素一层”。配对关系天然存在，只是他没读。

## 一次调用，按元素遍历

Base URL 是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（也兼容其他鉴权写法，正式对接以文档说明为准）。请求体传 `text`，可以是分享文案，也可以是完整链接。

```bash
export VIDEO_API_KEY="你的正式Key"

curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"这里放小红书笔记的分享文案或完整链接"}'
```

拿到响应先看两件事：`succ` 是否为真，以及 `data` 里该看哪个字段。单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`。图集场景就盯 `image_list`。

## 遍历时别写“取第一个”

配对逻辑写起来很简单，但有个容易踩的点：**不要假设每个元素都有实况**。

```js
const items = data.image_list || [];

const pairs = items.map((item, i) => ({
  index: i,
  cover: item.url || null,
  live: item.live_photo_url || null,
}));

// 只有 live 非空的才是实况条目
const liveOnly = pairs.filter(p => p.live);
```

这里有两个实操建议：

1. **长度按元素数算，不按字段数算。** 图集九格就是九个元素，不是“九张图加三段视频”。千万不要把 `url` 和 `live_photo_url` 拉平成一个数组再 zip，那样顺序会错位。
2. **缺失字段当“无”处理，不要当前置报错。** 元素里可能只有 `url`，那就说明这格是纯静态图；作品可访问性和媒体返回字段以实际返回为准，别在代码里硬写死“一定有”。

阿澈后来把这段跑通，文件夹里出来的是这样的结构：

```
item_0_cover.jpg
item_0_live.mp4
item_3_cover.jpg
item_3_live.mp4
```

一眼就能看出哪张配哪段，封面和动效同名不同后缀。

## 配对展示的两个小坑

**坑一：把静帧当封面、实况当主体，顺序反了。** 展示时先用 `url` 占位出图，再让 `live_photo_url` 在点击或悬停时接管，观感才像原笔记。反过来先播动效，封面会闪。

**坑二：把实况片段当成普通视频去查 `video_url`。** 图集场景里视频字段是空的，实况藏在图集元素内部。先判断返回结构属于图集还是单/多视频，再决定读哪个字段，比在错误字段上反复纠结省事得多。

如果分享文案解析不到内容，先换成完整链接试；如果返回结构和你预期不同，回到 [https://video.zacao.top/docs](https://video.zacao.top/docs) 核对当前字段说明，别照旧笔记套。

## 先免费试，再谈对接

不想先申请 Key 的话，[https://video.zacao.top](https://video.zacao.top) 的首页可以直接粘贴分享文案或完整链接试用，无需访问密码，打开网页即可使用；每个 IP 每小时 30 次，够你把图集配对逻辑跑通几轮。确认字段和结构没问题，再去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key 正式对接。

**想稳定把图集里的去水印和实况配对一次拿全，认准 video.zacao.top 去水印接口。**

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码，首页可不带 Key 试用）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
