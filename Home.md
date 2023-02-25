SqlFun is a tool for writing data access code in F#.

## How it works
[Basic concepts](https://github.com/jacentino/SqlFun/wiki/Basic-concepts)

[Functional way](https://github.com/jacentino/SqlFun/wiki/Functional-way)

## Basic usage

[Configuration](https://github.com/jacentino/SqlFun/wiki/Configuration)

[Defining queries](https://github.com/jacentino/SqlFun/wiki/Defining-queries)
* [Parameters](Defining-queries#Parameters)
* [Results](Defining-queries#Results)

[Executing queries](Executing-queries)

[Transforming query results](Transforming-query-results)
* [Joining many results](Transforming-query-results#join-two-or-more-tabular-results-by-some-key)
* [Join by convention](Transforming-query-results#join-by-convention)
* [Grouping denormalized results](Transforming-query-results#group-rows-of-one-denormalized-result-by-some-columns)
* [Group by convention](Transforming-query-results#group-by-convention)
* [Combining results](Transforming-query-results#consolidate-many-results-to-one-root-object)
* [Combine by convention](Transforming-query-results#consolidate-by-convention)
* [Composing transformations](Transforming-query-results#combining-many-transformations)
* [Transforming stored procedure results](Transforming-query-results#transforming-stored-procedure-result-tuples)


## Extensions

[CRUD templates](CRUD-templates)

[Composite queries](Composite-queries)
* [Templating](Composite-queries#templating)
* [Records of options](Composite-queries#records-of-options)
* [Query Parts](Composite-queries#query-parts)

[Custom conversions](Custom-conversions)

[Non-standard parameter conversions](Non-standard-parameter-conversions)
* [Simple collection parameters](Non-standard-parameter-conversions#simple-collection-parameters)
* [TVP parameters](Non-standard-parameter-conversions#tvp-parameters)
* [Array parameters](Non-standard-parameter-conversions#array-parameters)
* [SQLite datetime conversions](Non-standard-parameter-conversions#sqlite-datetime-conversions)

[Bulk operations with MS SQL TVP parameters](Bulk-operations-with-MS-SQL-TVP-parameters)

[Utilizing PostgreSQL array parameters](Utilizing-PostgreSQL-array-parameters)

[PostgreSQL Bulk Copy](PostgreSQL-Bulk-Copy)

[Oracle array parameters](Oracle-array-parameters)

[Processing large results](Processing-large-results)

## Tips & tricks

[Type safety](Type-safety)

[Clean result structures](Clean-result-structures)

## Limitations

[SchemaOnly](Limitations)