# `IQsMessagingPublishErrorHandler<TMessage>` Interface

The `IQsMessagingPublishErrorHandler<TMessage>` interface is used to handle exceptions that occur during message publishing in the `QsMessaging` system. If an exception is generated during the publishing process, this interface allows you to manage the error according to the type contract and generic message type.

## Usage

Implement this interface to define how exceptions that occur during message publishing are handled. When an exception occurs, the `HandlerErrorAsync` method is invoked.

### Interface Definition

- **`HandlerErrorAsync(Exception ex, ErrorPublishDetail<TMessage> details)`**: This method is called when an exception is thrown during the publishing process.

  - **`ex`**: The exception that was generated during publishing.
  - **`details`**: Additional details about the exception, encapsulated in the `ErrorPublishDetail<TMessage>` model.

---

## `ErrorPublishDetail<TMessage>` Record

The `ErrorPublishDetail<TMessage>` record provides additional context and insights when an error occurs during message publishing. This helps to identify the root cause of the error and clarify the situation.

### Properties:

- **`Message`**: The contract (message) that was being published when the error occurred.
- **`ErrorType`**: The stage at which the error occurred, represented by the `ErrorPublishType` enum.
- **`MessageType`**: The type of publishing, as invoked by the method in the sender (i.e., the type of publishing action that caused the error).

---

## `ErrorPublishType` Enum

The `ErrorPublishType` enum defines the types of errors that can occur during message publishing:

- **`PublishProblem`**: An issue occurred while publishing the message to RabbitMQ.
- **`EstablishPublishConnection`**: An issue occurred during the preparation for publishing (e.g., setting up the connection to RabbitMQ).

---

## Important Notes

- The `IQsMessagingPublishErrorHandler<TMessage>` implementation does not need to be manually registered in the DI container. `QsMessaging` automatically manages the registration for you.
- The `ErrorPublishDetail<TMessage>` provides rich context for troubleshooting, helping you identify the exact nature and source of the publishing error.


## Example

```csharp

using QsMessaging.Public.Handler;
using System;
using System.Threading.Tasks;

public class CustomPublishErrorHandler : IQsMessagingPublishErrorHandler<MyMessage>
{
    public async Task HandlerErrorAsync(Exception ex, ErrorPublishDetail<MyMessage> details)
    {
        // Log the error message and additional details
        Console.WriteLine("Error Occurred During Publishing:");
        Console.WriteLine($"Exception: {ex.Message}");
        Console.WriteLine($"Message Type: {details.MessageType}");
        Console.WriteLine($"Error Type: {details.ErrorType}");

        // Example of handling different error types
        if (details.ErrorType == ErrorPublishType.PublishProblem)
        {
            Console.WriteLine("There was a problem publishing the message to RabbitMQ.");
        }
        else if (details.ErrorType == ErrorPublishType.EstablishPublishConnection)
        {
            Console.WriteLine("There was an issue establishing the connection for publishing.");
        }

        // Additional context about the message being published
        Console.WriteLine($"Message: {details.Message.ToString()}");

        // Example of further handling the error (e.g., retry logic)
        await Task.CompletedTask;
    }
}
