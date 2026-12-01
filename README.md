# Video Analysis

Video Analysis 是一个短视频和图文分享链接解析服务。网页支持粘贴分享文案或完整链接，解析结果可包含视频、封面和图集。开发者可通过 HTTP API 接入。

- [在线体验](https://video.zacao.top/)
- [API 文档](https://video.zacao.top/docs)
- [购买或续费 API Key](https://video.zacao.top/buy)

## 快速接入

使用 `POST /api/parse`，把分享链接或完整分享文案放进 JSON 的 `text` 字段，并通过 `X-API-Key` 请求头传入 API Key。

```bash
curl -sS --max-time 30 'https://video.zacao.top/api/parse' \
  -H 'Content-Type: application/json' \
  -H "X-API-Key: ${VIDEO_ANALYSIS_API_KEY:?请先设置 API Key}" \
  --data-binary '{"text":"在这里粘贴分享链接或文案"}'
```

成功时可以根据作品类型读取 `data.video_url`（单视频）、`data.video_list`（多视频）或 `data.image_list`（图集）。

## 文章

- [快手口令解析失败？这份去水印避坑清单帮你定位问题](articles/2026-12-01.md)
- [快手短链解析失败别再踩坑：一份去水印 API 排查清单](articles/2026-12-01-deepseek.md)
