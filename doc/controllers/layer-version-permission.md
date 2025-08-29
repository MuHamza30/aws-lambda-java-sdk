# Layer Version Permission

```java
LayerVersionPermissionController layerVersionPermissionController = client.getLayerVersionPermissionController();
```

## Class Name

`LayerVersionPermissionController`

## Methods

* [Add Layer Version Permission](../../doc/controllers/layer-version-permission.md#add-layer-version-permission)
* [Remove Layer Version Permission](../../doc/controllers/layer-version-permission.md#remove-layer-version-permission)


# Add Layer Version Permission

```java
CompletableFuture<Void> addLayerVersionPermissionAsync(
    final String layerName,
    final String revisionId,
    final String versionNumber,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `revisionId` | `String` | Query, Required | Only update the policy if the revision ID matches the ID specified. Use this option                                 to avoid modifying a                                 policy that has changed since you last read it. |
| `versionNumber` | `String` | Query, Required | The version number. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String layerName = "LayerName6";
String revisionId = "RevisionId8";
String versionNumber = "VersionNumber6";
String action = "AddLayerVersionPermission";

layerVersionPermissionController.addLayerVersionPermissionAsync(layerName, revisionId, versionNumber, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Remove Layer Version Permission

```java
CompletableFuture<Void> removeLayerVersionPermissionAsync(
    final String layerName,
    final String revisionId,
    final String statementId,
    final String versionNumber,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `revisionId` | `String` | Query, Required | Only update the policy if the revision ID matches the ID specified. Use this option                                 to avoid modifying a                                 policy that has changed since you last read it. |
| `statementId` | `String` | Query, Required | The identifier that was specified when the statement was added. |
| `versionNumber` | `String` | Query, Required | The version number. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String layerName = "LayerName6";
String revisionId = "RevisionId8";
String statementId = "StatementId6";
String versionNumber = "VersionNumber6";
String action = "RemoveLayerVersionPermission";

layerVersionPermissionController.removeLayerVersionPermissionAsync(layerName, revisionId, statementId, versionNumber, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

