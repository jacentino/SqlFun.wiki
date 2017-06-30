The query result is always tabular. Even though ADO.NET allows to execute many SQL commands at once, their in-memory representation form much more complex, hierarchical structures. 

Fortunately, queries are functions and as such they can participate in functional composition. There is no need to prepare any complex, reflection-based mechanisms, only standard `>>` and `|>` operators are needed.

Most transformations fall into two categories:

* join two or more tabular results by some key and build hierarchical structure 
* group rows of one denormalized result by some columns and build hierarchical structure
* change function signature by reordering parameters, curry/uncurry, etc.

Function, returning two results, must return tuple:

    let getBlogWithPosts: int -> DataContext -> Blog * Post list = 
        sql "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
             from Blog 
             where id = @id;
             select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
             from post 
             where blogId = @id"

The result can be transformed with the `join` function:

    let getBlogWithPosts: int -> DataContext -> Blog = 
        sql "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
             from Blog 
             where id = @id;
             select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
             from post 
             where blogId = @id"
        >> join (fun b -> b.id) (fun p -> p.blogId) (fun b pl -> { b with posts = pl })
        |> curry

One drawback of the usage of `>>` operator is, that it accepts one-arg functions only. Therefore, a call to the `curry` function is needed to avoid tuplized parameter list.


