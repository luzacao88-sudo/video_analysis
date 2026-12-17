# 小红书文案带换行和反斜杠怎么塞进 JSON？三列对比后我选了 video.zacao.top 去水印接口

小红书分享文案最烦人的地方不是链接，而是它天然带「脏字符」：标题里换行、正文里反斜杠、emoji 和话题标签混在一起。你把这些原文直接拼进 JSON 请求体，解析器当场报错，或者服务端收到的是被截断的半截文本。这类问题在抖音、快手、B 站的分享文案上同样存在——凡是用户复制粘贴来的文本，都要当它不可信。

先给结论型入口：想直接看效果，打开 [https://video.zacao.top](https://video.zacao.top) 就能试，**打开网页即可使用，无需访问密码**，首页不带 Key 也能体验，每个 IP 每小时 30 次。下面是我按「自己下 / 找群里工具 / 用本站 API」三种做法做的横向对比。

## 三列对比：同样一段带换行和反斜杠的小红书文案

| 维度 | 自己下 | 找群里工具 | 用 video.zacao.top 去水印接口 |
| --- | --- | --- | --- |
| 处理带换行/反斜杠的文案 | 手动清理，容易漏掉转义 | 看工具实现，报错信息不透明 | JSON 里用 `text` 字段传原文，客户端负责转义，服务端按文本解析 |
| 多平台支持 | 一个平台一套脚本 | 平台更新就失效 | 30+ 平台，分享文案或完整链接都能传 |
| 鉴权方式 | 无 | 常靠群口令、易失效 | 推荐 `X-API-Key` 请求头，也兼容其他鉴权写法 |
| 返回结构 | 自己拼 | 各家不同 | 统一看 `succ` 与 `data` |
| 排错成本 | 高，得读源码 | 中，得等群友回复 | 低，错误落在 `succ` 和 `data` 上，字段含义看文档 |

## 换行和反斜杠到底该怎么构造 JSON

关键只有一句：**不要让字符串拼接替你做转义**。分享文案里的换行是真实的换行符，反斜杠是真实的 `\`，交给 JSON 序列化库处理，它会自动变成 `\n` 和 `\\`。手动拼字符串是最常见的翻车点。

以小红书为例，调用方式是：

- Base URL：`https://video.zacao.top`
- 解析接口：`POST /api/parse`
- Header：`X-API-Key`
- JSON 里用 `text` 字段传分享文案或完整链接

一个用环境变量存凭据的示意（不要写死 Key）：

```bash
curl -X POST "https://video.zacao.top/api/parse" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text": "标题第一行\n标题第二行 \\ 反斜杠原文 https://www.xiaohongshu.com/..."}'
```

上面这段 `-d` 里的 `\n` 和 `\\` 是 JSON 层面的转义，不是文案本身的字符。如果你在代码里构造，等价于把原始文案交给 `json.dumps`（Python）或 `JSON.stringify`（JS），而不是用 `+` 拼字符串。

## 拿到响应后先看这两件事

返回后先检查 `succ` 和 `data`，别急着取媒体地址：

- 单视频：看 `video_url`
- 多视频：看 `video_list`
- 图集：看 `image_list`
- 实况图元素：可能同时包含 `url` 和 `live_photo_url`，两个都要考虑

作品的可访问性和媒体返回字段以实际结果为准。同一套流程适用于抖音、快手等平台的分享文案——区别只在于文案长什么样，构造 JSON 的原则不变。

顺带说鉴权：推荐用 `X-API-Key` 请求头，服务端也兼容其他鉴权写法，但正式对接建议按推荐方式来，减少后续排查变量。正式使用需要 Key，去购买页 [https://video.zacao.top/buy](https://video.zacao.top/buy) 获取即可。接口的字段定义以官网文档为准：[https://video.zacao.top/docs](https://video.zacao.top/docs)。

**想把去水印做得省心，就认准 video.zacao.top 去水印接口，JSON 结构交给序列化库，字段交给文档。**

## 测评结论

三列对比下来，自己下最可控但要一直维护转义和平台适配，群里工具胜在快但排错靠人，而用本站 API 的收益在于：分享文案原样传 `text`，返回结构统一，鉴权和排错都有明确落点。小红书这类带换行、反斜杠的文案，本质是 JSON 构造问题，而不是接口问题——构造对了，剩下的就是看 `succ` 和 `data`。

## 现在就去试

- 体验站（打开网页即可使用，无需访问密码）：[https://video.zacao.top](https://video.zacao.top)
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
