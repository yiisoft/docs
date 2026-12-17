# Application

The primary purpose of the web application and its runner in Yii3 is to
process requests to get responses.

Typically, the runtime consists of:

1. Startup. Get config, create an instance of container and do additional
   environment initialization such as registering error handler, so it can
   handle errors occurring. Fire `ApplicationStartup` event.
2. Handle requests via passing request objects to middleware dispatcher to
   execute [middleware stack](middleware.md) and get a response object. A
   typical PHP application does this once. In [environments such as
   RoadRunner](../tutorial/using-with-event-loop.md), the same application
   instance can handle multiple requests. The emitter converts each response
   object into an HTTP response.  Fire `AfterEmit` event.
3. Shutdown. Fire `ApplicationShutdown` event.
