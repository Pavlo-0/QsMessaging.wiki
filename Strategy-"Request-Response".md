# IQsMessaging Interface

The `IQsMessaging` interface defines a contract for sending request-response messages between services in a distributed system. It is designed to abstract messaging boilerplate and simplify service-to-service communication by leveraging strongly-typed requests and responses.

## Method: `RequestResponse<TRequest, TResponse>`

### Description

Sends a request to another service and waits asynchronously for the corresponding response. On the receiving side, a handler must be implemented to process the specified `TRequest` type and return the appropriate `TResponse`. 

This method provides a simple way to integrate with messaging systems while ensuring type safety and clean separation of concerns.

### Method Signature

```csharp
Task<TResponse> RequestResponse<TRequest, TResponse>(
    TRequest request, 
    TimeSpan? timeout = null
) where TRequest : class where TResponse : class;
```

### Parameters

- **`TRequest`**: 
  - The type of the request.
  - Used to determine the appropriate handler for processing the request.

- **`TResponse`**: 
  - The type of the expected response.
  - Returned by the handler processing the request.

- **`request`**:
  - An instance of `TRequest` containing the data to be sent.

- **`timeout`** *(optional)*:
  - A `TimeSpan` specifying the maximum time to wait for a response.
  - If not provided, a default timeout will be applied.

### Return Value

- A `Task<TResponse>` representing the asynchronous operation.
  - Resolves to the response of type `TResponse` if successful.
  - Throws an exception if the request fails or times out.

### Exceptions

- **`TimeoutException`**: 
  - Thrown if the response is not received within the specified timeout.

- **`MessageDeliveryException`**:
  - Thrown if the message cannot be delivered due to connectivity issues or unavailable consumers.

### Key Features

- **Asynchronous Communication**: 
  - Utilizes `Task` for non-blocking, efficient messaging.

- **Type-Safe Interface**:
  - Strongly typed generics (`TRequest`, `TResponse`) reduce runtime errors and enhance maintainability.

- **Timeout Support**:
  - Optional timeout parameter ensures robust handling of delayed or unresponsive consumers.

### Usage Example

```csharp
public class OrderRequest
{
    public int OrderId { get; set; }
}

public class OrderResponse
{
    public string Status { get; set; }
}

async Task ExampleUsage(IQsMessaging messaging)
{
    var request = new OrderRequest { OrderId = 123 };
    var response = await messaging.RequestResponse<OrderRequest, OrderResponse>(request, TimeSpan.FromSeconds(5));
    Console.WriteLine($"Order Status: {response.Status}");
}
```

Consumer: [IQsRequestResponseHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsRequestResponseHandler-TRequest,-TResponse-)   

### Remarks

- **Message Delivery**:
  - If no consumers are available, the request will be discarded. Ensure consumers are properly registered and available to handle messages of the specified type.

- **Handler Implementation**:
  - The receiving service must implement a handler conforming to the `IQsRequestResponseHandler<TRequest, TResponse>` interface.

- **Error Handling**:
  - Ensure your application handles exceptions gracefully, especially in scenarios where message delivery or processing fails.
