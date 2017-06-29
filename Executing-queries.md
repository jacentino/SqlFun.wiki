The preferrable way of executing queries is to pass a query function to one of these methods:

    let blog = getBlog id |> run

for synchronous execution, or

    async {
        let! blog = getBlog id |> runAsync
        ...
    }

for asynchronous one.