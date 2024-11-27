# IQsMessaging Interface

The `IQsMessaging` interface provides methods for sending messages and events between services. Below are the details of its methods and usage.

## Methods

---

### **SendMessageAsync<TMessage>**

**Description:**  
Sends a message to another service. On the receiving side, you must implement a handler that consumes the exact same message type. If the message cannot be delivered immediately, it will wait until it can be successfully received.

**Type Parameter:**  
- `TMessage`: The type of the message. This type is used to determine which handler should process the message.

**Parameter:**  
- `Model`: The message payload to be sent.

**Returns:**  
- `Task<bool>`: A task representing the asynchronous operation. Returns `true` if the message was successfully sent, otherwise `false`.

**Remarks:**  
- The receiving side must implement a handler, such as `IQsMessageHandler`, to process the message.
- If the handler is an `IQsEventHandler`, the message delivery can only be guaranteed when the receiving application is active.

---

### **SendEventAsync<TEvent>**

**Description:**  
Sends an event to another service. On the receiving side, you must implement a handler that consumes the exact same message type. If the event cannot be delivered immediately, it will be discarded.

**Type Parameter:**  
- `TEvent`: The type of the event. This type is used to determine which handler should process the event.

**Parameter:**  
- `Model`: The event payload to be sent.

**Returns:**  
- `Task<bool>`: A task representing the asynchronous operation. Returns `true` if the event was successfully sent, otherwise `false`.

**Remarks:**  
- The receiving side must implement a handler, such as `IQsEventHandler`, to process the event.

---

By implementing this interface, you can easily send messages and events across services with clear delivery rules and handler requirements.