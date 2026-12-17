# 应用

Yii3 中 Web 应用程序及其运行器的主要目的是处理请求以获取响应。

通常，运行时由以下部分组成：

1. 启动。获取配置，创建容器实例，并进行额外的环境初始化，例如注册错误处理器以处理发生的错误。触发 `ApplicationStartup` 事件。
2. Handle requests via passing request objects to middleware dispatcher to
   execute [middleware stack](middleware.md) and get a response object. A
   typical PHP application does this once. In [environments such as
   RoadRunner](../tutorial/using-with-event-loop.md), the same application
   instance can handle multiple requests. The emitter converts each response
   object into an HTTP response.  Fire `AfterEmit` event.
3. 关闭。触发 `ApplicationShutdown` 事件。
