Some databases don't manage `SchemaOnly` behavior properly:
* MySQL, PostgreSQL and Oracle performs well only for queries that return some results - commands not returning any are executed as with `Default` behavior
* MS SQL doesn't recognize temporary tables in `SchemaOnly` executions, although, you can use table variables instead