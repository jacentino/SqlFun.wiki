SqlFun provides two functions responsible for defining queries:

    sql<'q> (commandText: string): 'q

that generates a function of type `'q`, that executes query specified by the `commandText` parameter.
The second function:

    storedproc<'q> (procedureName: string): `q

generates a function of type `'q`, that executes stored procedure specified by `procedureName` parameter.
Typically, these functions are used to define variables of modules, responsible for data access:

    module Blogging = 
        
        let getBlog: int -> DataContext -> Blog = 
            sql "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
                 from Blog 
                 where id = @id"

        let findPosts: (PostSearchCriteria * SignatureSearchCriteria) -> DataContext -> (int * unit * Post list) =
            storedproc "FindPosts"

