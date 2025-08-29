# Resource

```java
ResourceController resourceController = client.getResourceController();
```

## Class Name

`ResourceController`

## Methods

* [Tag Resource](../../doc/controllers/resource.md#tag-resource)
* [Untag Resource](../../doc/controllers/resource.md#untag-resource)


# Tag Resource

```java
CompletableFuture<Void> tagResourceAsync(
    final String aRN,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aRN` | `String` | Query, Required | The function's Amazon Resource Name (ARN). |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String aRN = "ARN6";
String action = "TagResource";

resourceController.tagResourceAsync(aRN, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Untag Resource

```java
CompletableFuture<Void> untagResourceAsync(
    final String aRN,
    final String tagKeys,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aRN` | `String` | Query, Required | The function's Amazon Resource Name (ARN). |
| `tagKeys` | `String` | Query, Required | A list of tag keys to remove from the function. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String aRN = "ARN6";
String tagKeys = "TagKeys0";
String action = "UntagResource";

resourceController.untagResourceAsync(aRN, tagKeys, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

