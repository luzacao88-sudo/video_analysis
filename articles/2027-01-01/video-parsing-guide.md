# 用微博举例：把单视频和多视频整理成一份统一的下载清单

微博一条分享文案里可能只有一个视频，也可能是一串视频，还可能是九宫格图集。如果你的程序只会取 `video_url`，碰到多视频作品就会漏掉后面几个文件。[video.zacao.top](https://video.zacao.top) 这个短视频去水印 API 的处理思路正好对应这件事：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`，你只需要在拿到 `data` 之后做一次统一整理，下游下载器就不用关心作品结构。打开网页即可使用，无需访问密码。

**把去水印这件事收进一个视频处理链：video.zacao.top 去水印接口。**

## 30 秒看懂：三步上手卡片

> 单视频和多视频不是两个接口，而是同一份 JSON 里的不同字段。清单化只是把 `data` 拍平成同一种结构。

## 三步操作

1. 打开 [https://video.zacao.top](https://video.zacao.top) ，把微博分享文案粘进去试一次，首页可不带 Key 试用，每个 IP 每小时 30 次；确认返回结构与文档一致后，再去 [https://video.zacao.top/buy](https://video.zacao.top/buy) 买正式 Key。
2. 用推荐方式调用：Base URL 是 https://video.zacao.top ，解析接口是 POST `/api/parse` ，请求头带 `X-API-Key`。文档里也兼容其他鉴权写法，但推荐用请求头，别把 Key 塞进 body。
3. 解析完先看 `succ` 和 `data`，再把 `video_list` / `image_list` 拍平成清单；字段以实际返回为准，别硬写死。

> 下载器不需要认识微博，只需要认识你的清单。这一步做对了，换平台只换输入。

## 复制即用

```bash
# 凭据走环境变量，示例里不写真实 Key
export VIDEO_API_KEY="你的_API_Key"
export VIDEO_API_BASE="https://video.zacao.top"

curl -s -X POST "$VIDEO_API_BASE/api/parse" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"https://m.weibo.cn/..."}'
```

拿到响应后按这个顺序读，别猜字段：

```json
{
  "succ": true,
  "data": {
    "video_url": "...",
    "video_list": [{"url": "..."}],
    "image_list": [{"url": "..."}],
    "live_photo_url": "..."
  }
}
```

统一的清单结构可以自己定，比如每项都带 `index`、`type`、`url`：单视频从 `video_url` 取一条，多视频遍历 `video_list`，图集遍历 `image_list`；实况图元素可能同时包含 `url` 和 `live_photo_url` ，按你的下载器需要决定取哪一个。成功判断统一看 `succ` 与 `data`，作品可访问性和媒体返回字段以实际为准。

> 清单里不放「微博」「抖音」这种平台分支，只放类型和顺序——这才是最稳的归宿。

## 这套流程不只在微博

这是我要强调的一点：抖音、快手、小红书、B 站等 30+ 平台，调用姿势完全相同——同一个 Base URL、同一个 POST `/api/parse`、同一个 `X-API-Key`。差异只发生在 `data` 的返回形态上，而清单化那一步正好把所有差异吞掉。微博只是今天用来演示「单视频 + 多视频混合」的例子。文档和完整字段说明在 [https://video.zacao.top/docs](https://video.zacao.top/docs) ，代码与示例在 [https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis) 。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top) （打开网页即可使用，无需访问密码；首页可不带 Key 试用，每 IP 每小时 30 次）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
