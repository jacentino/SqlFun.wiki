The first step is to define parameterless function creating a database connection:

    let createConnection () = new SqlConnection(connectionString)

Connections are used in two contexts - when query code is generated, and when query functions are executed.

In the first case the connection creation function is wired-up by defining some functions:

    let sql commandText = 
        Queries.sql createConnection None Queries.defaultParamBuilder commandText

and, if explicit timeouts must be specified:

    let sqlWithTimeout timeout commandText = 
        Queries.sql createConnection (Some timeout) Queries.defaultParamBuilder commandText

that generate code executing inline sql, and:

    let storedproc name = 
        Queries.storedproc createConnection None Queries.defaultParamBuilder name

and 

    let storedprocWithTimeout timeout name = 
        Queries.storedproc createConnection (Some timeout) Queries.defaultParamBuilder name

generating code for stored procedure execution.  
Additionally, when composite queries are used:

    let buildQuery ctx = 
        FinalQueryPart(ctx, createConnection, None, defaultParamBuilder)

and 

    let buildQueryWithTimeout timeout ctx = 
        FinalQueryPart(ctx, createConnection, Some timeout, defaultParamBuilder)

In the second case another two functions must be defined:

    let run f = DataContext.run createConnection f

for synchronous execution, and:

    let runAsync f = DataContext.runAsync createConnection f

for asynchronous execution.

Of course, it's possible to create DataContext and utilize it within the `use` statement:

    let createDataContext () = 
        let c = createConnection()
        c.Open()
        c
 
    use ctx = createDataContext()
    let blog = getBlog id ctx
    ...
    
but I don't recomend this approach.