The first step is to define parameterless function creating a database connection:

    let createConnection () = new SqlConnection(connectionString)

Connections are used in two contexts - when query code is generated, and when query functions are executed.

In the first case the connection creator function is wired-up by defining two functions:

    let sql commandText = 
        Queries.sql createConnection Queries.defaultParamBuilder commandText

that generates code executing inline sql, and:

    let storedproc name = 
        Queries.storedproc createConnection Queries.defaultParamBuilder name

generating code for stored procedure execution.

In the second case another two functions must be defined:

    let run f = DataContext.run createConnection f

for synchronous execution, and:

    let runAsync f = DataContext.runAsync createConnection f

for asynchronous execution.

The preferrable way of executing queries is to pass a query function to one of these methods:

    let blog = getBlog id |> run

or

    async {
        let! blog = getBlog id |> runAsync
        ...
    }

Although we strongly encourage you to follow this approach, you can do it different way too.
E.g. the code like below works as well:

    let createDataContext () = 
        let c = createConnection()
        c.Open()
        c
 
    use ctx = createDataContext()
    let blog = getBlog id ctx
    ...
    
but it's not functional and harder to compose.