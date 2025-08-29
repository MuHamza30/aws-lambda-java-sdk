# Async

```java
AsyncController asyncController = client.getAsyncController();
```

## Class Name

`AsyncController`


# Invoke Async

```java
CompletableFuture<Void> invokeAsyncAsync(
    final String functionName,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String action = "InvokeAsync";

asyncController.invokeAsyncAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

