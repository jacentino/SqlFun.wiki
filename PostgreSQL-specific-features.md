The NpgSql extension allows to use PostgreSQL array parameters. Just define function with an array parameter:
```fsharp 
    let getPostsByIds: int array -> DataContext -> Post list = 
        sql "select p.postid, p.blogId, p.name, p.title, p.content, p.author, p.createdAt, p.modifiedAt, p.modifiedBy, p.status
             from post p join unnest(@ids) ids on p.postid = ids"
```
To make it work, you have to write initialization code another way:
```fsharp 
    let createConnection () = new NpgsqlConnection(connectionString)

    let sql commandText = sql createConnection None NpgSql.defaultParamBuilder defaultRowBuilder commandText

    let storedproc name = storedproc createConnection None NpgSql.defaultParamBuilder defaultRowBuilder name
```