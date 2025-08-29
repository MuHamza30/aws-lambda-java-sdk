# Permission

```java
PermissionController permissionController = client.getPermissionController();
```

## Class Name

`PermissionController`

## Methods

* [Add Permission](../../doc/controllers/permission.md#add-permission)
* [Remove Permission](../../doc/controllers/permission.md#remove-permission)


# Add Permission

```java
CompletableFuture<Void> addPermissionAsync(
    final String functionName,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to add permissions to a published version of the function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String action = "AddPermission";

permissionController.addPermissionAsync(functionName, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Remove Permission

```java
CompletableFuture<Void> removePermissionAsync(
    final String functionName,
    final String qualifier,
    final String revisionId,
    final String statementId,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to remove permissions from a published version of the function. |
| `revisionId` | `String` | Query, Required | Only update the policy if the revision ID matches the ID that's specified. Use this                                 option to avoid modifying a                                 policy that has changed since you last read it. |
| `statementId` | `String` | Query, Required | Statement ID of the permission to remove. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String revisionId = "RevisionId8";
String statementId = "StatementId6";
String action = "RemovePermission";

permissionController.removePermissionAsync(functionName, qualifier, revisionId, statementId, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

