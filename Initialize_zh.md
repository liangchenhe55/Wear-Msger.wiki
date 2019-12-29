# 初始化

建议在 Application 的 `onCreate` 方法中进行初始化。如下：

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        WM.init(this,WM.Mode.GMS)
    }
}
```

记得在manifest中注册Application. 如下:

```xml
...
<application
        android:name=".App"
		...
</application>
...
```
**注意：** 不建议在手机端使用 `WM.Mode.AUTO` 自动适配系统。若用户同时安装了 WearOS 或 Ticwear 助手（出门问问）将无法准确判断。 **最佳实践** 是根据目标用户，手动指定系统或者引导用户自行选择。

**注意：** 如果需要多次初始化，例如修改模式时，尽量彻底重启应用，否则有可能出现未知问题。

