# Layer Version

```java
LayerVersionController layerVersionController = client.getLayerVersionController();
```

## Class Name

`LayerVersionController`

## Methods

* [Delete Layer Version](../../doc/controllers/layer-version.md#delete-layer-version)
* [Get Layer Version](../../doc/controllers/layer-version.md#get-layer-version)
* [List Layer Versions](../../doc/controllers/layer-version.md#list-layer-versions)
* [Publish Layer Version](../../doc/controllers/layer-version.md#publish-layer-version)


# Delete Layer Version

```java
CompletableFuture<Void> deleteLayerVersionAsync(
    final String layerName,
    final String versionNumber,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `versionNumber` | `String` | Query, Required | The version number. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String layerName = "LayerName6";
String versionNumber = "VersionNumber6";
String action = "DeleteLayerVersion";

layerVersionController.deleteLayerVersionAsync(layerName, versionNumber, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Layer Version

```java
CompletableFuture<Void> getLayerVersionAsync(
    final String layerName,
    final String versionNumber,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `versionNumber` | `String` | Query, Required | The version number. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String layerName = "LayerName6";
String versionNumber = "VersionNumber6";
String action = "GetLayerVersion";

layerVersionController.getLayerVersionAsync(layerName, versionNumber, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Layer Versions

```java
CompletableFuture<Void> listLayerVersionsAsync(
    final String compatibleRuntime,
    final String layerName,
    final String marker,
    final String maxItems,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `compatibleRuntime` | `String` | Query, Required | A runtime identifier. For example, go1.x. |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `marker` | `String` | Query, Required | A pagination token returned by a previous call. |
| `maxItems` | `String` | Query, Required | The maximum number of versions to return. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String compatibleRuntime = "CompatibleRuntime8";
String layerName = "LayerName6";
String marker = "Marker0";
String maxItems = "MaxItems6";
String action = "ListLayerVersions";

layerVersionController.listLayerVersionsAsync(compatibleRuntime, layerName, marker, maxItems, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Publish Layer Version

```java
CompletableFuture<Void> publishLayerVersionAsync(
    final String layerName,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `layerName` | `String` | Query, Required | The name or Amazon Resource Name (ARN) of the layer. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String layerName = "LayerName6";
String action = "PublishLayerVersion";

layerVersionController.publishLayerVersionAsync(layerName, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

