The `IQsRequestResponseHandler<TRequest, TResponse>` interface is designed for implementing handlers that process incoming request messages of type `TRequest` and return a response of type `TResponse`. Here’s a breakdown of its design and purpose:

### Key Features
1. **Message Handling**:
   - The `Consumer` method is responsible for processing a message (`TRequest`) and returning a corresponding response (`TResponse`).

2. **Threading and Availability**:
   - The interface ensures that only one handler will consume each request, preventing duplicate processing.
   - If the application is running but the handler is busy, the message is queued until it can be processed.
   - If the application is inactive, messages are not received or queued.

3. **Automatic Registration**:
   - Implementations of this interface are automatically registered as transient services in the DI container via `QsMessaging`, so you don’t need to manually add them.

### Example Implementation
Here’s an example of how you might implement this interface for handling `RRRequestAddContract` requests and returning `RRResponseAddContract` responses:

```csharp
public class AddContractHandler : IQsRequestResponseHandler<RRRequestAddContract, RRResponseAddContract>
{
    public async Task<RRResponseAddContract> Consumer(RRRequestAddContract request)
    {
        // Simulate some processing logic
        int sum = request.Number1 + request.Number2;

        // Prepare the response
        var response = new RRResponseAddContract
        {
            Result = sum,
            Message = $"The sum of {request.Number1} and {request.Number2} is {sum}"
        };

        // Simulate async work
        await Task.Delay(50);

        return response;
    }
}
```

### Explanation of the Example
1. **Request (`RRRequestAddContract`)**:
   - Contains two numbers, `Number1` and `Number2`, to be added.

2. **Response (`RRResponseAddContract`)**:
   - Returns the calculated sum in the `Result` property and an explanatory `Message`.

3. **Processing**:
   - The `Consumer` method handles the request, computes the result, and returns a response.

4. **Asynchronous Execution**:
   - The method supports async execution, making it suitable for long-running tasks or I/O-bound operations.

### Usage in Application
When the `RequestResponse` method is invoked on the `IQsMessaging` instance, this handler will be automatically discovered and used to process matching `RRRequestAddContract` requests. The framework ensures the handler gets invoked without requiring manual DI container registration.

This design simplifies integration and ensures a robust messaging system with clear request-response contracts.