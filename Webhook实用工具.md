> 此工具皆在帮助您轻松向Discord发送自定义的Webhook

### 注意!:

 - 此实用工具目前仅在快照版本发行 我可能会随时修改其内容或方法 请以实际代码为准
 - 此实用工具仍然不是很完善 我可能将会在之后完善这个.
 - 您需要事先在 `proxy.conf` 中配置代理, 我可能会在之后提供一个可以自定义在代码中设置代理的方法 但目前不支持自定义
 - 请自备代理 并且由于其违规使用造成的滥用行为我概不负责

## 简单:

您可以使用 `WebhookSender` 类轻松发送消息 只需要实例化它 然后调用 `sendWebhook()` 方法. 准确来说 像这样:

```
WebhookSender().sendWebhook(content, title, color, embed, url, ping, username)
```
  - `content`: `String` - 消息的内容. 如需要多行 使用\n分隔即可. `listOf("example1", "example2").joinToString("\n")`
  - `title`: `String` - Embed的标题 在 `embed` 为 `false` 的情况下将被忽略 但此值必须为 `NotNull`. 所以如果你不用 ~~随便填点东西上去, 或者`""`~~
  - `color`: `java.awt.Color` - Embed的颜色 同样在不使用embed的情况下将被忽略 但仍然是不可null值. 如果你真的想敷衍, `Color(0, 0, 0)` 就行
  - `embed`: `Boolean` - 是否使用Embed 如果为否 则为普通消息发送
  - `url` : `String` - Webhook的http地址. 通常以这样的格式出现: `https://discord.com/api/webhooks/群组id/随机哈希`
  - `ping` : `String` - 将要被Ping的用户/role 如果为 `""` 则不ping. Ping前会发送一条用于Ping的消息(不管有没有启用Embed). 如果你在找如何设置此项来ping用户和role的办法 详见配置文件.
  - `username` : `String` - 消息的发送者将是什么名称

## 复杂:

首先 让我们实例化一个 `WebhookIntegration` 类 `val webhook = WebhookIntegration()`

然后 肆意发挥你的想象.

### 普通的发送消息:

```
webhook.content = "Test"
webhook.webhookUrl = "https:// ..."
webhook.username = "A webhook"
webhook.execute()
```

如果一切正常 您将在频道里收到由 `A webhook` 发送的 `Test` 消息

### Embed

您可以使用 `EmbedObject` 类来设置Embed消息.
以下是一个示例

```
webhook.embeds.add(EmbedObject()..setTitle("Test").setColor(Color(0, 0, 0)))
webhook.webhookUrl = "https:// ..."
webhook.username = "A webhook"
webhook.execute()
```

由于 `embeds` 是一个map 所以您能使用多个embed元素在一个请求中 看起来就像不同的消息.
如果您同时设置了content字段 那么正常消息会在embed的前面 后面则就是已经添加的embed消息

EmbedObject 共有9个字段可供设置. 其中 颜色是必须设置的 否则将导致发送失败.
有关其中每个的用法.. ~~对不起 这里没有 请到互联网上搜索答案, 您大概率可以找到Embed测试和其语法作用 但实际上您只需要知道语法对应的作用即可 不用在写纯embed上浪费时间.~~