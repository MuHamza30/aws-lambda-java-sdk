# Tags

```java
TagsController tagsController = client.getTagsController();
```

## Class Name

`TagsController`


# List Tags

```java
CompletableFuture<Void> listTagsAsync(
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
String action = "ListTags";

tagsController.listTagsAsync(aRN, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

