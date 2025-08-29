# Function Code

```java
FunctionCodeController functionCodeController = client.getFunctionCodeController();
```

## Class Name

`FunctionCodeController`


# Update Function Code

```java
CompletableFuture<Void> updateFunctionCodeAsync(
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
String action = "UpdateFunctionCode";

functionCodeController.updateFunctionCodeAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

