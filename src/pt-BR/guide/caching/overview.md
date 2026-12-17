# Cache

Caching is an inexpensive and effective way to improve the performance of an
application.  Store relatively static data in the cache and serve it from
there on request.  This saves the time it would take to generate the data
from scratch for each request.

On the server, you can cache data at different levels. For example, cache a
list of recent articles from the database, or cache the rendered list as a
page fragment or a complete web page.  On the client, use HTTP caching to
keep recently visited pages in the browser cache.

O Yii suporta todos estes mecanismos de cache:

* [Cache de dados](data.md)
* Cache de fragmentos
* Cache de páginas
* Cache HTTP
