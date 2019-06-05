VIPER的全称是View-Interactor-Presenter-Entity-Router。示意图如下：

![](https://github.com/BranPeng/BranPeng.github.io/blob/master/VIPER/viper2.png)

各部分职责如下：

**View**

* 提供完整的视图，负责视图的组合、布局、更新
* 向Presenter提供更新视图的接口
* 将View相关的事件发送给Presenter

**Presenter**

* 接收并处理来自View的事件
* 向Interactor请求调用业务逻辑
* 向Interactor提供View中的数据
* 接收并处理来自Interactor的数据回调事件
* 通知View进行更新操作
* 通过Router跳转到其他View

**Router**

* 提供View之间的跳转功能，减少了模块间的耦合
* 初始化VIPER的各个模块

**Interactor**

* 维护主要的业务逻辑功能，向Presenter提供现有的业务用例
* 维护、获取、更新Entity
* 当有业务相关的事件发生时，处理事件，并通知Presenter

**Entity**

* 和Model一样的数据模型

VIPER的Presenter的主要工作是在View和Interactor之间传递事件，并管理一些View的展示逻辑，主要的业务逻辑实现代码都放在了Interactor里。Interactor的设计里提出了"用例"的概念，也就是把每一个会出现的业务流程封装好，这样可测试性会大大提高。而Router则进一步解决了不同模块之间的耦合。
