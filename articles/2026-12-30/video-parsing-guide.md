# 一个播放器，三十多个平台的地址：去水印 API 怎么统一收口（以 B 站为例）

同一条片子，抖音拿到的是短链，快手拿到的是带参数的分享页，B 站给的是一串 `BV` 号。你的播放器只想接收一种东西：能直接播的媒体地址。要让这三种输入走同一个出口，靠的不是给每个平台写一套解析代码，而是先把它们都交给 [https://video.zacao.top](https://video.zacao.top) 的解析接口，再按返回字段分派。**去水印这件事，在 video.zacao.top 上被收敛成了一次 POST。**

打开 [https://video.zacao.top](https://video.zacao.top) 即可使用，无需访问密码；首页不带 Key 也能先试，每个 IP 每小时 30 次，正式对接再去 [购买页](https://video.zacao.top/buy) 拿 Key。

## 三类输入，一个出口

播放器侧只关心「拿到的是单个视频、多个视频，还是图集」。这件事由返回体自己说清楚，不用你按平台名写 if-else。

| 输入形态 | 常见来源 | 你传给接口的东西 | 播放器侧看哪个字段 |
| --- | --- | --- | --- |
| 完整链接 | 各平台网页端 | `text` 传原始 URL | `data.video_url` |
| 分享文案 | 客户端复制出来的整段文字 | `text` 原样传，不用自己抠链 | `data.video_url` |
| 作品编号（如 BV 号） | B 站等 | 拼成完整地址再传，避免歧义 | `data.video_url` |
| 多 P / 合集 | B 站分 P、多段作品 | 同上 | `data.video_list` |
| 图集 / 实况 | 图文类作品 | 同上 | `data.image_list`，元素可能同时有 `url` 和 `live_photo_url` |

B 站只是这张表里的一行。抖音、快手等 30+ 平台的链接和分享文案走的是同一条路径，**换平台不换代码**，差别只在返回体里装的是单视频还是列表。作品可访问性和具体返回字段，以实际返回为准。

## 一次调用的最小骨架

Base URL 固定是 `https://video.zacao.top`，解析接口是 `POST /api/parse`，推荐用 `X-API-Key` 请求头鉴权（也兼容其他鉴权写法）。Key 放环境变量，别写进仓库。

```bash
export ZACAO_KEY="你的 Key"

curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $ZACAO_KEY" \
  -d '{"text":"https://www.bilibili.com/video/BVxxxxxxxxxx"}'
```

拿到响应后按顺序看三件事，而不是先看字段：

1. 先看 `succ`。它是这次请求的总闸，为假时后面的 `data` 不必解读。
2. 再看 `data` 里装的是谁：单视频读 `video_url`，多视频读 `video_list`，图集读 `image_list`。
3. 图集场景下逐项检查元素，`url` 和 `live_photo_url` 可能同时存在，按播放器能力决定取哪一个。

## 播放器怎么分派

这一段是「同一播放器」的关键。别把平台判断写进播放器，让数据结构自己分流：

```js
const r = await fetch("https://video.zacao.top/api/parse", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": process.env.ZACAO_KEY,
  },
  body: JSON.stringify({ text: shareText }),
}).then((x) => x.json());

if (!r.succ) throw new Error("解析未成功，检查链接与 Key");
const d = r.data;
const urls = d.video_list?.length
  ? d.video_list
  : d.video_url
    ? [d.video_url]
    : (d.image_list ?? []).map((i) => i.live_photo_url || i.url);

player.load(urls[0]); // 播放器只认 url 字符串
```

`shareText` 就是用户从客户端复制出来的那一整段。B 站的链接、抖音的短链、快手的分享文案，都可以原样丢进 `text`，不必在客户端做清洗和正则。这样一来，加一个新平台，改的是接口侧，不是播放器侧。

## 入口与对照

| 事项 | 地址 / 值 |
| --- | --- |
| 体验站（打开即用，无需访问密码） | [https://video.zacao.top](https://video.zacao.top) |
| 接口文档（事实来源） | [https://video.zacao.top/docs](https://video.zacao.top/docs) |
| 购买 Key | [https://video.zacao.top/buy](https://video.zacao.top/buy) |
| 仓库源码 | [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) |
| Base URL | `https://video.zacao.top` |
| 解析接口 | `POST /api/parse` |
| 推荐鉴权头 | `X-API-Key` |
| 首页免费额度 | 不带 Key，每个 IP 每小时 30 次 |

排错时按这个顺序自查，比盲改代码快：链接是否完整（BV 号要拼成完整地址）、`X-API-Key` 是否从环境变量读出、`succ` 是否为真、`data` 里到底是哪种结构。

## 现在就去试

1. 直接打开 [https://video.zacao.top](https://video.zacao.top) ，无需访问密码，先拿 B 站或抖音的分享文案试一次，看 `data` 长什么样。
2. 对照 [https://video.zacao.top/docs](https://video.zacao.top/docs) 确认字段与鉴权写法，再把 `text` 接到你的播放器入口。
3. 需要正式配额就去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 购买 Key；源码在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) 。
