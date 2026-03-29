# IQsMessageHandler Interface

The `IQsMessageHandler<TModel>` interface is designed for receiving messages in the `QsMessaging` system. It allows your application to handle events as soon as they become available for consumption. This interface ensures that messages are processed even if the application is temporarily inactive.

## Usage

Implement this interface to receive messages of type `TModel`, where `TModel` is the model representing the event or message. The `Consumer` method will be called when a message is received.

### Key Points:
- The handler will automatically receive messages when they are available, without needing any additional configuration for registration in the dependency injection (DI) container. `QsMessaging` manages this for you with a transient service registration.
- Handlers support full constructor injection. You can inject your own application services (for example repositories, domain services, and `ILogger<T>`).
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

## Example with Dependency Injection

```csharp
public interface IOrderProcessor
{
    Task ProcessAsync(CreateOrderMessage message);
}

public class CreateOrderMessage
{
    public required string OrderId { get; set; }
}

public class CreateOrderMessageHandler : IQsMessageHandler<CreateOrderMessage>
{
    private readonly IOrderProcessor _orderProcessor;
    private readonly ILogger<CreateOrderMessageHandler> _logger;

    public CreateOrderMessageHandler(
        IOrderProcessor orderProcessor,
        ILogger<CreateOrderMessageHandler> logger)
    {
        _orderProcessor = orderProcessor;
        _logger = logger;
    }

    public async Task Consumer(CreateOrderMessage contractModel)
    {
        _logger.LogInformation("Processing order {OrderId}", contractModel.OrderId);
        await _orderProcessor.ProcessAsync(contractModel);
    }
}
```

```csharp
builder.Services.AddScoped<IOrderProcessor, OrderProcessor>();
builder.Services.AddQsMessaging(options => { });
await host.UseQsMessaging();
```

`CreateOrderMessageHandler` itself does not need manual DI registration. `QsMessaging` discovers it and registers it as `Transient` automatically.