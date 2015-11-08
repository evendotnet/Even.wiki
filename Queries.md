# Queries

When processing commands, it's often necessary to query a projection for some data. Maybe you need to check if a record already exists, or you just need some data to add to the event.

Even implements a querying mechanism to request data from projections and other actors in a straightforward way. 
Queries allow you to send messages to other actors without having to deal with messaging logic inside your methods. Because queries still use akka for messaging, queries are always non-blocking while allowing cleaner code and great scalability.

Queries can be started from from Aggregates, Command Processors and from the Gateway object:

```cs
var response = await Query<SomeResponse>(new SomeRequest());
```

By default, queries don't require you to specify who answers it. Because projections are started automatically by the system and you don't know their paths in advance, queries are published through the EventStream in a decoupled way. Any actor that handles that query can answer it using standard akka messages. The first answer is used, other answers are ignored:

```cs
// inside an aggregate:
OnCommand<RegisterUser>(async m => {
    // query some projection
    var exists = await Query<bool>(new UserExists(m.Email));
    ...
});

// inside a projection:
OnQuery<UserExists>(q => {
    q.Sender.Tell(_emails.Contains(q.Email));
});
```

Usually projections will answer for queries, as they have the `OnQuery` handlers to answer them. But queries are a generic way to ask for any data inside Even. You can create a regular Akka actor and send messages directly to it:

```cs
public class PlainOldActor : ReceiveActor
{
    public PlainOldActor()
    {
        Context.System.EventStream.Subscribe(Self, typeof(IQuery<SomeQuery>));

        Receive<IQuery<SomeQuery>>(q =>
        {
            q.Sender.Tell(...);
        });
    }
}
```

You can also send queries directly to actors you know and skip the pub/sub mechanism entirely:

```cs
var result = await Query("/user/myservice", new Query(...));
```

## Timeouts

Every query has a timeout. If you don't specify it, a default timeout (10 seconds) will be used. When the timeout expires, the `Query` method will thrown an exception.

Also, if a projection receives an expired query, it will simply skip it. This works as a circuit breaker, preventing slow actors from being overloaded with queries that no one is expecting answers anymore.

To specify a custom timeout, just pass it as the last parameter of the query:

```cs
var response = await Query<Response>(query, TimeSpan.FromSeconds(5));
```

## Queries from outside Even

If you need to send data out of the system, you can query directly from the Gateway object. Consider this example of a ASP.NET Web API action that returns the status of a request:

```cs
[HttpGet]
[Route("api/get-status/{requestId}")
public async Task<Status> GetRequestStatus(Guid requestId) {
    try {
        return await Gateway.Query<RequestStatus>(new CheckRequestStatus(requestId), TimeSpan.FromSeconds(3));
    }
    catch (Exception) {
         throw new HttpResponseException(HttpStatusCode.ServiceUnavailable);
    }
}
```

## Query<T> vs Ask<T>

Technically, they are similar. `Query` is internally implemented using `Ask`. But `Query` has some semantics that makes it easier to use from inside methods without having to care about messaging.

* Query doesn't require you to know who you're asking
* Query always has a timeout
* Actors that handle queries can skip expired queries

When using Even, it's just easier to `Query` instead of `Ask`, but there is nothing preventing you from using Ask if you want.