# Layer Version Policy

```java
LayerVersionPolicyController layerVersionPolicyController = client.getLayerVersionPolicyController();
```

## Class Name

`LayerVersionPolicyController`


# Get Layer Version Policy

```java
CompletableFuture<Void> getLayerVersionPolicyAsync(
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
String action = "GetLayerVersionPolicy";

layerVersionPolicyController.getLayerVersionPolicyAsync(layerName, versionNumber, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

