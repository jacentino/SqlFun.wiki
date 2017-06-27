How to represent queries in code?

Of course, as functions. Query parameters should be reflected as function parameters, their results as function results. 

E.g. the query:

    select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
    from Blog 
    where id = @id

could be implemented as a function of type:

    int -> DataContext-> Blog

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

As a side-effect, it checks if the query is valid sql command, if parameters and results match.

