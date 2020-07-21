**EventBus** 当前版本为 *3.3.2.1* 

提供以下功能
* 基于内存的事件总线 （ 无持久化功能 ）
* 以强关联的方式发布或监听事件
* 以弱关联的方式发布或监听事件 （ 仅 **.NetFramework** 中包含 ）
* 事件处理的优先级顺序
* 在 **.NetFramework** 版本中，你可以与第三方 **IOC** 容器集成发布事件处理器
* 在 **.NetCore** 版本中，已与 **ServiceCollection** 集成

计划在下一阶段提供以下功能 
* 异步的事件发布
* 在 **.NetCore** 中实现 **弱关联的发布与监听**

---

**EventBus** 在 **[Reface.AppStarter]** 中开箱即用，你也可以使用 **[Reface.AppStarter]** 使用 **EventBus** 中的所有功能。

---

访问 [什么是EventBus][WhatIsEventBus] 开始了解事件总线

[Reface.AppStarter]: https://github.com/ShimizuShiori/Reface.AppStarter
[WhatIsEventBus]: ./WhatIsEventBus