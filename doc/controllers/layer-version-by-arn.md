# Layer Version by Arn

```java
LayerVersionByArnController layerVersionByArnController = client.getLayerVersionByArnController();
```

## Class Name

`LayerVersionByArnController`


# Get Layer Version by Arn

```java
CompletableFuture<Void> getLayerVersionByArnAsync(
    final String arn,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `arn` | `String` | Query, Required | The ARN of the layer version. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String arn = "Arn2";
String action = "GetLayerVersionByArn";

layerVersionByArnController.getLayerVersionByArnAsync(arn, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

