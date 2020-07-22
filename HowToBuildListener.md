# 编写事件监听器

**EventBus** 中有三个重要的组成部分

* [事件定义](./DefineEvent)
* [事件发布](./PublishEvent)
* 事件监听

**事件监听** 由 **事件监听器** 完成。

---

所有的 **事件监听器** 必须实现接口 *IEventListener&lt;T>* 。

```csharp
namespace EventBusDemo.Listeners
{
    public class ShowDeletedPath : IEventListener<FileDeletedEvent>
    {
        public void Handle(FileDeletedEvent @event)
        {
            // code here
        }
    }
}
```

**泛型** 就是该 **监听器** 关心的 **事件类型**。

---

如果使用 *DefaultEventBus* 发布事件，还需要将该类型配置到 *App.Config* 中。

```xml
<eventBus>
    <listeners>
        <add type="EventBusDemo.Listeners.ShowDeletedPath, EventBusDemo" />
    </listeners>
</eventBus>
```