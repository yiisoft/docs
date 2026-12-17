# 使用垂直切片按用例组织代码

在构建应用程序时，以易于理解、支持和扩展的方式组织代码非常重要。一种流行的方法是使用垂直切片按用例组织代码。

Vertical slices are self-contained pieces of functionality that cover the
entire stack, from the user interface to the data access layer.  Organize
each slice around a specific use case, such as creating a new user or
updating a product.

A traditional structure groups code by type, such as models, views,
controllers, and helpers.  This can make it hard to see how the pieces work
together to support a feature.  As the application grows, you risk
duplicating code, coupling components tightly, and making maintenance
harder.

Organizing code by use case helps you focus on one feature or workflow and
see how its parts interact.  Keeping related code in a single directory
makes it easier to find and maintain.  Vertical slicing also encourages
domain-driven design concepts such as entities, repositories, and services.
These can help separate concerns and keep the application modular.

Each use case has its own namespace and directory with clear boundaries and
well-defined interfaces.  This isolation can make the application easier to
test and debug.

以下是使用垂直切片组织的 PHP 应用程序的示例目录结构：

```
src/
└── Blog/
    ├── Model/
    │   ├── Comment.php
    │   ├── CommentRepository.php
    │   ├── Post.php
    │   └── PostRepository.php
    ├── Service/ 
    │   └── MarkdownProcessor.php
    ├── UseCase/
    │   ├── CreateComment/
    │   │   ├── CreateCommentAction.php
    │   │   ├── CreateCommentRequest.php
    │   ├── CreatePost/
    │   │   ├── CreatePostAction.php
    │   │   ├── CreatePostRequest.php
    │   ├── DeleteComment/
    │   │   ├── DeleteCommentAction.php
    │   │   ├── DeleteCommentRequest.php
    │   ├── DeletePost/
    │   │   ├── DeletePostAction.php
    │   │   ├── DeletePostRequest.php
    │   ├── ListComments/
    │   │   ├── ListCommentsAction.php
    │   ├── ListPosts/
    │   │   ├── ListPostsAction.php
    │   ├── UpdatePost/
    │   │   ├── UpdatePostAction.php
    │   │   ├── UpdatePostRequest.php
    │   ├── ViewPost/
    │   │   ├── ViewPostAction.php
    │   ├── Rss/
    │   │   ├── RssAction.php
    |   |   ├── RssBuilder.php
```

每个垂直切片都有自己的目录，其中包含与用例相关的代码。

Within each use case, group classes into subdirectories by type. Omit the
subdirectory for a type with only one class.  If several use cases share
code, move it up one level, for example into `Model` or `Service`.

## 参考资料

- [应用程序结构概述](../../guide/structure/overview.md)
