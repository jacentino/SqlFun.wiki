The code responsible for result transformations is full of lambdas, implementing record field access:
```fsharp 
    let getPostsWithTags: int -> DataContext -> Post list = 
        sql "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status from post where blogId = @id;
             select t.postId, t.name from tag t join post p on t.postId = p.id where p.blogId = @id"
        >> join (fun p -> p.id) (fun t -> t.postId) (fun p t -> { p with tags = t })
        |> curry  
```
As it's not very readable, defining static getters for key fields and setters for collections makes it cleaner:
```fsharp 
    type Post with
        static member Id (p: Post): int = p.id
        static member WithTags (p: Post) (tl: Tag list) = { p with tags = tl }

    type Tag with
        static member PostId (t: Tag) = t.postId

    let getPostsWithTags: int -> DataContext -> Post list = 
        sql "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status from post where blogId = @id;
             select t.postId, t.name from tag t join post p on t.postId = p.id where p.blogId = @id"
        >> join Post.Id Tag.PostId Post.WithTags
        |> curry  
```

