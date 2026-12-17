# Aplicação

O principal propósito da aplicação web e do seu runner no Yii3 é processar
requisições para obter respostas.

Normalmente, o ciclo de execução consiste em:

1. Inicialização. Obter a configuração, criar uma instância do container e
   fazer a inicialização adicional do ambiente, como registrar o error
   handler para que ele possa tratar os erros que ocorrerem. Disparar o
   evento `ApplicationStartup`.
2. Handle requests via passing request objects to middleware dispatcher to
   execute [middleware stack](middleware.md) and get a response object. A
   typical PHP application does this once. In [environments such as
   RoadRunner](../tutorial/using-with-event-loop.md), the same application
   instance can handle multiple requests. The emitter converts each response
   object into an HTTP response.  Fire `AfterEmit` event.
3. Encerramento. Disparar o evento `ApplicationShutdown`.
