# Function Configuration

```java
FunctionConfigurationController functionConfigurationController = client.getFunctionConfigurationController();
```

## Class Name

`FunctionConfigurationController`

## Methods

* [Get Function Configuration](../../doc/controllers/function-configuration.md#get-function-configuration)
* [Update Function Configuration](../../doc/controllers/function-configuration.md#update-function-configuration)


# Get Function Configuration

```java
CompletableFuture<Void> getFunctionConfigurationAsync(
    final String functionName,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to get details about a published version of the function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String action = "GetFunctionConfiguration";

functionConfigurationController.getFunctionConfigurationAsync(functionName, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Function Configuration

```java
CompletableFuture<Void> updateFunctionConfigurationAsync(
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
String action = "UpdateFunctionConfiguration";

functionConfigurationController.updateFunctionConfigurationAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

