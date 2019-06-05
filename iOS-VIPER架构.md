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

#### 引入问题：

* 如何彻底地解决不同模块之间的耦合
* 如何在一个模块里引入子模块
* 子模块和父模块之间如何通信
* 如何对模块进行依赖注入
* 面向接口的路由工具

### 现有的各种VIPER实现

#### Brigade团队的实现

原文地址：[Brigade’s Experience Using an MVC Alternative: VIPER architecture for iOS applications。](https://brigade.engineering/brigades-experience-using-an-mvc-alternative-36ef1601a41f)

文章把VIPER的优点总结了一下，提出了这样的架构图：

![](https://github.com/BranPeng/BranPeng.github.io/blob/master/VIPER/viper3.png)

他们对VIPER的各部分都没有异议，只是对Interactor的实现进行了进一步细化。用一个Data Manager提供给各个Use Case管理Entity，比如获取、存储功能。在Service中调用网络层去获取服务端的数据。

文章中还认为应该由Wireframe负责初始化整个VIPER，生成各部分的类，并设置依赖关系，并且引用另一个模块的Wireframe，负责跳转到另一个界面。

##### 此方案未解决的问题：

* 如何解决不同Wrieframe之间的耦合？
* Wrieframe如何知道其他模块需要的初始化参数？
* 在模块间通信时，Interactor的数据如何传递给另一个模块？
* 父模块和子模块之间是怎样的关系？

