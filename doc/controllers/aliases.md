# Aliases

```java
AliasesController aliasesController = client.getAliasesController();
```

## Class Name

`AliasesController`


# List Aliases

```java
CompletableFuture<Void> listAliasesAsync(
    final String functionName,
    final String functionVersion,
    final String marker,
    final String maxItems,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `functionVersion` | `String` | Query, Required | Specify a function version to only list aliases that invoke that version. |
| `marker` | `String` | Query, Required | Specify the pagination token that's returned by a previous request to retrieve the                                 next page of results. |
| `maxItems` | `String` | Query, Required | Limit the number of aliases returned. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String functionVersion = "FunctionVersion8";
String marker = "Marker0";
String maxItems = "MaxItems6";
String action = "ListAliases";

aliasesController.listAliasesAsync(functionName, functionVersion, marker, maxItems, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

