# Alias

```java
AliasController aliasController = client.getAliasController();
```

## Class Name

`AliasController`

## Methods

* [Create Alias](../../doc/controllers/alias.md#create-alias)
* [Delete Alias](../../doc/controllers/alias.md#delete-alias)
* [Get Alias](../../doc/controllers/alias.md#get-alias)
* [Update Alias](../../doc/controllers/alias.md#update-alias)


# Create Alias

```java
CompletableFuture<Void> createAliasAsync(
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
String action = "CreateAlias";

aliasController.createAliasAsync(functionName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Alias

```java
CompletableFuture<Void> deleteAliasAsync(
    final String functionName,
    final String name,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `name` | `String` | Query, Required | The name of the alias. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String name = "Name0";
String action = "DeleteAlias";

aliasController.deleteAliasAsync(functionName, name, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Alias

```java
CompletableFuture<Void> getAliasAsync(
    final String functionName,
    final String name,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `name` | `String` | Query, Required | The name of the alias. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String name = "Name0";
String action = "GetAlias";

aliasController.getAliasAsync(functionName, name, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Alias

```java
CompletableFuture<Void> updateAliasAsync(
    final String functionName,
    final String name,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `name` | `String` | Query, Required | The name of the alias. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String name = "Name0";
String action = "UpdateAlias";

aliasController.updateAliasAsync(functionName, name, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

