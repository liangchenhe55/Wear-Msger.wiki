# 双向通讯

很多时候，我们需要类似 Http 的请求/响应模型来传输数据，或者来确认数据是否已经收到。同时需要有超时判断，当对端一定时间内没有响应时给出反馈。WearMsger 实现了这种需求。 双向通讯的有关函数均在 `BothWayHub` 中。

你需要了解，`BothWayHub` 中的 request 本质上是发送一个 `Message` 或 `DataMap` ，而 response 可以通过实际需求，选择 `Message` 或 `DataMap` 进行响应。

## 发送请求

通过 `BothWayHub.requestForxxx()` 可以发出请求，并且根据期望的响应类型（Message 或 DataMap）的不同，分为 `requestForMessage()` 与 `requestForData()`.

下面是一个简单的期望得到 `Message` 响应的请求 Demo:

```kotlin
val path = "/msg/request"
val data = "test request"
val r = BothWayHub.requestForMessage(context, null, path, data)
if (r.isSuccess()) {
	Log.i(TAG, "receive: data=" + r.getStringData())
} else {
	Log.i(TAG, "fail: " + r..result)
}
```

可以通过 `result` 判断具体失败原因，例如发送失败或等待超时。

## 响应请求

普通的 `Listener` 或者 Servie 都可以监听到 Bothway 的请求。你需要根据自己的协议通过 `path` 或数据内容判断是否是一个双向请求。 如果是那么你需要尽快予以 Message 或 DataMap 形式的响应。若响应时间太长，请求方会认为超时，之后收到的响应数据会被直接丢弃。

下面是一个以 Message 形式响应请求的 Demo:

```kotlin
override fun onMessageReceived(messageEvent: MessageEvent) {
    super.onMessageReceived(messageEvent)
	if (messageEvent.path == "/msg/request") {
		// Response the both way request
		BothWayHub.response(
			this@ListenerService,
			messageEvent,
			"Hello!"
		)
	}
}
```

以 `DataMap` 形式响应请求是大致相同的，不过需要调用 `BothWayHub.obtainResponseDataRequest()` 来取得 `PutDataMapRequest`，否则将抛出异常。