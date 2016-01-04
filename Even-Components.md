This pages describes the high level components of even.

## Gateway

The gateway is the object you get back when you start Even. It is a reference to the event store. The gateway should allow for any operation to be started from the outside. At first (even if they are not all implemented), these are:

* Send commands to aggregates or command processors
* Send queries to projections
* Write raw events to the store
* Get raw events from the store
* Possibly access to instrumentation / diagnostics

The gateway also abstracts the messaging nature of Akka into Tasks and a more regular procedural workflow.

## Aggregates

Aggregates are basic services in event sourcing. An aggregate is assigned a stream where it stores events. Every time an aggregate starts, it replays all events in that stream before accepting commands.

An aggregate starts when a command is sent to it, for example:

```cs
gateway.SendAggregateCommand<User>("f4abc5f2-a42c-4e29-ad87-503ad063a402", new UserCommand());
```

This will start an aggregate using the stream "user-f4abc5f2-a42c-4e29-ad87-503ad063a402".

Even will make sure only one aggregate is started per stream. After some (configurable) time idle, the aggregate will be automatically stopped and deallocated from memory.

### Command Rejections and Command Validation

Commands can be accepted and persisted as events or *rejected*. Commands are rejected for *business reasons*, maybe because the command parameters are not right, or because the state of the aggregate doesn't allow that command.

Commands can be rejected in the `OnCommand` handler using the `Reject(reason)` method. When `Reject` is called, an exception is thrown internally and the command processing stops immediately.

RejectReasons works pretty much as a `Dictionary<string,string>`, where the Key is intended to be the property of the command that caused the rejection, and the value is the error message. Multiple reasons may be used.

In order to make it easier to validate, aggregates support automatic command validation. This ensures commands are validated before running the command handler.

The following code (example, not actually tested) uses FluentValidation to validate commands.

```cs
public class FluentValidationValidator : ICommandValidator
{
    AttributedValidatorFactory _factory = new AttributedValidatorFactory();

    public async Task<RejectReasons> ValidateAsync(object command)
    {
        var validator = _factory.GetValidator(command.GetType());

        if (validator != null)
        {
            var result = await validator.ValidateAsync(command);

            if (!result.IsValid)
            {
                var reasons = new RejectReasons();

                foreach (var r in result.Errors)
                    reasons.Add(r.PropertyName, r.ErrorMessage);

                return reasons;
            }
        }

        return null;
    }
}
```


### Stream Names

Even by default is prepared to accept streams using a pattern `<category>-<guid>`, where `<category>` is the class name in lowercase. This can be customized by adding the `[ESCategory("another-name")]` attribute to the aggregate.

Even will validate if the stream has a valid format before starting or accepting commands. The Guid is used by default for convenience. Aggregates may in fact use any stream format it wants. In order to do that, override the `IsValidStream` method on the aggregate. This version for example accepts integers as values:

```cs
protected override bool IsValidStream(string stream)
{
    var pattern = Category + @"-\d+";
    return Regex.IsMatch(stream, pattern);
}
```

#### Command Processors

[TODO]

#### Projections

[TODO]

#### Event Processors

[TODO]