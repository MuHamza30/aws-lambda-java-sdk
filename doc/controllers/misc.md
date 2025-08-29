# Misc

```java
MiscController miscController = client.getMiscController();
```

## Class Name

`MiscController`


# Invoke

```java
CompletableFuture<Void> invokeAsync(
    final String clientContext,
    final String functionName,
    final String invocationType,
    final String logType,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientContext` | `String` | Query, Required | Up to 3583 bytes of base64-encoded data about the invoking client to pass to the function                                 in the context                                 object. |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `invocationType` | `String` | Query, Required | Choose from the following options. |
| `logType` | `String` | Query, Required | Set to Tail to include the execution log in the response. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to invoke a published version of the function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String clientContext = "ClientContext8";
String functionName = "FunctionName4";
String invocationType = "InvocationType2";
String logType = "LogType6";
String qualifier = "Qualifier0";
String action = "Invoke";

miscController.invokeAsync(clientContext, functionName, invocationType, logType, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

