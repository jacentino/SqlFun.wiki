The first step is to define parameterless function creating a database connection

    let createConnection () = new SqlConnection(connectionString)

Connection are used in two contexts - when query code is generated, and when query functions are executed.

In first case the connection creator function is wire-up by defining two functions:

    let sql commandText = sql createConnection defaultParamBuilder commandText

that generates code executing inline sql,

    let storedproc name = storedproc createConnection defaultParamBuilder name

generating code for stored procedure execution.
