# Structuring code by use-case with vertical slices

When building an application, it's important to organize the code in a way that makes it easy to understand, support,
and scale. One popular approach is to structure the code by use-case with vertical slices.

Vertical slices are self-contained pieces of functionality that cover the entire stack, from the user interface to
the data access layer.
Organize each slice around a specific use case, such as creating a new user or updating a product.

A traditional structure groups code by type, such as models, views, controllers, and helpers.
This can make it hard to see how the pieces work together to support a feature.
As the application grows, you risk duplicating code, coupling components tightly, and making maintenance harder.

Organizing code by use case helps you focus on one feature or workflow and see how its parts interact.
Keeping related code in a single directory makes it easier to find and maintain.
Vertical slicing also encourages domain-driven design concepts such as entities, repositories, and services.
These can help separate concerns and keep the application modular.

Each use case has its own namespace and directory with clear boundaries and well-defined interfaces.
This isolation can make the application easier to test and debug.

Here's an example directory structure for a PHP application organized using vertical slices:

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

Each vertical slice has its own directory, which has code associated with the use case.

The use-case subdirectories and their respective classes are organized by type within each directory,
omitting a directory if there's a single class of the type. If code is shared between multiple use-cases,
it's moved one level up such as `Model` or `Service`.

## References

- [Application structure overview](../../guide/structure/overview.md)
