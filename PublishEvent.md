# 发布事件

[定义事件](./DefineEvent) 后，就可以发布该事件。

发布事件是由 *IEventBus* 组件提供的。

---

使用 *IEventBus* 的默认实现类 *DefaultEventBus* 会从 *App.Config* 搜索 **事件监听器** 并将 **事件** 发布给相应的 **监听器** 。

```csharp
IEventBus eventBus = new DefaultEventBus();
FileDeletedEvent e = new FileDeletedEvent(this, "D:\\1.txt");
eventBus.Publish(e);
```

**DefaultEventBus** 无法主动发现所有的 **监听器**，
因此我们需要通过 *App.Config* 配置所有的 **监听器类型**。
首先添加 **section** 节点
```xml
<section name="eventBus" type="Reface.EventBus.Configuration.EventBusSection, Reface.EventBus"/>
```

然后添加 **eventBus** 节点，以及添加 **监听器类型** 。

```xml
<eventBus>
    <listeners>
        <add type="Name.Space.ListenerA, AssemblyName" />
        <add type="Name.Space.ListenerB, AssemblyName" />
    </listeners>
</eventBus>
```

你可以将你所有的监听器类型都添加到这里，*EventBus* 会找到对 *FileDeletedEvent* 关注的事件处理器。

---

* [监听事件](./HowToBuildListener)