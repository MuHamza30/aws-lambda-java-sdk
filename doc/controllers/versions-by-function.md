# Versions by Function

```java
VersionsByFunctionController versionsByFunctionController = client.getVersionsByFunctionController();
```

## Class Name

`VersionsByFunctionController`


# List Versions by Function

```java
CompletableFuture<Void> listVersionsByFunctionAsync(
    final String functionName,
    final String marker,
    final String maxItems,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `marker` | `String` | Query, Required | Specify the pagination token that's returned by a previous request to retrieve the                                 next page of results. |
| `maxItems` | `String` | Query, Required | Limit the number of versions that are returned. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String marker = "Marker0";
String maxItems = "MaxItems6";
String action = "ListVersionsByFunction";

versionsByFunctionController.listVersionsByFunctionAsync(functionName, marker, maxItems, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

