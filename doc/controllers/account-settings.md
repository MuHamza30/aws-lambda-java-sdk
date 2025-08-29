# Account Settings

```java
AccountSettingsController accountSettingsController = client.getAccountSettingsController();
```

## Class Name

`AccountSettingsController`


# Get Account Settings

```java
CompletableFuture<Void> getAccountSettingsAsync(
    final String accountLimit,
    final String accountUsage,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountLimit` | `String` | Query, Required | Limits that are related to concurrency and code storage. |
| `accountUsage` | `String` | Query, Required | The number of functions and amount of storage in use. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String accountLimit = "AccountLimit4";
String accountUsage = "AccountUsage4";
String action = "GetAccountSettings";

accountSettingsController.getAccountSettingsAsync(accountLimit, accountUsage, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

