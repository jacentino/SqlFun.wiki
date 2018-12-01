The first step is to define parameterless function creating a database connection:
```fsharp 
    let createConnection () = new SqlConnection(connectionString)
```
Connections are used in two contexts - when query code is generated, and when query functions are executed.

In the first case the connection creation function is wired-up by defining some functions:
```fsharp 
    let sql commandText = 
        Queries.sql createConnection None Queries.defaultParamBuilder Queries.defaultRowBuilder commandText
```
and, if explicit timeouts must be specified:
```fsharp 
    let sqlWithTimeout timeout commandText = 
        Queries.sql createConnection (Some timeout) Queries.defaultParamBuilder Queries.defaultRowBuilder commandText
```
that generate code executing inline sql, and:
```fsharp 
    let storedproc name = 
        Queries.storedproc createConnection None Queries.defaultParamBuilder Queries.defaultRowBuilder name
```
and 
```fsharp 
    let storedprocWithTimeout timeout name = 
        Queries.storedproc createConnection (Some timeout) Queries.defaultParamBuilder Queries.defaultRowBuilder name
```
generating code for stored procedure execution.  
Additionally, when composite queries are used:
```fsharp 
    let buildQuery ctx = 
        FinalQueryPart(ctx, createConnection, None, defaultParamBuilder)
```
and 
```fsharp 
    let buildQueryWithTimeout timeout ctx = 
        FinalQueryPart(ctx, createConnection, Some timeout, defaultParamBuilder, defaultRowBuilder, string)
```
In the second case another two functions must be defined:
```fsharp 
    let run f = DbAction.run createConnection f
```
for synchronous execution, and:
```fsharp 
    let runAsync f = AsyncDb.run createConnection f
```
for asynchronous execution.

Of course, it's possible to create DataContext and utilize it within the `use` statement:
```fsharp 
    let createDataContext () = 
        let c = createConnection()
        c.Open()
        c
 
    use ctx = createDataContext()
    let blog = getBlog id ctx
    ...
```    
but I don't recomend this approach.