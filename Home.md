Mars -- 微信跨平台跨业务基础组件          
====================================

## Mars 是什么
Mars 是微信官方的终端基础组件, 是一个业务性无关,平台性无关 使用C++ 编写的基础组件。目前已接入微信 Android、iOS、Mac、Windows、WP、UWP 等客户端。**注意：目前仅支持Android、iOS、Mac、Windows 平台，其他平台会在后续的版本中很快支持**

它主要包括以下几个部分：

1. Comm：基础库，包括socket、线程、消息队列、协程等基础工具；
2. Xlog：通用日志模块，充分考虑移动终端的特点，提供高性能、高可用、安全性、容错性的日志功能
3. SDT：网络诊断模块；
4. STN：信令传输网络模块，负责终端与服务器的小数据信令通道。包含了微信终端在移动网络上的大量优化经验与成果，经历了微信海量用户的考验。

## 为什么使用 Mars
|&nbsp;|Mars|AFNetworking|OkHttp|
|-----|-----|-----|----|
|跨平台|yes|no|no|
|实现语言|C++|Objective-C|Java|
|具体实现|基于 socket|基于 HTTP|基于 HTTP|
|支持完整的 HTTP|no|yes|yes|
|支持长连|yes|no|no|
|DNS 扩展|yes|no|yes|
|结合移动 App做设计|yes|no|no|

**总的来说**

1. Mars 中包括一个完整的高性能的日志组件 xlog；
2. Mars 中 STN 是一个跨平台的 socket 层解决方案，并不支持完整的 HTTP 协议；
3. Mars 中 STN 模块是更加贴合“移动互联网”、“移动平台”特性的网络解决方案，尤其针对弱网络、平台特性等有很多的相关优化策略。


Mars 是一个结合移动 App 所设计的基于 socket 层的解决方案，在网络调优方面有更好的可控性，不过对于 HTTP 完整协议的支持，已经考虑后续版本会加入。Mars在微信用的应用场景主要是：普通CGI请求类似收发消息收发语音，业务CGI支付请求等。

如果你想一次学习，多个平台使用，Mars 是一个比较好的选择，如果你面对的用户是移动网络下的用户，Mars 更是一个比较好的选择。但如果你**只是想使用完整的 HTTP 协议**，Mars暂时可能不适合你。如果你的应用中存在大量发送大数据的场景，Mars也不是一个好的选择，不建议使用。

## 如何使用 Mars

在使用之前请务必先仔细阅读以下文档：

[Mars Android 接入指南](https://github.com/Tencent/mars/wiki/Mars-Android-%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)  
[Mars iOS/OS X 接入指南](https://github.com/Tencent/mars/wiki/Mars-iOS%EF%BC%8FOS-X-%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)  
[Mars Windows 接入指南](https://github.com/Tencent/mars/wiki/Mars-Windows-%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)  
[Mars 常用术语](https://github.com/Tencent/mars/wiki/Mars-%E5%B8%B8%E7%94%A8%E6%9C%AF%E8%AF%AD)  
[Mars 常见问题](https://github.com/Tencent/mars/wiki/Mars-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)  
[Mars 自定义扩展](https://github.com/Tencent/mars/wiki/Mars-%E8%87%AA%E5%AE%9A%E4%B9%89%E6%89%A9%E5%B1%95)  
[Mars sample 使用说明](https://github.com/Tencent/mars/wiki/Mars-sample-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)  

## Mars 获取的信息
Mars 在运行时只获取必要的信息以保证在不同的设备上和不同的网络下正常运行，这些信息不涉及系统敏感权限和用户隐私相关的内容。同时 Mars 不含上报逻辑，即不会上报获取到的信息。有关 Mars 获取信息的类型及用途，请查看 [Mars SDK 个人信息保护规则](https://support.weixin.qq.com/cgi-bin/mmsupportacctnodeweb-bin/pages/L60iIjTc9G2A383f) 了解详情。

## 更多文章


[Android 微信智能心跳方案](http://mp.weixin.qq.com/s/ghnmC8709DvnhieQhkLJpA)

[微信 Mars — 移动互联网下的高质量网络连接探索（小蛮腰科技大会PPT)](https://github.com/WeMobileDev/article/blob/master/%E5%BE%AE%E4%BF%A1Mars%20%E2%80%94%20%E7%A7%BB%E5%8A%A8%E4%BA%92%E8%81%94%E7%BD%91%E4%B8%8B%E7%9A%84%E9%AB%98%E8%B4%A8%E9%87%8F%E7%BD%91%E7%BB%9C%E8%BF%9E%E6%8E%A5%E6%8E%A2%E7%B4%A2.pdf)

[微信终端跨平台组件 Mars 系列（一） - 高性能日志模块 xlog](http://mp.weixin.qq.com/s/cnhuEodJGIbdodh0IxNeXQ)

[微信 Mars：客户端跨平台组件的开发经验](http://mp.weixin.qq.com/s/obfHNHYXDZDMGrZd-TpRGA)

[微信终端跨平台组件 Mars 系列 (二) - 信令传输超时设计](http://mp.weixin.qq.com/s/PnICVDyVuMSyvpvTrdEpSQ)

[微信终端跨平台组件 Mars 系列（三）连接超时与 IP&Port 排序](http://mp.weixin.qq.com/s?__biz=MzAwNDY1ODY2OQ==&mid=2649286458&idx=1&sn=320f690faa4f97f7a49a291d4de174a9&chksm=8334c3b8b4434aae904b6d590027b100283ef175938610805dd33ca53f004bd3c56040b11fa6#rd)

[微信终端跨平台组件 Mars 系列 - 我们如约而至](https://github.com/WeMobileDev/article/blob/master/%E5%BE%AE%E4%BF%A1%E7%BB%88%E7%AB%AF%E8%B7%A8%E5%B9%B3%E5%8F%B0%E7%BB%84%E4%BB%B6%20Mars%20%E7%B3%BB%E5%88%97%20-%20%E6%88%91%E4%BB%AC%E5%A6%82%E7%BA%A6%E8%80%8C%E8%87%B3.md)

[微信客户端怎样应对弱网络（GMCC会议PPT)](https://github.com/WeMobileDev/article/blob/master/%E5%BE%AE%E4%BF%A1%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%80%8E%E6%A0%B7%E5%BA%94%E5%AF%B9%E5%BC%B1%E7%BD%91%E7%BB%9C.pdf)