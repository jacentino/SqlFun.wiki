The NpgSql extension allows to use PostgreSQL array parameters. Just define function with an array parameter:
```fsharp 
    let getPostsByIds: int array -> DataContext -> Post list = 
        sql "select p.postid, p.blogId, p.name, p.title, p.content, p.author, p.createdAt, p.modifiedAt, p.modifiedBy, p.status
             from post p join unnest(@ids) ids on p.postid = ids"
```
To make it work, you have to write initialization code another way:
```fsharp 
    let createConnection () = new NpgsqlConnection(connectionString)

    let sql commandText = NpgSql.sql createConnection None defaultParamBuilder commandText

    let storedproc name = NpgSql.storedproc createConnection None defaultParamBuilder name
```