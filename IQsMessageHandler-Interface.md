# IQsMessageHandler Interface

The `IQsMessageHandler<TModel>` interface is designed for receiving messages in the `QsMessaging` system. It allows your application to handle events as soon as they become available for consumption. This interface ensures that messages are processed even if the application is temporarily inactive.

## Usage

Implement this interface to receive messages of type `TModel`, where `TModel` is the model representing the event or message. The `Consumer` method will be called when a message is received.

### Key Points:
- The handler will automatically receive messages when they are available, without needing any additional configuration for registration in the dependency injection (DI) container. `QsMessaging` manages this for you with a transient service registration.
- If the application is inactive (busy or not running), any events or messages will WAIT until the application becomes active and capable of receiving them.
- The class used for sending the message must match exactly the class being received, including its namespace.

### Interface Definition

```csharp
public interface IQsMessageHandler<TModel> where TModel : class
{
    Task Consumer(TModel contractModel);
}
```
## Important Notes

- **No need to manually register the handler in the DI container.** `QsMessaging` takes care of this automatically, ensuring that your handler is registered with a transient lifetime (i.e., it is created and disposed of for each request).
- **If the application is not running, messages will wait** and will be processed once the application is active again.

## Example
```csharp
public class MyMessageHandler : IQsMessageHandler<MyEventModel>
{
    public async Task Consumer(MyEventModel contractModel)
    {
        // Handle the received message here
        Console.WriteLine($"Received message: {contractModel.Message}");
    }
}
```

In the example above, the handler class MyMessageHandler implements the IQsMessageHandler<MyEventModel> interface and processes messages of type MyEventModel. The message is consumed through the Consumer method when it becomes available.