# `IQsMessagingConsumerErrorHandler` Interface

The `IQsMessagingConsumerErrorHandler` interface is designed to handle errors that occur within a consumer implementation in the `QsMessaging` system. If any exception is thrown during message consumption, the implementation will handle it automatically without needing explicit registration in the dependency injection (DI) container, as `QsMessaging` takes care of it for you.

## Usage

Implement this interface to define how exceptions in your consumer are handled. When an exception occurs, the `HandleErrorAsync` method will be called.

### Interface Definition

- **`HandleErrorAsync(Exception exception, ErrorConsumerDetail details)`**: This method is called when an exception is thrown during message consumption.

  - **`exception`**: The exception that was generated.
  - **`details`**: Additional details about the exception, encapsulated in the `ErrorConsumerDetail` model.

---

## `ErrorConsumerDetail` Record

The `ErrorConsumerDetail` record is used to provide additional context and insights when an error occurs in a consumer implementation. It helps clarify the situation and identify the root cause of the problem.

### Properties:

- **`MessageObject`**: The object that encapsulates the message received, providing context and details about the situation.
- **`MessageBytes`**: The byte representation of the message received, providing further context and details.
- **`QueueName`**: The name of the queue from which the message was consumed.
- **`SupportedInterfacesTypeName`**: The base handler interface name.
- **`ConcreteHandlerInterfaceTypeName`**: The concrete handler interface name.
- **`HandlerTypeName`**: The implementation type name of the concrete base handler interface.
- **`GenericTypeName`**: The model type name.
- **`ErrorType`**: The stage at which the error occurred, represented by the `ErrorConsumerType` enum.

---

## `ErrorConsumerType` Enum

The `ErrorConsumerType` enum defines the types of errors that can occur during message consumption:

- **`InHandlerProblem`**: An issue within your handler. Check the implementation of your handler.
- **`ReceivingProblem`**: An issue during the receiving of the message. Check the message that was sent.

---

## Important Notes

- The `IQsMessagingConsumerErrorHandler` implementation does not need to be manually registered in the DI container. `QsMessaging` automatically manages the registration for you.
- The `ErrorConsumerDetail` provides rich context for troubleshooting, helping to identify the exact nature and source of the error.


## Example

```csharp
using QsMessaging.Public.Handler;
using System;
using System.Threading.Tasks;

public class CustomErrorHandler : IQsMessagingConsumerErrorHandler
{
    public async Task HandleErrorAsync(Exception exception, ErrorConsumerDetail details)
    {
        // Log the error message and other details
        Console.WriteLine("Error Occurred:");
        Console.WriteLine($"Exception: {exception.Message}");
        Console.WriteLine($"Queue: {details.QueueName}");
        Console.WriteLine($"Error Type: {details.ErrorType}");

        // Check for additional context, like the message object
        if (details.MessageObject != null)
        {
            Console.WriteLine($"Message: {details.MessageObject.ToString()}");
        }

        // Handle different error types
        switch (details.ErrorType)
        {
            case ErrorConsumerType.InHandlerProblem:
                Console.WriteLine("There was an issue in the handler implementation.");
                break;
            case ErrorConsumerType.RecevingProblem:
                Console.WriteLine("There was a problem receiving the message.");
                break;
        }

        // Example of re-throwing or handling the exception further if necessary
        await Task.CompletedTask;
    }
}
