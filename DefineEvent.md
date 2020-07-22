# 定义事件

**事件** 是继承了 *Event* 的类型。

下面的代码表示了一个 **删除文件后** 的事件

```csharp
public class FileDeletedEvent : Event
{
    public string Path { get; private set; }

    public FileDeletedEvent(object source, string path):this(source)
    {
        this.Path = path;
    }
}
```

其中， *Path* 表示删除的文件路径，*source* 则用来表示事件是由谁发起，与 *EventHandler* 中的 *sender* 用途相同。

到这儿，我们已经定义了一个事件，接下来我们可以
* [发布事件](./PublishEvent)
* [监听事件](./HowToBuildListener)