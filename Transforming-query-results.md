The query result is always tabular. Even though ADO.NET allows to execute many SQL commands at once, their in-memory representation form much more complex, hierarchical structures. 

Fortunately, queries are functions and as such they can participate in functional composition. There is no need to prepare any complex, reflection-based mechanisms, only standard `>>` and `|>` operators are needed.

Most transformations fall into two categories:

* join two or more tabular results by some key and build hierarchical structure 
* group one denormalized result by some columns and build hierarchical structure

