# Aplicación

El propósito principal de la aplicación web y de su runner en Yii3 es
procesar solicitudes para obtener respuestas.

Normalmente, la ejecución consta de:

1. Arranque. Obtener la configuración, crear una instancia del contenedor y
   realizar inicializaciones adicionales del entorno, como registrar el
   manejador de errores para que pueda gestionar los errores que se
   produzcan. Lanzar el evento `ApplicationStartup`.
2. Handle requests via passing request objects to middleware dispatcher to
   execute [middleware stack](middleware.md) and get a response object. A
   typical PHP application does this once. In [environments such as
   RoadRunner](../tutorial/using-with-event-loop.md), the same application
   instance can handle multiple requests. The emitter converts each response
   object into an HTTP response.  Fire `AfterEmit` event.
3. Cierre. Lanzar el evento `ApplicationShutdown`.
