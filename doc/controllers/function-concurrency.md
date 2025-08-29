# Function Concurrency

```java
FunctionConcurrencyController functionConcurrencyController = client.getFunctionConcurrencyController();
```

## Class Name

`FunctionConcurrencyController`

## Methods

* [Delete Function Concurrency](../../doc/controllers/function-concurrency.md#delete-function-concurrency)
* [Put Function Concurrency](../../doc/controllers/function-concurrency.md#put-function-concurrency)


# Delete Function Concurrency

```java
CompletableFuture<Void> deleteFunctionConcurrencyAsync(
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
String action = "DeleteFunctionConcurrency";

functionConcurrencyController.deleteFunctionConcurrencyAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Function Concurrency

```java
CompletableFuture<Void> putFunctionConcurrencyAsync(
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
String action = "PutFunctionConcurrency";

functionConcurrencyController.putFunctionConcurrencyAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

