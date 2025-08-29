# Policy

```java
PolicyController policyController = client.getPolicyController();
```

## Class Name

`PolicyController`


# Get Policy

```java
CompletableFuture<Void> getPolicyAsync(
    final String functionName,
    final String qualifier,
    final String action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `functionName` | `String` | Query, Required | The name of the Lambda function, version, or alias. |
| `qualifier` | `String` | Query, Required | Specify a version or alias to get the policy for that resource. |
| `action` | `String` | Query, Required | - |

## Response Type

`void`

## Example Usage

```java
String functionName = "FunctionName4";
String qualifier = "Qualifier0";
String action = "GetPolicy";

policyController.getPolicyAsync(functionName, qualifier, action).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

