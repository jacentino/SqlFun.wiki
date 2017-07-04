Sometimes writing arbitrary SQL command is not enough. Especially, when the query accepts complex, user-provided search criteria.
Of course, the criteria changeability can be achieved with some smart combination of `NULL` checking and `CASE WHEN`:

    select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status
    from post p
    where (@name is null or name like '%' + @name + '%')
      and (@title is null or title like '%' + @title + '%')
      and (@content is null or content like '%' + @content + '%')
    order by case 
                 when @order = 1 then createdAt
                 when @order = 2 then author
                 when @order = 3 then status
             end

The ugly truth is, that whenever a `@param is null` or `order by case` is used, the query optimizer abandons use of indexes (at least when we use MS SQL).       