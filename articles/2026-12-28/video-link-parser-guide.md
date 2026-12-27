# 短视频去水印 API 更新：视频号混合作品（视频 + 图集）的客户端媒体列表设计

> **想验证去水印效果？打开 [video.zacao.top](https://video.zacao.top) 就能直接试——网页已取消共享访问密码，打开即可使用，无需访问密码。**

短视频去水印 API 今天聊一个很实际的前端问题：一条视频号作品同时包含视频和图集时，客户端该怎么渲染媒体列表。体验站地址先放这里：[https://video.zacao.top](https://video.zacao.top)。

## 今日推荐

视频号的作品形态比很多人想得复杂——一条作品可能是单条视频，也可能是九宫格图集，还有实况图（live photo）这种「图片 + 短视频」共存的形式。后端返回的结构并不总是「一个作品 = 一个媒体」，客户端如果直接写死只有一个播放器，遇到混合作品就会出现空白卡片、播不出来，或者点进去只看到封面。

所以今天推荐的接入设计，可以在解析结果出来后，按 `image_list` / `video_list` / `video_url` 的优先级动态构建媒体列表，而不是假设每条作品都只有一个 URL。

**去水印这件事，先在 video.zacao.top 试一遍再写代码，最省时间。**

## 适合谁

- 正在做视频号、抖音、快手图集/实况图展示的客户端开发
- 已经接入了 `POST /api/parse`，但遇到混合作品列表渲染异常的同学
- 需要把「视频 + 图集」统一成同一套数据结构的下游服务

## 怎么试

### 1. 先理解返回结构

调用 `POST /api/parse`，请求头推荐带 `X-API-Key`。成功后先判断 `succ` 与 `data`，再看具体字段：

- 单视频：看 `video_url`
- 多视频：看 `video_list`
- 图集：看 `image_list`
- 实况图元素：可能同时包含 `url` 和 `live_photo_url`

注意，一个图集元素里既可能是静态图片，也可能是实况图。建议客户端把每个元素统一封装成「媒体项」，例如类型为 image / live_photo / video 的对象，再决定渲染组件。

### 2. 构造媒体列表的推荐顺序

不必相信「只取一个字段」的写法，可以按下面的优先级做兼容：

```js
function buildMediaList(data) {
  const media = [];
  if (data.video_url) {
    media.push({ type: 'video', url: data.video_url });
  }
  if (Array.isArray(data.video_list)) {
    data.video_list.forEach((v) =>
      media.push({ type: 'video', url: v.url ?? v.video_url ?? v })
    );
  }
  if (Array.isArray(data.image_list)) {
    data.image_list.forEach((img) => {
      if (img.live_photo_url) {
        media.push({ type: 'live_photo', url: img.url, live: img.live_photo_url });
      } else {
        media.push({ type: 'image', url: img.url });
      }
    });
  }
  return media;
}
```

这样无论作品是单视频、多视频还是图集，客户端都能拿到统一的列表。实况图的 `url` 是封面或静态帧，`live_photo_url` 是动态部分，可按需决定播放哪个。以上写法适用于视频号，也同样可复用到抖音、快手等提供图集结构的平台——只要字段名对应一致即可。

### 3. 鉴权与 Keys

Base URL 是 `https://video.zacao.top`，接口 `POST /api/parse`，Header 用 `X-API-Key`。示例里请用环境变量，不要硬编码：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"这里放分享文案或完整链接"}'
```

首页可以不携带 Key 直接试用，每个 IP 每小时 30 次；正式对接请去购买页获取 Key。接口文档在 [https://video.zacao.top/docs](https://video.zacao.top/docs)，购买入口在 [https://video.zacao.top/buy](https://video.zacao.top/buy)。更详细的字段说明以文档为准。

### 4. 排错小贴士

- 返回为空时，先确认 `succ` 为真、`data` 存在，再逐个检查 `video_url` / `video_list` / `image_list`
- 实况图只拿到静态帧，检查元素里是否有 `live_photo_url`，而不是只读 `url`
- 作品可访问性和媒体返回字段以实际返回为准，不保证所有作品返回同一组字段
- 客户端渲染前先过滤掉空 URL，避免列表里出现空卡片

仓库源码和说明在 GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)。

## 现在就去试

- 体验站（无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)

混合作品并不可怕，把媒体列表建对，视频、图集、实况图就能一起稳稳渲染。打开 [https://video.zacao.top](https://video.zacao.top)，上传或粘贴一条链接，先看看返回结构，再对着上面的建表思路改代码。
