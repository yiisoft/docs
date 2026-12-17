# Estruturando o código por caso de uso com vertical slices

Ao construir uma aplicação, é importante organizar o código de forma que ele
seja fácil de entender, manter e escalar. Uma abordagem popular é estruturar
o código por caso de uso com vertical slices.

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

Veja um exemplo de estrutura de diretórios de uma aplicação PHP organizada
com vertical slices:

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

Cada vertical slice tem seu próprio diretório, que contém o código associado
ao caso de uso.

Within each use case, group classes into subdirectories by type. Omit the
subdirectory for a type with only one class.  If several use cases share
code, move it up one level, for example into `Model` or `Service`.

## Referências

- [Visão geral da estrutura da aplicação](../../guide/structure/overview.md)
