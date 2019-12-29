# 接收数据

## 通过监听器接收数据

WearMsger 也提供了各式各样的监听器，你可以在任何地方注册它们。回调函数默认运行在主线程，因此你可以方便地更新 UI.

**警告：注册的监听器必须在适当的时候取消注册，否则将造成内存泄露。**

### 监听 Message

实例化并注册 `MessageListener` 即可实现对 `Message` 的监听。 下面是一个简单的 Demo:

```kotlin
private val msgListener = object : MessageListener {
	override fun onMessageReceived(messageEvent: MessageEvent) {
		textView.text = "[msg] data=" + messageEvent.getStringData()
	}
}

MessageHub.addMessageListener(context, msgListener)

// 通过 URI 来过滤消息
// MessageHub.addMessageListener(context, msgListener, Uri.parse("wear:/msg/test"))

// MessageHub.removeMessageListener(context, msgListener)
```

### 监听 DataMap

实例化并注册 `DataListener` 即可实现对 `DataMap` 的监听。 下面是一个简单的 Demo:

```kotlin
private val dataListener = object : DataListener {
	override fun onDataChanged(dataMapItem: DataMapItem) {
		tv.text = "[data changed] data=" + dataMapItem.getDataMap().getString("main")"
	}

	override fun onDataDeleted(uri: Uri) {
		tv.text = "[data deleted] path=" + uri.path"
	}
}
DataHub.addDataListener(context, dataListener)

// DataHub.removeDataListener(context, dataListener)
```

### 从 DataMap 中取出 Asset 数据

上面提到，可以利用 `Asset` 传输较大的文件。 WearMsger 提供了 `DataHub.getInputStreamForAsset()` 来方便地取出数据。 下面是一个 Demo 展示如何取出上文发送的图片并显示：

```kotlin
override fun onDataChanged(dataMapItem: DataMapItem) {
	if (dataMapItem.getUri().path == "/data/photo") {
		GlobalScope.launch {
			val bitmap = BitmapFactory.decodeStream(
							DataHub.getInputStreamForAsset(ctx,
                           dataMapItem.getDataMap().getAsset("photo")!!)
						)
			withContext(Dispatchers.Main) {
				iv.setImageBitmap(bitmap)
			}
		}
	}
}
```

## 通过 Service 接收数据

有时我们仅仅需要默默地接收数据并处理，而不需要UI交互。此时便适用于使用 Service 来监听。

### 创建 Service

首先请创建一个类，并继承自 `WMListenerService`，此 Servie 的生命周期将由系统自动管理，你不需要手动启动或者停止服务。这些定义好的方法与上述监听器类似，将在收到数据的时候被自动调用。 下面是一个简单的 Service Demo:

> Service 中的回调方法将在子线程中执行。

```kotlin
class ListenerService : WMListenerService() {

    override fun onMessageReceived(messageEvent: MessageEvent) {
        super.onMessageReceived(messageEvent)
        i("msg", messageEvent.toString() + "\n decode=" + messageEvent.getStringData())
    }

    override fun onDataChanged(dataMapItem: DataMapItem, id: Long) {
        super.onDataChanged(dataMapItem, id)
        i("data changed", dataMapItem.getDataMap().getString("main") ?: "None")
    }

    override fun onDataDeleted(uri: Uri) {
        super.onDataDeleted(uri)
        i("data deleted", uri.toString())
    }

    private fun i(tag: String, msg: String) {
        Log.i("Service", "[$tag] $msg;")
    }
}
```

### 注册 Service

之后记得在 `manifest` 里注册 Service. 值得注意的是，必须指定 `<intent-filter>` ，里面必须指定 `action` 与 `data`，否则服务将不会被启动，当中的函数也不会被执行。 有关 `<intent-filter>` 的详细资料，请参见[谷歌文档](https://developer.android.com/training/wearables/data-layer/events.html)。

你需要注册三个 Service：

- `ListenerService`. 这是上述自定义的 service，必须注册一个 `action=cc.chenhe.lib.wearmsger.EVENT_LISTENER` 的 `intent-filter`，此 service 将集中处理 GMS 与 MMS 的所有事件。应用的逻辑应当写在这里面。此 service 无需注册 `data` 字段。
- `cc.chenhe.lib.wearmsger.service.GmsListenerAgentService`. 这个是 WearMsger 内部用来接收并转发 GMS 事件的 service，需要按照谷歌文档的要求配置 `<intent-filter>`.
- `cc.chenhe.lib.wearmsger.service.MmsListenerAgentService`. 这个是 WearMsger 内部用来接收并转发 MMS 事件的 service，同样需要按照谷歌文档的要求配置 `<intent-filter>`，**但是所有的** `com.google.android.gms.wearable` **前缀需要替换为** `com.mobvoi.android.wearable`.

> 如果你仅需要兼容 GMS(WearOS) 或 MMS(Ticwear) 那么可以只注册对应的 service.

下面是一个注册了上述几个发送监听的 Demo:

```xml
<service
        android:name=".ListenerService"
        android:exported="false">
    <intent-filter>
        <action android:name="cc.chenhe.lib.wearmsger.EVENT_LISTENER" />
    </intent-filter>
</service>

<service android:name="cc.chenhe.lib.wearmsger.service.GmsListenerAgentService">
    <intent-filter>
        <action android:name="com.google.android.gms.wearable.MESSAGE_RECEIVED" />
        <action android:name="com.google.android.gms.wearable.DATA_CHANGED" />
        <data
            android:host="*"
            android:pathPrefix="/msg/test"
            android:scheme="wear" />
        <data
            android:host="*"
            android:pathPrefix="/data/test"
            android:scheme="wear" />
        <data
            android:host="*"
            android:pathPrefix="/msg/request"
            android:scheme="wear" />
    </intent-filter>
</service>

<service
 android:name="cc.chenhe.lib.wearmsger.service.MmsListenerAgentService"
            android:exported="false">
    <intent-filter>
        <action android:name="com.mobvoi.android.wearable.BIND_LISTENER" />
        <action android:name="com.mobvoi.android.wearable.MESSAGE_RECEIVED" />
        <action android:name="com.mobvoi.android.wearable.DATA_CHANGED" />
        <data
            android:host="*"
            android:pathPrefix="/msg/test"
            android:scheme="wear" />
        <data
            android:host="*"
            android:pathPrefix="/data/test"
            android:scheme="wear" />
        <data
            android:host="*"
            android:pathPrefix="/msg/request"
            android:scheme="wear" />
    </intent-filter>
</service>
```

**注意：** 曾经的 `BIND_LISTENER` action 已经不再支持，注册 `BIND_LISTENER` 不会收到任何回调。