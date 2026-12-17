# 缓存

Caching is an inexpensive and effective way to improve the performance of an
application.  Store relatively static data in the cache and serve it from
there on request.  This saves the time it would take to generate the data
from scratch for each request.

On the server, you can cache data at different levels. For example, cache a
list of recent articles from the database, or cache the rendered list as a
page fragment or a complete web page.  On the client, use HTTP caching to
keep recently visited pages in the browser cache.

Yii 支持所有这些缓存机制：

* [数据缓存](data.md)
* 片段缓存
* 页面缓存
* HTTP 缓存
