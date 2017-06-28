How to represent queries in code?

Of course, as functions. Query parameters could be reflected as function parameters, their results as function return types. 

E.g. the query:

    select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
    from Blog 
    where id = @id

could be implemented as a function of type:

    int -> IDbConnection-> Blog

Actually, instead of `IDbConnection`, SqlFun uses `DataContext` type, encapsulating connection and transaction:

    int -> DataContext -> Blog

SqlFun alows to generate such a function:

    let getBlog: int -> DataContext -> Blog = 
        sql "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
             from Blog 
             where id = @id"

where `sql` is a function responsible for building query functions using runtime code generation.
It generates:
* mappings between function parameters and query parameters
* mappings between function result and query result
* all needed type conversions
* command execution

But it doesn't cache generated function.

A side-effect of code generation is a validation of sql commands and all necessary type checking (i.e. whether function parameter types match query parameter types and whether function and query results are compatible).

Couple of functions can be grouped in a module:

    module Blogging =     
        let getBlog: int -> DataContext -> Blog = ...
        let getPosts: int -> DataContext -> Post list = ...
        let getComments: int -> DataContext -> Comment list = ...

We don't need any cache. Assigning to variables is perfectly enough.
And, since all module variables are evaluated during the first access to its contents, we obtain some level of type safety almost for free (one unit test per module is needed).


      
         





