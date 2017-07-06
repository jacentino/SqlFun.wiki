The first step is to define parameterless function creating a database connection:

    let createConnection () = new SqlConnection(connectionString)

Connections are used in two contexts - when query code is generated, and when query functions are executed.

In the first case the connection creation function is wired-up by defining three functions:

    let sql commandText = 
        Queries.sql createConnection Queries.defaultParamBuilder commandText

that generates code executing inline sql, and:

    let storedproc name = 
        Queries.storedproc createConnection Queries.defaultParamBuilder name

generating code for stored procedure execution.  
Additionally, when composite queries are used:

    let buildQuery ctx = 
        FinalQueryPart(ctx, createConnection, defaultParamBuilder)

In the second case another two functions must be defined:

    let run f = DataContext.run createConnection f

for synchronous execution, and:

    let runAsync f = DataContext.runAsync createConnection f

for asynchronous execution.

Of course, it's possible to create DataContext and ustilize it within the `use` statement:

    let createDataContext () = 
        let c = createConnection()
        c.Open()
        c
 
    use ctx = createDataContext()
    let blog = getBlog id ctx
    ...
    
but I don'r recomend this approach.