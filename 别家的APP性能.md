#### 一、前言：

APP的性能大家应该都比较关注，那么咱们的自己APP性能如何呢？如何在拿不到源码的情况下去调试第三方应用的性能呢？下面我就简单实践一下。就以比较著名的今日头条和贝壳找房为例吧！大家看看自己的APP和他们还有多少差距。

#### 二、分析启动时和启动后的cpu和内存占用

下面我们对这个指标以2个APP进行性能分析，分别是贝壳找房2.6.1版本、今日头条7.2.2版本。手机我们使用12.2系统的iPhoneX。我们借助于Instruments中的Activity Monitor工具进行分析。首先我们去拿到这几个ipa的脱壳包（这里可以借鉴这两篇文章，传送门一->[点击我](https://www.ianisme.com/ios/2476.html), 传送门二->[点击我](https://www.ianisme.com/ios/2326.html)；或者可以去越狱市场直接下载脱壳好的包），脱壳后使用development的证书进行重签名（可以参考：[传送门](https://www.ianisme.com/ios/1858.html)->点击我）。然后我们将这两个包安装到手机中去。

如图：

   ![](https://github.com/BranPeng/BranPeng.github.io/blob/master/performance/performance.png)

以下我们分别对这2个APP测试APP启动前5秒的CPU峰值以及对应的内存占用和启动后某一平稳时段的CPU占用以及对应的内存。

**2.1**

先看今日头条的数据：

如图：