SqlFun allows to generate CRUD commands from a record structure:
```fsharp 
    let insertPost: Post -> DataContext -> unit = 
        sql <| Crud.Insert<Post> ["id"; "comments"; "tags"]

    let updatePost: Post -> DataContext -> unit = 
        sql <| Crud.Update<Post> (["id"], ["comments"; "tags"])

    let deletePost: int -> DataContext -> unit =
        sql <| Crud.DeleteByKey<Post> ["id"]

    let getPost: int -> DataContext -> Post = 
        sql <| Crud.SelectByKey<Post> ["id"]
```
By default, `Insert` and `Update` functions use all record fields, but it's possible to exclude some of them. All functions except `Insert` require parameters specifying key columns.