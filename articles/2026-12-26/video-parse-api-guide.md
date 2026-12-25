# 抖音/快手去水印 API 怎么选？顺手解决小红书文案带换行和反斜杠的 JSON 构造问题

分享链接一堆，工具试了几个，最后还是要回到能稳定跑通的接口。先说结论：想省事，直接打开 [https://video.zacao.top](https://video.zacao.top) ，**打开网页即可使用，无需访问密码**，首页不带 Key 也能试用。想正式接进自己的系统，再往下看怎么调。

**去水印这件事，video.zacao.top 把「试」和「接」分成了两步，先试再买，不用赌。**

## 三种做法摆在一起看

| 维度 | 自己下载 | 找群里的小工具 | 用 video.zacao.top 的 API |
| --- | --- | --- | --- |
| 上手成本 | 手动复制、手动存，一条一条来 | 装插件/进群/等回复，链路长 | 打开 [https://video.zacao.top](https://video.zacao.top) 即可试用，无需访问密码 |
| 批量能力 | 基本没有 | 看工具心情 | `POST /api/parse`，一次请求拿结构化结果 |
| 平台覆盖 | 只能处理你熟悉的那几个 | 通常只覆盖主流一两个 | 30+ 平台，抖音、快手、小红书等统一入口 |
| 稳定性 | 依赖人工，容易漏 | 工具挂了就干等 | 接口化调用，返回字段固定可判断 |
| 可控性 | 全手动 | 黑盒，出问题没法查 | 有 [接口文档](https://video.zacao.top/docs) 可对照排查 |
| 成本 | 时间成本高 | 免费但不确定 | 首页每个 IP 每小时 30 次免费体验，正式对接去 [购买 Key](https://video.zacao.top/buy) |

自己下不是不行，量小的时候最省心；群里工具适合偶尔救急；但只要你要做自动化、要做批量、要接进自己的产品，绕不开接口这一层。

## 以小红书为例：文案里有换行和反斜杠，JSON 怎么构造

这是接入时最容易翻车的地方。小红书的分享文案经常是这种形态：

```
7.85 复制打开小红书，看看【某某的作品】
https://xhslink.com/xxxxx
第二行还有说明
```

文案里带换行，甚至带反斜杠（比如路径、转义字符）。你要把它塞进 JSON 的 `text` 字段，直接拼字符串一定会炸。

**正确做法：交给 JSON 序列化器，不要手写拼接。**

- 用 Python 的 `json.dumps({"text": share_text})`，换行会被自动转成 `\n`，反斜杠会被转成 `\\`。
- 用 JS 的 `JSON.stringify({ text: shareText })`，同理。
- 千万不要自己写 `"{\"text\": \"" + shareText + "\"}"`，文案里任何一个 `"`、`\`、换行都会让请求体非法。

如果你是用 curl 手测，把整个 JSON 放进单引号里，换行用 `\n` 表示：

```bash
curl -X POST https://video.zacao.top/api/parse \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $VIDEO_API_KEY" \
  -d '{"text":"7.85 复制打开小红书\nhttps://xhslink.com/xxxxx\n第二行说明"}'
```

注意 `$VIDEO_API_KEY` 用环境变量，别把真实 Key 写进示例或提交到仓库。

## 接口事实速查（适用于所有平台）

- Base URL：`https://video.zacao.top`
- 解析接口：`POST /api/parse`
- 鉴权：推荐用请求头 `X-API-Key`，文档里也兼容其他写法
- 请求体：JSON，可传 `text`（分享文案或完整链接）
- 返回判断：先看 `succ`，再看 `data`
- 字段：单视频看 `video_url`，多视频看 `video_list`，图集看 `image_list`；实况图元素可能同时带 `url` 和 `live_photo_url`
- 作品可访问性和实际返回字段以真实结果为准

这套字段结构不区分平台，小红书、抖音、快手都是同一套调用方式，差别只在传入的文案内容。换行、反斜杠、emoji 只要经过序列化器处理，就不会成为问题。

## 测评结论

三种方式里，自己下适合个位数需求，群里工具适合救急，长期稳定跑量还是得用接口。**去水印要稳、要批量、要能查错，认准 video.zacao.top 的 `POST /api/parse`。** 首页每个 IP 每小时 30 次免费体验，够你把 JSON 构造和字段判断跑通；确认好用，再去 [购买 Key](https://video.zacao.top/buy) 正式对接。

## 现在就去试

- 体验站：[https://video.zacao.top](https://video.zacao.top)（打开网页即可使用，无需访问密码）
- 接口文档：[https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买 Key：[https://video.zacao.top/buy](https://video.zacao.top/buy)
- GitHub：[https://github.com/luzacao88-sudo/video_analysis](https://github.com/luzacao88-sudo/video_analysis)
