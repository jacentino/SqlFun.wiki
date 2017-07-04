Sometimes writing arbitrary SQL command is not enough. Especially, when the query accepts complex, user-provided search criteria.
Of course, the criteria changeability can be achieved with some smart combination of `NULL` checking and `CASE WHEN`:

    select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy
    where (@name is null or name like '%' + @name + '%')
      and (@title is null or title like '%' + @title + '%')
      and (@content is null or content like '%' + @content + '%')
    order by case 
                 when @order = 1 then createdAt
                 when @order = 2 then author
                 when @order = 3 then status
             end

The ugly truth is, that whenever a `@param is null` or `order by case` is used, **the query optimizer abandons use of indexes** (at least when we use MS SQL).  
With SqlFun, it's easy to replace parameter-based ordering with dynamic SQL generation, since the command is an ordinary string, but managing changeable `where` clause is harder, because the query function must be provided with variable parameter list.

SqlFun provides a simple mechanism of composition, based on recursive function type definition. The composition blocks are query parts:

    type QueryPart = 
        abstract member Combine: string -> 't

where the parameter is a query template and return value is a query function. The whole point is to define `Combine` method:

    type FilterByName(string name, next: QueryPart) =
        inherit QueryPart

        override this.Combine (template: string) : 't = 
            let exp = template |> expandTemplate "WHERE-CLAUSE" " and " "name like '%' + @name + '%'"
            let f = this.Combine<string -> 't> exp
            f name

by passing to next query part modified command template and modified function type, i.e. with additional parameter, then applying provided parameter value to returned function.  
The last query part should be an object of the `FinalQueryPart`, that generates needed function and **caches** it.

At first sight, this technique is overkill. And it is, if applied to one parameter. But if we apply it to five parameters, using list of discriminated unions, it starts to make sense:

    type PostCriteria =
        | TitleContains of string
        | ContentContains of string
        | AuthorIs of string
        | CreatedAfter of DateTime
        | CreatedBefore of DateTime

    type FilterPostsPart(criteria: PostCriteria list, next: QueryPart) =
        inherit ListQueryPart<PostCriteria>(criteria, next) 

        override this.CombineItem template item remainingItems: 't = 
            match item with
            | TitleContains title ->
                let exp = template |> expandWhere "title like '%' + @title + '%'"
                let f = this.CombineList<string -> 't> exp remainingItems
                f title
            | ContentContains content ->
                let exp = template |> expandWhere "content like '%' + @content + '%'"
                let f = this.CombineList<string -> 't> exp remainingItems
                f content
            | AuthorIs author ->
                let exp = template |> expandWhere "author = @author"
                let f = this.CombineList<string -> 't> exp remainingItems
                f author
            | CreatedAfter date -> 
                let exp = template |> expandWhere "createdAt >= @date"
                let f = this.CombineList<DateTime -> 't> exp remainingItems
                f date
            | CreatedBefore date -> 
                let exp = template |> expandWhere "createdAt <= @date"
                let f = this.CombineList<DateTime -> 't> exp remainingItems
                f date

    let filterPostsBy =     
        FilterPostsPart |> curry