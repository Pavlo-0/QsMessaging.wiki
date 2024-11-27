# IQsEventHandler<TModel> Interface

This interface allows you to receive events (messages) in your application.

## Overview

- The handler will only receive events when the application is active. If the application is inactive (busy or not running), all events and messages will be discarded, and a notification will be sent.
- There's no need to register the handler in the Dependency Injection (DI) container, as `QsMessaging` handles that for you, similar to `services.AddTransient()`.

```csharp
namespace QsMessaging.Public.Handler
{
    public interface IQsEventHandler<TModel> where TModel : class
    {
        Task Consumer(TModel contract);
    }
}
```


## Type Parameters

- **TModel**: The type of the event message model. This should be a class (`TModel : class`).

## Methods

### Consumer(TModel contract)

This method is called when a message is received.

- **contract**: The message contract (must match the type sent, including the namespace).
- If the message cannot be received for any reason, it will be discarded.

---

## Key Points

- **No need for manual DI registration**: The framework automatically registers the handler, similar to `services.AddTransient()`.
- **Event Handling**: The `Consumer` method processes the incoming messages. If the message cannot be processed for any reason, it will be discarded.
- **Application state**: The handler only receives messages when the application is active. If the application is inactive, messages will be discarded, and a notification will be sent.



##Example:

```csharp
using QsMessaging.Public.Handler;
using System.Threading.Tasks;

public class UserCreatedEventHandler : IQsEventHandler<UserCreatedEvent>
{
    public async Task Consumer(UserCreatedEvent contract)
    {
        // Process the event (e.g., log or handle user creation)
        Console.WriteLine($"User Created: {contract.UserName} ({contract.Email})");

        // Simulate async operation
        await Task.CompletedTask;
    }
}
