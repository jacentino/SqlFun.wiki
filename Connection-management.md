The first step is to define parameterless function creating a database connection:
```fsharp 
let createConnection () = new SqlConnection(connectionString)
```
Connections are used in two contexts - when query code is generated, and when query functions are executed.

In the first case the connection creation function is wired-up by defining some functions:
```fsharp 
let sql commandText = 
    sql createConnection None defaultParamBuilder defaultRowBuilder commandText
```
and, if explicit timeouts must be specified:
```fsharp 
let sqlWithTimeout timeout commandText = 
    sql createConnection (Some timeout) defaultParamBuilder defaultRowBuilder commandText
```
that generate code executing inline sql, and:
```fsharp 
let storedproc name = 
    storedproc createConnection None defaultParamBuilder defaultRowBuilder name
```
and 
```fsharp 
let storedprocWithTimeout timeout name = 
    storedproc createConnection (Some timeout) defaultParamBuilder defaultRowBuilder name
```
generating code for stored procedure execution.  

The query execution configuration code depends on query mode (i.e. whether they are synchornous or asynchronous).

For synchronous execution the `run` function should be defined:
```fsharp 
let run f = DbAction.run createConnection f
```
and, additionally, when composite queries are used:
```fsharp 
let buildQuery ctx = 
    FinalQueryPart(
        ctx, 
        createConnection, 
        None, 
        defaultParamBuilder, 
        defaultRowBuilder, 
        cleanUpTemplate)
```
or with timeout:
```fsharp 
let buildQueryWithTimeout timeout ctx = 
    FinalQueryPart(
        ctx, 
        createConnection, 
        Some timeout, 
        defaultParamBuilder, 
        defaultRowBuilder, 
        cleanUpTemplate)
```
For asynchronous execution these function should be defined as follows:
```fsharp 
let run f = AsyncDb.run createConnection f
```
and 
```fsharp 
let buildQuery ctx = async {
    return FinalQueryPart(
              ctx, 
              createConnection, 
              None, 
              defaultParamBuilder, 
              defaultRowBuilder, 
              cleanUpTemplate)
}
```
or
```fsharp 
let buildQueryWithTimeout timeout ctx = async {
    return FinalQueryPart(
              ctx, 
              createConnection, 
              Some timeout, 
              defaultParamBuilder, 
              defaultRowBuilder, 
              cleanUpTemplate)
}
```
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