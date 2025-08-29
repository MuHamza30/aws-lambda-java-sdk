# Event Source Mapping

```java
EventSourceMappingController eventSourceMappingController = client.getEventSourceMappingController();
```

## Class Name

`EventSourceMappingController`

## Methods

* [Create Event Source Mapping](../../doc/controllers/event-source-mapping.md#create-event-source-mapping)
* [Delete Event Source Mapping](../../doc/controllers/event-source-mapping.md#delete-event-source-mapping)
* [Get Event Source Mapping](../../doc/controllers/event-source-mapping.md#get-event-source-mapping)
* [List Event Source Mappings](../../doc/controllers/event-source-mapping.md#list-event-source-mappings)
* [Update Event Source Mapping](../../doc/controllers/event-source-mapping.md#update-event-source-mapping)


# Create Event Source Mapping

```java
CompletableFuture<Void> createEventSourceMappingAsync(
    final String batchSize,
    final String enabled,
    final String eventSourceArn,
    final String functionName,
    final String maximumBatchingWindowInSeconds,
    final String startingPosition,
    final String startingPositionTimestamp,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `batchSize` | `String` | Query, Required | The maximum number of items to retrieve in a single batch. |
| `enabled` | `String` | Query, Required | Disables the event source mapping to pause polling and invocation. |
| `eventSourceArn` | `String` | Query, Required | The Amazon Resource Name (ARN) of the event source. |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `maximumBatchingWindowInSeconds` | `String` | Query, Required | The maximum amount of time to gather records before invoking the function, in seconds. |
| `startingPosition` | `String` | Query, Required | The position in a stream from which to start reading. Required for Amazon Kinesis                                 and Amazon DynamoDB Streams                                 sources. AT_TIMESTAMP is only supported for Amazon Kinesis streams. |
| `startingPositionTimestamp` | `String` | Query, Required | With StartingPosition set to AT_TIMESTAMP, the time from which to start                                 reading, in Unix time seconds. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String batchSize = "BatchSize8";
String enabled = "Enabled2";
String eventSourceArn = "EventSourceArn0";
String functionName = "FunctionName4";
String maximumBatchingWindowInSeconds = "MaximumBatchingWindowInSeconds4";
String startingPosition = "StartingPosition8";
String startingPositionTimestamp = "StartingPositionTimestamp0";
String action = "CreateEventSourceMapping";

eventSourceMappingController.createEventSourceMappingAsync(batchSize, enabled, eventSourceArn, functionName, maximumBatchingWindowInSeconds, startingPosition, startingPositionTimestamp, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Event Source Mapping

```java
CompletableFuture<Void> deleteEventSourceMappingAsync(
    final String uUID,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uUID` | `String` | Query, Required | The identifier of the event source mapping. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String uUID = "UUID8";
String action = "DeleteEventSourceMapping";

eventSourceMappingController.deleteEventSourceMappingAsync(uUID, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Event Source Mapping

```java
CompletableFuture<Void> getEventSourceMappingAsync(
    final String uUID,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uUID` | `String` | Query, Required | The identifier of the event source mapping. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String uUID = "UUID8";
String action = "GetEventSourceMapping";

eventSourceMappingController.getEventSourceMappingAsync(uUID, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Event Source Mappings

```java
CompletableFuture<Void> listEventSourceMappingsAsync(
    final String eventSourceArn,
    final String functionName,
    final String marker,
    final String maxItems,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `eventSourceArn` | `String` | Query, Required | The Amazon Resource Name (ARN) of the event source. |
| `functionName` | `String` | Query, Required | The name of the Lambda function. |
| `marker` | `String` | Query, Required | A pagination token returned by a previous call. |
| `maxItems` | `String` | Query, Required | The maximum number of event source mappings to return. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String eventSourceArn = "EventSourceArn0";
String functionName = "FunctionName4";
String marker = "Marker0";
String maxItems = "MaxItems6";
String action = "ListEventSourceMappings";

eventSourceMappingController.listEventSourceMappingsAsync(eventSourceArn, functionName, marker, maxItems, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Event Source Mapping

```java
CompletableFuture<Void> updateEventSourceMappingAsync(
    final String uUID,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uUID` | `String` | Query, Required | The identifier of the event source mapping. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String uUID = "UUID8";
String action = "UpdateEventSourceMapping";

eventSourceMappingController.updateEventSourceMappingAsync(uUID, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

