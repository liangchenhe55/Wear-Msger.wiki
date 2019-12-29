# 发送数据

在使用此 api 之前，建议先阅读[谷歌文档](https://developer.android.com/training/wearables/data-layer/index.html)了解 Message 和 DataItem 的区别以及适用场景。

## 发送 Message

你可以在任何地方调用 `MessageHub.sendMessage()` 函数来发送 Message 并取得发送结果。 下面是一个简单的发送 Demo:

```kotlin
// 大部分的发送 api 需要协程环境，后续 demo 中可能不再特别写出。
GlobalScope.launch {
	val result = MessageHub.sendMessage(context,"/msg/test","test data")
	Log.i("SendMsg", result.toString())
}
```

> **注意：**  发送结果指的是将请求发送给 Google Play Service 或 Mobvoi Service ，这不代表对端设备一定可以收到数据。
> 
> 如果需要确保数据到达，建议使用 `BothWayHub` API 来接收确认响应。

## 发送 DataItem (DataMap)

由于 `DataMap` 比 `DataItem` 更加易用，同时 BothWay API 需要 `DataMap` 来附加额外数据，WearMsger 将只支持发送结构化的 `DataMap`，其完全可以取代 `DataItem`.

类似地，你可以在任何地方调用 `DataHub.putData()` 函数来发送 `DataMap`. 可以通过`PutDataMapRequest.create(path)` 来获得 `PutDataMapRequest`，并向其添加数据。 下面是一个简单的发送 Demo:

```kotlin
PutDataMapRequest.create("/data/test").setUrgent().let { req ->
	req.getDataMap().run {
		putString("main", "test data")
	}
	val r = DataHub.putData(context, req)
	Log.i("PutData", r.toString())
}
```

> 与发送 Message 一样，回调中的成功指的是成功将请求发送给 Google Play Service 或 Mobvoi Service ，这不代表对端设备一定可以收到数据。

## 删除 DataItem (DataMap)

因为 `DataMap` 设计上是用来在手机与手表间同步数据，因此，也提供了删除方法。

你可以在任何地方调用 `DataHub.deleteData()` 函数来删除 `DataMap`. 下面是一个简单的删除 Demo:

```kotlin
DataHub.deleteData(context, "/data/test")
Log.i("DelData", r.toString())
```

**注意：** 删除与发送是两个独立的请求，不能够相互抵消。并且删除时对应的 `path` 必须在之前被发送(put)过，否则不会触发删除回调。

## 发送文件

`DataMap` 限制大小为100KB，如果要传输一个图片等大数据，则需要通过 `Asset`, `Asset` 又需要与 `DataMap` 绑定。 下面是一个发送图片的 Demo:

```kotlin
val photo:Bitmap?
photo?.let {
	val os = ByteArrayOutputStream()
	it.compress(Bitmap.CompressFormat.PNG, 100, os)
	val asset = Asset.createFromBytes(os.toByteArray())
	os.close()

	PutDataMapRequest.create("/data/photo").setUrgent().let { req ->
		req.getDataMap().putAsset("photo", asset)
		req.getDataMap().putLong("time", System.currentTimeMillis())
		val r = DataHub.putData(context, req)
		Log.i("SendPhoto", r.toString())
	}
}
```

**注意：** 虽然理论上 `Asset` 是不限制大小的，但是受限于蓝牙带宽，发送大文件将耗费很长的时间，在这过程中还可能影响其他数据的传输，因此请慎重传输超大文件。